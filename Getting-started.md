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
```

## API Design

`ByteGuard.SecurityLogger` implements the **full OWASP Logging Vocabulary**: every event type defined by OWASP exists as a corresponding method on `SecurityLogger`.

### One method per event (plus an overload with metadata)

For each OWASP event type, `SecurityLogger` exposes two overloads:

1. A minimal overload for logging the event with just the event label parameters.

```csharp
securityLogger.Log{event}(
    string message,
    /* event label arguments (varies by event) */,
    params object?[] args
)
```

2. An overload that additionally accepts a `SecurityEventMetadata` object for richer, OWASP-recommended context (_client IP, hostname, request URI, etc._).

```csharp
securityLogger.Log{event}(
    string message,
    /* event label arguments (varies by event) */,
    SecurityEventMetadata metadata,
    params object?[] args
)
```

### Parameter order (always the same)

| Parameter             | Description                                                                                                                                                                                                                                             |
| --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `message`             | The human readable log message (_typically a message template_)                                                                                                                                                                                         |
| Event label arguments | These are the values required to form the OWASP event label, e.g.: `authn_login_success:{userId}` and `authz_fail:{userId,resource}` (_depending on the even type_). These are all nullable and will not be present in the label if provided as `null`. |
| `metadata`            | Additional structured context recommended by OWASP (source IP, host, request URI, etc.) (_Only in the metadata method overload_)                                                                                                                        |
| `args`                | The message template arguments from the 1st parameters                                                                                                                                                                                                  |

### Example

If an event label requires a `userId`, the call becomes:

```csharp
// Providing user ID produces label: authn_login_success:userOne
var userId = "userOne";
securityLogger.LogAuthnLoginSuccess(
    "User {UserId} logged in successfully from {Ip}",   // Message template
    userId,                                             // Label parameters
    userId, ip);                                        // Template args

// Without providing user ID produces label: authn_login_success
securityLogger.LogAuthnLoginSuccess(
    "User {UserId} logged in successfully from {Ip}",   // Message template
    null,                                               // Label parameters
    userId, ip);                                        // Template args
```

If you want to add OWASP-style context, use the metadata overload:

```csharp
securityLogger.LogAuthnLoginSuccess(
    "User {UserId} logged in successfully from {Ip}",   // Message template
    userId,                                             // Label parameters
    new SecurityEventMetadata                           // Event metadata
    {
        SourceIp = ip,
        Hostname = host,
        RequestUri = requestUri
    },
    userId, ip);                                        // Template args
```

> ℹ️ **Note:** The exact label arguments vary per event type, based on the OWASP Logging Vocabulary definition.