`ByteGuard.SecurityLogger` implements the full OWASP Logging Vocabulary, but real-world systems often need a little extra: product-specific events, domain events, or organization-internal event naming conventions.

To support that, the package exposes the same base `Log(...)` method that all vocabulary-specific methods use internally. You can call it directly to log custom events while still benefiting from the same metadata model and formatting behavior.

> **⚠️ WARNING:** Never log credentials, secrets, tokens, API keys, or raw sensitive payloads.

## The base Log() method
```csharp
Log(
    string @event,
    LogLevel level,
    string message,
    SecurityEventMetadata metadata,
    params object?[] args
)
```

### Parameters
| Name | Description |
| --- | --- |
| `@event` | The event type identifier. This is typically an OWASP event type (_e.g., `authn_success`_), but when extending the vocabulary, this is where you provide your own event name. | 
| `level` | The wanted `Microsoft.Extensions.Logging.LogLevel` to emit. |
| `message` | A message template (_same convention as `ILogger`_), e.g. `"User {UserId} attempted to access {Resource}"`. |
| `metadata` | A `SecurityEventMetadata` instance containing structured context for the event (_e.g., who, what, where_). This keeps logs consistent and queryable. |
| `args` | Message-template values for `message`, just like `ILogger.LogInformation("Hello {Name}", name)`. |

## When would you extend the vocabulary?
Extend the vocabulary when:
- You have events not covered by OWASP’s vocabulary.
- You want more granular event types than the standard provides.
- You want domain-aligned events (e.g., `billing_refund_requested`, `order_checkout_fail_fraud`).
- You want to standardize internal event naming across multiple services.

## Example: Log a custom event directly
```csharp
securityLogger.Log(
    "billing_refund_requested",
    evel: LogLevel.Information,
    message: "Refund requested for order {OrderId} by user {UserId}",
    metadata: new SecurityEventMetadata
    {
        // Populate relevant metadata fields for your package model
        // e.g. SourceIp = sourceIp,
        //      Hostname = hostname,
        //      RequestMethod = requestMethod,
        //      ...
    },
    orderId, userId
)
```

This produces a log event that behaves like any built-in vocabulary method.

## Best practice: wrap your custom events in extensions

If you have more than a handful of custom events, don’t scatter `Log(...)` calls across the codebase. Create strongly-named helper methods (just like the OWASP ones) so your team gets:

- discoverability (IntelliSense)
- consistency (same message templates)
- fewer typos in event types
- centralized changes if you ever rename events

### Example
```csharp
public static class BillingSecurityLoggerExtensions
{
    public static void LogBillingRefundRequested(
        this ISecurityLogger logger,
        string message,
        string userId,
        string orderId,
        SecurityEventMetadata metadata,
        params object?[] args)
    {
        // Use the EventLabelBuilder to build an appropriate event label by OWASP standards
        // This will result in the following label (userId = "TestUser", OrderId = "abd-123"):
        //     "billing_refund_requested:TestUser, abd-123"
        var @event = EventLabelBuilder.BuildEventString("billing_refund_requested", userId, orderId);

        logger.Log(
            @event,
            LogLevel.Information,
            message,
            metadata,
            args
        );
    }

    public static void LogBillingRefundRequestDenied(
        this ISecurityLogger logger,
        string message,
        string userId,
        string orderId,
        string reason,
        SecurityEventMetadata metadata,
        args)
    {
        var @event = EventLabelBuilder.BuildEventString("billing_refund_request_denied", userId, orderId, reason);

        logger.Log(
            @event,
            LogLevel.Warning,
            message,
            metadata,
            args
        );
    }
}
```

Now your application code stays clean:
```csharp
logger.LogBillingRefundRequested(
    "Billing refund requested by user {UserId} on order {OrderId}",
    userId,
    orderId,
    metadata,
    userId, orderId);
```

## Summary
- Use the exposed `Log()` method to extend the logging vocabulary.
- Keep event naming consistent (_lowercase, underscore_separated, domain/category-prefixed_).
- Prefer extension methods for consistency and discoverability.
- Continue using `SecurityEventMetadata` so your extended vocabulary logs remain structured and queryable.