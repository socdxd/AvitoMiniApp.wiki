# Installation Guide

This guide will help you set up AvitoMiniApp on your local machine.

## Prerequisites

Before you begin, ensure you have the following installed:

- Windows 10/11
- [.NET 8.0 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- SQL Server Express (or higher)
- Git (optional, for cloning the repository)

## Step 1: Clone the Repository

```bash
git clone https://github.com/socdxd/AvitoMiniApp.git
cd AvitoMiniApp
```

Or download the latest release from the [Releases page](https://github.com/socdxd/AvitoMiniApp/releases).

## Step 2: Set Up the Database

1. Open SQL Server Management Studio (SSMS)
2. Connect to your SQL Server instance (typically `localhost\SQLEXPRESS`)
3. Open the `init.sql` file located in the project root
4. Execute the script to create the database and tables

```sql
-- The init.sql script will:
-- 1. Create the AvitoMiniDB database
-- 2. Create Users, Categories, Ads, and CompletedAds tables
-- 3. Insert sample data
```

## Step 3: Configure Connection String

The application is pre-configured to connect to `localhost\SQLEXPRESS`. If your SQL Server instance has a different name, update the connection string in:

**File**: `Services/DatabaseService.cs`

```csharp
private string connectionString = "Server=YOUR_SERVER_NAME;Database=AvitoMiniDB;Integrated Security=true;TrustServerCertificate=true;";
```

## Step 4: Restore NuGet Packages

Open a terminal in the project directory and run:

```bash
dotnet restore
```

This will install the required NuGet packages:
- Microsoft.Data.SqlClient (6.1.3)
- FontAwesome.Sharp (6.6.0)

## Step 5: Build the Application

```bash
dotnet build
```

## Step 6: Run the Application

```bash
dotnet run
```

Or open the solution in Visual Studio and press F5.

## Default Login Credentials

After setting up the database, you can log in with these credentials:

**Admin Account:**
- Username: `admin`
- Password: `admin`

**Regular User Account:**
- Username: `user1`
- Password: `pass123`

## Troubleshooting

### Connection Error

If you get a connection error:
- Verify SQL Server is running
- Check if the instance name is correct (`localhost\SQLEXPRESS`)
- Ensure Windows Authentication is enabled

### Build Errors

If you encounter build errors:
- Make sure .NET 8.0 SDK is installed
- Run `dotnet clean` then `dotnet restore`
- Check that all NuGet packages are restored

### Missing Icons

If FontAwesome icons don't appear:
- Ensure FontAwesome.Sharp package is installed
- Rebuild the solution

## Next Steps

- Read the [Architecture](Architecture) guide to understand the codebase
- Check the [User Guide](User-Guide) to learn how to use the application
