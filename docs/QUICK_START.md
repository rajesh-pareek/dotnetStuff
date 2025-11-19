# Quick Start Guide - Running dm-api Locally

## ✅ Prerequisites Checklist

Before starting, ensure you have:

- [X] **.NET 8.0 SDK** installed
- [X] **SQL Server** connection (you mentioned you have remote DB)
- [X] **Visual Studio** or **VS Code** with C# extension
- [X] **Git** (already done - you cloned the repo)
- [X] **Connection strings** configured (you mentioned this is done)

---

## 🚀 Step-by-Step Setup

### Step 1: Verify .NET Installation

```bash
cd /Users/rajeshpareek/Downloads/afterLongBreak/dm-api
dotnet --version
```

**Expected output**: Should show version 8.0.x or higher

If not installed, download from: https://dotnet.microsoft.com/download/dotnet/8.0

---

### Step 2: Verify Connection Strings

Check your `appsettings.json` or `appsettings.Local.json` file:

```json
{
  "ConnectionStrings": {
    "RollOnDispatchDatabase": "Data Source=YOUR_SERVER; Initial Catalog=dmapp; User Id=YOUR_USER; Password=YOUR_PASSWORD; MultipleActiveResultSets=False;Encrypt=False;TrustServerCertificate=True;",
    "TenantDatabase": "Data Source=YOUR_SERVER; Initial Catalog={0}; User Id={0}; Password={1}; MultipleActiveResultSets=False;Encrypt=False;TrustServerCertificate=True;"
  }
}
```

**Important**: For local development, create `appsettings.Local.json` to override settings without committing secrets:

```bash
cd RollOnDispatch
cat > appsettings.Local.json << 'EOF'
{
  "ConnectionStrings": {
    "RollOnDispatchDatabase": "YOUR_ACTUAL_CONNECTION_STRING_HERE"
  }
}
EOF
```

---

### Step 3: Restore NuGet Packages

```bash
cd /Users/rajeshpareek/Downloads/afterLongBreak/dm-api
dotnet restore RollOnDispatch.sln
```

This will download all required dependencies from NuGet and Azure DevOps feeds.

**Note**: If you get authentication errors for Azure DevOps feeds, you may need to:

1. Check `nuget.config` file
2. Ensure you have access to the private NuGet feeds
3. Ask your team for the feed access token

---

### Step 4: Build the Solution

```bash
dotnet build RollOnDispatch.sln --configuration Debug
```

**Expected output**:

```
Build succeeded.
    0 Warning(s)
    0 Error(s)
```

If you get errors, note them down - we'll troubleshoot.

---

### Step 5: Run Database Migrations (if needed)

If the database is not set up yet, apply migrations:

```bash
cd RollOnDispatch
dotnet ef database update --project ../RollOnDispatch.Data/RollOnDispatch.Data.csproj
```

**Note**: If `dotnet ef` command is not found, install it:

```bash
dotnet tool install --global dotnet-ef
```

---

### Step 6: Configure Required Settings

Update these minimum settings in `appsettings.Local.json`:

```json
{
  "ConnectionStrings": {
    "RollOnDispatchDatabase": "YOUR_CONNECTION_STRING"
  },
  "AppSecret": "YourSecretKeyForJWT_AtLeast32Characters!!",
  "JWTConfig": {
    "Issuer": "ITT-RollOnDispatch-Service",
    "Audience": "ITT-RollOnDispatch-User"
  },
  "Hangfire": {
    "AdminUser": "admin",
    "BasicAuthPass": "YourHangfirePassword123!"
  }
}
```

---

### Step 7: Run the Application

**Option A: Using dotnet CLI**

```bash
cd /Users/rajeshpareek/Downloads/afterLongBreak/dm-api/RollOnDispatch
dotnet run
```

**Option B: Using dotnet watch (hot reload)**

```bash
cd /Users/rajeshpareek/Downloads/afterLongBreak/dm-api/RollOnDispatch
dotnet watch run
```

**Expected output**:

```
info: Microsoft.Hosting.Lifetime[14]
      Now listening on: http://localhost:5000
info: Microsoft.Hosting.Lifetime[0]
      Application started. Press Ctrl+C to shut down.
```

---

### Step 8: Access the Application

Once running, you can access:

1. **Swagger UI**: http://localhost:5000/swagger

   - Interactive API documentation
   - Test endpoints directly
2. **Hangfire Dashboard**: http://localhost:5000/hangfire

   - Username: (from appsettings)
   - Password: (from appsettings)
   - Monitor background jobs
3. **API Base URL**: http://localhost:5000/api/

---

## 🔧 Common Issues & Solutions

### Issue 1: NuGet Package Restore Fails

**Error**: Unable to load the service index for source...

**Solution**:

```bash
# Clear NuGet cache
dotnet nuget locals all --clear

# Restore again
dotnet restore RollOnDispatch.sln
```

If Azure DevOps feed authentication fails:

- Check with your team for the `FEED_ACCESSTOKEN`
- You may need to configure credentials in `nuget.config`

---

### Issue 2: Database Connection Fails

**Error**: Cannot open database "dmapp"...

**Solutions**:

1. Verify SQL Server is running and accessible
2. Test connection string using a tool like Azure Data Studio or SQL Server Management Studio
3. Check firewall rules if using remote database
4. Ensure the database exists or create it:
   ```sql
   CREATE DATABASE dmapp;
   ```

---

### Issue 3: Missing AppSecret or JWT Configuration

**Error**: Unable to access environment variable: AppSecret

**Solution**:
Add to `appsettings.Local.json`:

```json
{
  "AppSecret": "YourSecretKey_MustBe32CharsOrMore!!"
}
```

---

### Issue 4: Port Already in Use

**Error**: Address already in use

**Solution**:
Change the port in `Properties/launchSettings.json` or run with a different port:

```bash
dotnet run --urls "http://localhost:5001"
```

---

### Issue 5: Build Errors Related to QuickBooks or Other Libraries

**Error**: Package 'QuickBooks.Library' not found

**Solution**:
These are likely private packages. Options:

1. Ask your team for access to the Azure DevOps feed
2. Temporarily comment out references in `.csproj` if not needed for local dev
3. Get the feed credentials from your team lead

---

## 🧪 Testing the API

### 1. Check Health (if health endpoint exists)

```bash
curl http://localhost:5000/api/version
```

### 2. Test Authentication

You'll need to authenticate first. Check if there's a login endpoint:

```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "username": "your_username",
    "password": "your_password"
  }'
```

This should return a JWT token.

### 3. Use Swagger UI

The easiest way to test:

1. Go to http://localhost:5000/swagger
2. Click "Authorize" button
3. Enter: `Bearer YOUR_JWT_TOKEN`
4. Try different endpoints

---

## 🐳 Alternative: Run with Docker (if SQL Server needed locally)

If you need a local SQL Server:

```bash
cd /Users/rajeshpareek/Downloads/afterLongBreak/dm-api

# Start SQL Server and other services
docker-compose up -d

# This will start:
# - SQL Server on port 1433
# - Azurite (Azure Storage emulator)
# - MQTT broker
```

Default SQL Server credentials from docker-compose:

- Server: `localhost,1433`
- Username: `sa`
- Password: `Intimet3c!`

---

## 📝 Development Workflow

1. **Start the API**:

   ```bash
   cd /Users/rajeshpareek/Downloads/afterLongBreak/dm-api/RollOnDispatch
   dotnet watch run
   ```
2. **Make code changes** - the app will auto-reload
3. **Test via Swagger**: http://localhost:5000/swagger
4. **View logs** in the terminal
5. **Debug in VS Code**: Use F5 with the debugger

---

## 🔍 Useful Commands

### Check what's running

```bash
# Find process using port 5000
lsof -i :5000

# Kill if needed
kill -9 <PID>
```

### Build specific project

```bash
dotnet build RollOnDispatch/RollOnDispatch.csproj
```

### Run tests

```bash
dotnet test UnitTests/UnitTests.csproj
```

### Clean build artifacts

```bash
dotnet clean
```

### Create a new migration

```bash
dotnet ef migrations add YourMigrationName --project RollOnDispatch.Data/RollOnDispatch.Data.csproj --startup-project RollOnDispatch/RollOnDispatch.csproj
```

---

## 🎯 Next Steps After Running Successfully

1. ✅ Verify Swagger UI loads
2. ✅ Test a simple GET endpoint
3. ✅ Check Hangfire dashboard
4. ✅ Review the logs for any warnings
5. ✅ Set up your IDE (VS Code or Visual Studio)
6. ✅ Explore the BACKEND_MASTERY_GUIDE.md

---

## 🆘 Still Having Issues?

### Collect Debug Information

```bash
# Check .NET info
dotnet --info

# Check if the app compiles
dotnet build --verbosity detailed

# Run with verbose logging
cd RollOnDispatch
ASPNETCORE_ENVIRONMENT=Local dotnet run --verbosity detailed
```

### Common Commands for Troubleshooting

```bash
# Check all installed .NET SDKs
dotnet --list-sdks

# Check SQL Server connectivity (if using docker)
docker exec -it dm-api-sqlserver-1 /opt/mssql-tools/bin/sqlcmd -S localhost -U sa -P 'Intimet3c!'

# View docker logs
docker-compose logs -f sqlserver
```

---

## 📋 Pre-Flight Checklist

Before asking for help, verify:

- [ ] .NET 8.0 SDK is installed
- [ ] Connection string is correct and DB is accessible
- [ ] All NuGet packages restored successfully
- [ ] Solution builds without errors
- [ ] AppSecret and JWT config are set
- [ ] No port conflicts (5000 is free)
- [ ] Environment variables are set if required

---

**Good luck! 🚀**

Once you get it running, you'll be ready to start exploring and mastering the backend!
