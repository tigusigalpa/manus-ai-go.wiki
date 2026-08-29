Version 2 of `manus-ai-go` targets Manus API v2. The module path, request shape, authentication header, endpoint conventions, and selected task fields differ from older integrations. Update all of these as a single migration rather than mixing v1 and v2 assumptions. [1]

## Essential changes

| Area | Older integration | v2 SDK integration |
| --- | --- | --- |
| Go import | Earlier module path | `github.com/tigusigalpa/manus-ai-go/v2` |
| API version | Earlier API conventions | Manus API v2 conventions |
| Authentication | Earlier client configuration | `x-manus-api-key` for API-key mode, or bearer authentication through `WithBearerToken` |
| Endpoint naming | Earlier endpoint names | v2-style endpoints such as `/v2/task.create` |
| Task prompt | Earlier payload construction | Structured `message.content` with a text item |
| General error | `*manusai.ManusAIError` | `*manusai.Error` |

The `/v2` suffix is mandatory in both `go get` and `import` statements. It is Go's major-version module mechanism and selects the v2 SDK line. [1] [2]

```bash
go get github.com/tigusigalpa/manus-ai-go/v2
```

```go
import manusai "github.com/tigusigalpa/manus-ai-go/v2"
```

## Client initialization

Use `NewClient(apiKey)` for API-key authentication. The v2 client sends its API key in `x-manus-api-key`; do not add an `Authorization` header through code that assumes the old workflow. For OAuth, supply an empty key and `WithBearerToken(accessToken)`. The client rejects a configuration that includes both values. [3]

```go
// API key
apiKeyClient, err := manusai.NewClient(os.Getenv("MANUS_AI_API_KEY"))
if err != nil {
    return err
}
_ = apiKeyClient

// OAuth bearer token
// Use this alternative instead of API-key initialization, not alongside it.
oauthClient, err := manusai.NewClient("", manusai.WithBearerToken(accessToken))
if err != nil {
    return err
}
_ = oauthClient
```

## Task creation

Do not handcraft a legacy task body. `CreateTask` creates the API v2 `message.content` structure for the prompt and adds options to their documented locations. Attachments, connectors, and skills are nested in the `message` object. [3]

```go
hidden := true
interactive := true

task, err := client.CreateTask("Summarize the migration plan.", &manusai.TaskOptions{
    AgentProfile:    manusai.AgentProfileManus16,
    Title:           "v2 migration",
    HideInTaskList:  &hidden,
    InteractiveMode: &interactive,
})
if err != nil {
    return err
}
_ = task
```

## Renamed and compatibility fields

The SDK preserves several fields or constants so downstream projects can compile while they migrate. New code should use the current names and semantics. [1] [4]

| Compatibility member | Use in new code | SDK behaviour |
| --- | --- | --- |
| `TaskOptions.EnableAskUser` | `TaskOptions.InteractiveMode` | Used only if `InteractiveMode` is nil. |
| `TaskUpdate.HideInTaskList` | `TaskUpdate.EnableVisibleInTaskList` | Inverted and used only if the current field is nil. |
| `WebhookConfig.Events` | Do not use for v2 subscriptions. | Ignored by the v2 request. |
| `AgentProfileSpeed` | `AgentProfileManus16`, `AgentProfileManus16Lite`, or `AgentProfileManus16Max` | Compatibility constant; not accepted by API v2. |
| `AgentProfileQuality` | `AgentProfileManus16`, `AgentProfileManus16Lite`, or `AgentProfileManus16Max` | Compatibility constant; not accepted by API v2. |
| `ListFiles` | Preserve `FileID` values and use `GetFile`/`DeleteFile`. | Always returns a validation error because v2 has no file-list endpoint. |
| `ManusAIError` | `Error` | The general error type was renamed. |

## Update the task visibility code

In v2, the current update field expresses visibility positively. Use a pointer so the client can distinguish “not supplied” from `false`. [3] [4]

```go
visible := true
_, err := client.UpdateTask(taskID, &manusai.TaskUpdate{
    EnableVisibleInTaskList: &visible,
})
```

If existing code still supplies `HideInTaskList`, the SDK converts it to the inverse `enable_visible_in_task_list` request value only when the newer field is nil. This makes incremental migration safe but should not prevent a codebase-wide rename. [3]

## Validation checklist

After changing imports, compile and test the dependent application. Then confirm the following: exactly one authentication mode is configured; task prompts are non-empty; current agent-profile constants are used; task visibility uses `InteractiveMode` and `EnableVisibleInTaskList`; and file tracking does not call `ListFiles`. Consult [Tasks](Tasks), [Files and Attachments](Files-and-Attachments), and [Errors and Troubleshooting](Errors-and-Troubleshooting) for the current behaviour. [1] [3] [4]

## References

[1]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/README.md "v2 migration notes, v2.2.0"
[2]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/go.mod "v2 module path, v2.2.0"
[3]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/client.go "v2 request construction, v2.2.0"
[4]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/types.go "Compatibility fields and option types, v2.2.0"
