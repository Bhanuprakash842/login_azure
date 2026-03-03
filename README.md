# Flask MySQL Login System - Azure Deployment

A premium Flask application with user authentication, MySQL database integration, and modern CSS styling.

## Local Setup

### 1. Create and Activate Virtual Environment
```powershell
python -m venv .venv
.\.venv\Scripts\activate
```

### 2. Install Dependencies
```powershell
pip install -r requirements.txt
```

### 3. Database Configuration
Update `app.py` or set environment variables for your local MySQL instance:
- `MYSQL_HOST` (default: localhost)
- `MYSQL_USER` (default: root)
- `MYSQL_PASSWORD`
- `MYSQL_DB` (default: user_db)

### 4. Run the Application
```powershell
python app.py
```

---

## Azure Deployment Guide

### 1. Infrastructure Preparation

#### Create the Resource Group
```powershell
az group create --name MyFlaskProjectRG --location southeastasia
```

#### Create the Container Registry
```powershell
az acr create --resource-group MyFlaskProjectRG --name bhanu2026 --sku Basic --admin-enabled true --location southeastasia
```

#### Create the MySQL Flexible Server
```powershell
az mysql flexible-server create `
    --resource-group MyFlaskProjectRG `
    --name bhanu-db-server `
    --location southeastasia `
    --admin-user myadmin `
    --admin-password 'bhanu@7' `
    --sku-name Standard_B1ms `
    --public-access 0.0.0.0
```

### 2. Database Setup

#### Disable SSL Requirement (Optional for easier connection)
```powershell
az mysql flexible-server parameter set --resource-group MyFlaskProjectRG --server-name bhanu-db-server --name require_secure_transport --value OFF
```

#### Create the Application Table
*Note: Ensure your local IP is allowed in the firewall if running this locally.*
```powershell
az mysql flexible-server execute --name bhanu-db-server --admin-user myadmin --admin-password 'bhanu@7' `
    --database-name user_db --querytext "CREATE TABLE users (id INT AUTO_INCREMENT PRIMARY KEY, username VARCHAR(50), password VARCHAR(50));"
```

### 3. Container Management

#### Log in to ACR
```powershell
az acr login --name bhanu2026
```

#### Build and Tag the Docker Image
```powershell
docker build -t bhanu2026.azurecr.io/flask-app:v2 .
```

#### Push to Azure Registry
```powershell
docker push bhanu2026.azurecr.io/flask-app:v2
```

### 4. Deploy to Azure Container Instances (ACI)

#### Get Registry Credentials
```powershell
$ACR_PASSWORD=$(az acr credential show --name bhanu2026 --query "passwords[0].value" -o tsv)
```

#### Deploy the Container
```powershell
az container create `
    --resource-group MyFlaskProjectRG `
    --name bhanu-welcome-app `
    --image bhanu2026.azurecr.io/flask-app:v2 `
    --cpu 2 --memory 2.0 `
    --os-type Linux `
    --command-line "gunicorn --workers 3 --timeout 120 --bind 0.0.0.0:5000 app:app" `
    --registry-login-server bhanu2026.azurecr.io `
    --registry-username bhanu2026 `
    --registry-password $ACR_PASSWORD `
    --dns-name-label bhanu-welcome-project `
    --ports 5000 `
    --location southeastasia `
    --environment-variables `
        MYSQL_HOST="bhanu-db-server.mysql.database.azure.com" `
        MYSQL_USER="myadmin" `
        MYSQL_PASSWORD="bhanu@7" `
        MYSQL_DB="user_db"
```

## Features
- **Modern Authentication**: User registration and login using MySQL.
- **Azure Cloud Ready**: Fully containerized and optimized for Azure Container Instances.
- **Premium UI**: Responsive design with Inter font and glassmorphism.
- **Secure**: Environment variable configuration for sensitive data.
