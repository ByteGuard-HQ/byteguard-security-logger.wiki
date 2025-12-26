### Installation

This package is published and installed via [NuGet](https://www.nuget.org/packages/ByteGuard.SecurityLogger).

Reference the package in your project:

```bash
dotnet add package ByteGuard.SecurityLogger
```

## Usage

Instantiate a new `SecurityLogger` instance using either the constructor or the `ILogger` extensions: `AsSecurityLogger()`.

```csharp
ILogger logger = /* resolve or create ILogger */

var configuration = new SecurityLoggerConfiguration
{
    AppId = "MyApp"
}

// Using constructor
var securityLogger = new SecurityLogger(logger, configuration);

// Using ILogger extensions
var securityLogger = logger.AsSecurityLogger(configuration);
```

Log your security events:

```csharp
var user = //...

securityLogger.AuthnLoginSuccess(
    "User {UserId} successfully logged in.",
    userId: user.Id,
    args: user.Id
)
```### 