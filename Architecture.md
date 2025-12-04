# Architecture

AvitoMiniApp follows a layered architecture pattern, separating concerns between UI, business logic, and data access.

## Project Structure

```
AvitoMiniApp/
├── Models/                 # Data models
│   ├── User.cs            # User entity
│   ├── Ad.cs              # Advertisement entity
│   ├── Category.cs        # Category entity
│   └── CompletedAd.cs     # Completed advertisement entity
├── Services/              # Business logic and data access
│   ├── DatabaseService.cs # Database connection management
│   ├── AuthService.cs     # Authentication logic
│   ├── AdService.cs       # Ad management operations
│   ├── CategoryService.cs # Category operations
│   └── CurrentUser.cs     # Current user session
├── Views/                 # UI windows and controls
│   ├── LoginWindow.xaml   # Login interface
│   ├── MainWindow.xaml    # Main application window
│   ├── AdEditWindow.xaml  # Ad creation/editing
│   └── CompleteAdWindow.xaml # Complete ad dialog
├── Properties/            # Application properties
├── App.xaml              # Application entry point
└── init.sql              # Database initialization script
```

## Architecture Layers

### 1. Presentation Layer (Views)

The presentation layer consists of WPF windows and user controls:

- **LoginWindow**: Handles user authentication
- **MainWindow**: Main application interface with three views:
  - All Ads View: Browse all active ads
  - My Ads View: Manage user's own ads
  - Completed View: View completed ads and statistics
- **AdEditWindow**: Create and edit advertisements
- **CompleteAdWindow**: Mark ads as completed with profit tracking

### 2. Business Logic Layer (Services)

Services encapsulate business logic and data operations:

- **AuthService**: User authentication and session management
- **AdService**: CRUD operations for advertisements
- **CategoryService**: Category management
- **DatabaseService**: Centralized database connection handling
- **CurrentUser**: Singleton pattern for current user state

### 3. Data Layer (Models)

Data models represent database entities:

- **User**: User account information
- **Ad**: Advertisement details
- **Category**: Product/service categories
- **CompletedAd**: Completed advertisement with profit data

## Database Schema

### Users Table
```sql
CREATE TABLE Users (
    UserId INT PRIMARY KEY IDENTITY(1,1),
    Login NVARCHAR(50) UNIQUE NOT NULL,
    Password NVARCHAR(100) NOT NULL,
    Email NVARCHAR(100),
    CreatedAt DATETIME DEFAULT GETDATE()
)
```

### Categories Table
```sql
CREATE TABLE Categories (
    CategoryId INT PRIMARY KEY IDENTITY(1,1),
    Name NVARCHAR(100) NOT NULL
)
```

### Ads Table
```sql
CREATE TABLE Ads (
    AdId INT PRIMARY KEY IDENTITY(1,1),
    UserId INT FOREIGN KEY REFERENCES Users(UserId),
    CategoryId INT FOREIGN KEY REFERENCES Categories(CategoryId),
    Title NVARCHAR(200) NOT NULL,
    Description NVARCHAR(MAX),
    Price DECIMAL(18,2),
    City NVARCHAR(100),
    Status NVARCHAR(20) DEFAULT 'Active',
    CreatedAt DATETIME DEFAULT GETDATE()
)
```

### CompletedAds Table
```sql
CREATE TABLE CompletedAds (
    CompletedId INT PRIMARY KEY IDENTITY(1,1),
    AdId INT FOREIGN KEY REFERENCES Ads(AdId),
    OriginalPrice DECIMAL(18,2),
    FinalPrice DECIMAL(18,2),
    Profit DECIMAL(18,2),
    CompletedAt DATETIME DEFAULT GETDATE()
)
```

## Key Design Patterns

### 1. Singleton Pattern
`CurrentUser` class uses singleton pattern to maintain global user state:

```csharp
public static class CurrentUser
{
    public static User User { get; set; }
}
```

### 2. Service Layer Pattern
All data access is abstracted through service classes, separating UI from data logic.

### 3. MVVM-like Pattern
While not strictly MVVM, the application separates:
- **Views**: XAML files define the UI
- **Code-behind**: Event handlers and view logic
- **Models**: Data structures
- **Services**: Business logic

## Data Flow

1. **User Authentication**:
   ```
   LoginWindow → AuthService → DatabaseService → SQL Server
   ```

2. **Loading Ads**:
   ```
   MainWindow → AdService → DatabaseService → SQL Server
   ```

3. **Creating Ad**:
   ```
   AdEditWindow → AdService → DatabaseService → SQL Server
   ```

## Dependencies

- **Microsoft.Data.SqlClient**: Modern SQL Server data provider
- **FontAwesome.Sharp**: Icon library for WPF
- **.NET 8.0 Windows**: Target framework

## Security Considerations

Current implementation:
- ⚠️ Passwords stored in plain text (see [Issue #10](https://github.com/socdxd/AvitoMiniApp/issues/10))
- Windows Authentication for SQL Server
- TrustServerCertificate enabled for development

Recommended improvements:
- Implement password hashing (bcrypt/PBKDF2)
- Add input validation and sanitization
- Implement role-based access control
- Add audit logging

## CI/CD Pipeline

GitHub Actions workflow (`.github/workflows/build.yml`):

1. Checkout code
2. Setup .NET 8.0
3. Restore dependencies
4. Build in Release configuration
5. Publish application
6. Upload build artifacts

## Future Enhancements

See [Issues](https://github.com/socdxd/AvitoMiniApp/issues) for planned features:
- Photo upload functionality
- Pagination
- Enhanced search and filtering
- User registration
- Password security improvements
