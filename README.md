# Azure Learning Platform Backend

Production-ready POC backend for an **Azure Learning Platform**. It provisions Microsoft Entra ID users, Azure resource groups, and Contributor RBAC assignments for student lab environments, with student records persisted in SQLite (PostgreSQL-ready).

## Features

- **Modular FastAPI architecture** — routers, services, models, and schemas
- **SQLite database** — swap `DATABASE_URL` for PostgreSQL when moving to production
- **Azure Service Principal authentication** via `azure-identity`
- **Microsoft Graph API** — create and delete Entra ID users
- **Azure Resource Manager** — create/delete resource groups and assign Contributor RBAC
- **Structured logging**, centralized exception handling, and OpenAPI docs at `/docs`

## Project Structure

```
azure-learning-platform/
├── app/
│   ├── api/v1/endpoints/     # REST route handlers
│   ├── models/               # SQLAlchemy ORM models
│   ├── schemas/              # Pydantic request/response schemas
│   ├── services/             # Azure & business logic (isolated from HTTP layer)
│   ├── config.py             # Environment-based settings
│   ├── database.py           # SQLAlchemy engine & sessions
│   ├── dependencies.py       # FastAPI dependency injection
│   ├── exceptions.py         # App errors & handlers
│   └── main.py               # Application entry point
├── requirements.txt
├── .env.example
└── README.md
```

## Prerequisites

- Python 3.11+
- An Azure subscription
- A Microsoft Entra ID (Azure AD) tenant
- An App Registration (Service Principal) with the permissions listed below

## Azure Setup

### 1. Create an App Registration (Service Principal)

1. In [Azure Portal](https://portal.azure.com) → **Microsoft Entra ID** → **App registrations** → **New registration**
2. Name it (e.g. `azure-learning-platform-api`)
3. Copy the **Application (client) ID** and **Directory (tenant) ID**
4. Under **Certificates & secrets**, create a **Client secret** and copy its value

### 2. Grant Microsoft Graph API Permissions (Application)

Under **API permissions** → **Add a permission** → **Microsoft Graph** → **Application permissions**:

| Permission | Purpose |
|---|---|
| `User.ReadWrite.All` | Create and delete Entra ID users |
| `Directory.ReadWrite.All` | Directory write access (alternative/supplement for user management) |

Click **Grant admin consent** for your tenant.

### 3. Grant Azure RBAC Permissions on the Subscription

The service principal needs permission to manage resource groups and role assignments. Assign one of:

| Role | Scope | Notes |
|---|---|---|
| **Owner** | Subscription | Required to assign RBAC roles to other principals |
| **User Access Administrator** + **Contributor** | Subscription | Least-privilege alternative for RG + RBAC management |

To assign via CLI:

```bash
az role assignment create \
  --assignee <AZURE_CLIENT_ID> \
  --role "Owner" \
  --scope /subscriptions/<AZURE_SUBSCRIPTION_ID>
```

> **Note:** Assigning the **Contributor** role to students requires the service principal to have **Owner** or **User Access Administrator** at subscription or resource-group scope.

### 4. Required Environment Values

| Variable | Description |
|---|---|
| `AZURE_TENANT_ID` | Entra ID tenant GUID |
| `AZURE_TENANT_DOMAIN` | Verified domain (e.g. `contoso.onmicrosoft.com`) |
| `AZURE_CLIENT_ID` | App registration client ID |
| `AZURE_CLIENT_SECRET` | App registration client secret |
| `AZURE_SUBSCRIPTION_ID` | Target Azure subscription |
| `AZURE_DEFAULT_LOCATION` | Default region (e.g. `eastus`) |

## Local Setup

```bash
# Clone or navigate to the project
cd azure-learning-platform

# Create and activate a virtual environment
python -m venv .venv

# Windows
.venv\Scripts\activate

# macOS/Linux
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Configure environment
copy .env.example .env   # Windows
# cp .env.example .env   # macOS/Linux
# Edit .env with your Azure credentials

# Run the API
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

Open [http://localhost:8000/docs](http://localhost:8000/docs) for interactive OpenAPI documentation.

## API Endpoints

| Method | Path | Description |
|---|---|---|
| `GET` | `/health` | Health check |
| `POST` | `/api/v1/students` | Create student (Entra user + RG + Contributor role) |
| `GET` | `/api/v1/students` | List all students |
| `GET` | `/api/v1/students/{id}` | Get student by ID |
| `DELETE` | `/api/v1/students/{id}` | Delete student and all Azure resources |

### Create a Student

```bash
curl -X POST http://localhost:8000/api/v1/students \
  -H "Content-Type: application/json" \
  -d '{
    "email": "student1@yourtenant.onmicrosoft.com",
    "display_name": "Student One",
    "password": "SecurePass123!",
    "location": "eastus"
  }'
```

### List Students

```bash
curl http://localhost:8000/api/v1/students
```

### Delete a Student

```bash
curl -X DELETE http://localhost:8000/api/v1/students/<student-id>
```

## Provisioning Flow

When you create a student, the API:

1. Creates a **Microsoft Entra ID user** via Microsoft Graph
2. Creates an **Azure Resource Group** in the specified region
3. Assigns the **Contributor** RBAC role to the user on that resource group
4. Persists the student record in SQLite

If any step fails, previously created resources are rolled back automatically.

When you delete a student, the API initiates resource group deletion (Azure completes this asynchronously), deletes the Entra ID user, and removes the database record.

## Migrating to PostgreSQL

Update `DATABASE_URL` in `.env`:

```
DATABASE_URL=postgresql+psycopg://user:password@localhost:5432/azure_learning
```

Install the PostgreSQL driver:

```bash
pip install psycopg[binary]
```

No code changes are required — SQLAlchemy abstracts the database layer.

## Extending the Platform

The service layer is designed for future additions:

- **VM provisioning** — add methods to `AzureResourceService` using `azure-mgmt-compute`
- **Frontend** — consume the REST API from any SPA; CORS is enabled
- **Authentication** — add API key or OAuth middleware in `dependencies.py`
- **Async job queue** — offload long-running RG deletes to Celery or Azure Functions

## Security Notes

- Never commit `.env` or secrets to source control
- Use Azure Key Vault for secrets in production
- Restrict service principal permissions to the minimum required scope
- Student passwords are sent once at creation; they are not stored in the database
- Enable HTTPS and authentication before exposing this API publicly

## License

MIT
