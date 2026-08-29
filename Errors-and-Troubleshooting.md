`manus-ai-go` returns ordinary Go `error` values. Its exported error types expose a human-readable `Message`, an HTTP `StatusCode` when a response was received, and an optional wrapped `Err`. All three implement `Unwrap`, so they work with `errors.As` and `errors.Is`. [1]

## Error types

| Type | When the SDK returns it | `StatusCode` |
| --- | --- | --- |
| `*manusai.ValidationError` | Invalid local input or an HTTP 400 response. | `0` for local validation; 400 for the corresponding API response. |
| `*manusai.AuthenticationError` | Missing/invalid client credentials locally, or an HTTP 401/403 response. | `0` for local initialization validation; 401 or 403 for the corresponding API response. |
| `*manusai.Error` | Other API failures, request construction, transport, response-body, upload, or decoding failures. | `0` if no HTTP response was received; otherwise the response status. |

The client maps only 400, 401, and 403 to the specialized types. Every other response status of 400 or higher becomes `*manusai.Error`. [2]

## Classify errors with `errors.As`

Use `errors.As` rather than matching formatted error strings. This keeps application logic resilient if the SDK improves its messages in a future release. [1]

```go
_, err := client.GetTask("missing-task")
if err != nil {
    var authErr *manusai.AuthenticationError
    var validationErr *manusai.ValidationError
    var apiErr *manusai.Error

    switch {
    case errors.As(err, &authErr):
        log.Printf("authentication failed (status=%d): %s", authErr.StatusCode, authErr.Message)
    case errors.As(err, &validationErr):
        log.Printf("request is invalid (status=%d): %s", validationErr.StatusCode, validationErr.Message)
    case errors.As(err, &apiErr):
        log.Printf("Manus request failed (status=%d): %s", apiErr.StatusCode, apiErr.Message)
    default:
        log.Printf("unexpected failure: %v", err)
    }
    return err
}
```

The specialized error types do not embed `*manusai.Error`; they are three separate types with the same exported fields. Check each type explicitly when the distinction matters. [1]

## Local validation failures

Several common mistakes return a `ValidationError` before any network request. This gives callers a fast, deterministic way to correct malformed inputs. [2]

| Operation | Examples of rejected input |
| --- | --- |
| `NewClient` | Nil client option, nil HTTP client, invalid/non-HTTP base URL, both authentication modes. |
| `CreateTask` | Blank prompt or an attachment that is not `map[string]interface{}`. |
| Task methods | Blank task ID; nil/no-field `TaskUpdate`; blank message; blank event ID for confirmation. |
| File methods | Blank filename, upload URL, or file ID. |
| Webhook methods | Nil configuration, blank URL, or blank webhook ID. |
| Project, agent, website methods | Blank project name, blank agent ID/no agent fields, blank task/website ID, or an empty website update. |

> **Use a pointer for explicitly false booleans.** A zero-value `bool` cannot express “send false” for fields such as `InteractiveMode` or `EnableVisibleInTaskList`; create a `bool` variable and pass its address instead. [3]

## Network and response failures

When HTTP request creation, the network operation, response reading, JSON marshaling, or response decoding fails, the client returns `*manusai.Error`. The SDK caps API response-body reads at 4 MiB; a response that exceeds this limit is returned as an error rather than being decoded. [2]

For an upload, `UploadFileContent` also returns `*manusai.Error` whenever the PUT response is not in the 2xx range. The upload method uses the configured `http.Client`, making client timeouts and transports relevant to both API and upload calls. [2]

## Troubleshooting table

| Symptom | Likely SDK-level cause | Action |
| --- | --- | --- |
| `API key or bearer token cannot be empty` | No usable credential was supplied to `NewClient`. | Set one authentication mode and check that the environment value reaches the process. |
| `API key and bearer token cannot be used together` | Both authentication modes were configured. | Choose either API-key authentication or bearer-token authentication. |
| `Base URL must use HTTP or HTTPS` | A malformed or unsupported test base URL was passed. | Use an absolute `http://` or `https://` URL. |
| `No valid update fields provided` | `TaskUpdate` has no supported non-nil fields. | Set `Title`, `ShareVisibility`, or `EnableVisibleInTaskList`. |
| `Manus API v2 does not provide a file-list endpoint` | `ListFiles` was called. | Preserve file IDs from `CreateFile`, then call `GetFile` or `DeleteFile`. |
| Webhook payload is rejected | The body is invalid JSON or lacks `event_type`. | Validate the producer and implement signature checking before parsing. |
| `status=0` on an SDK error | The failure happened before a usable HTTP response. | Inspect `Message` and any wrapped error; review DNS, network, timeout, or request configuration. |

## Version compatibility note

The SDK renamed its general error type from `ManusAIError` to `Error` to follow Go naming conventions. Update type assertions and `errors.As` variables accordingly when migrating older code. [4]

```go
// Before migrating (older SDK line):
// var oldErr *manusai.ManusAIError

// In v2.2.0:
var currentErr *manusai.Error
```

## References

[1]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/errors.go "SDK error types, v2.2.0"
[2]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/client.go "Validation and HTTP error handling, v2.2.0"
[3]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/types.go "Pointer-valued task options, v2.2.0"
[4]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/README.md "Error-type migration note, v2.2.0"
