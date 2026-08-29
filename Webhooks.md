Webhooks allow an application to react to Manus task events without repeatedly polling `ListMessages` or `GetTask`. The SDK can create, list, and delete webhook registrations; it can retrieve the webhook public key; and it provides small helpers for decoding an incoming JSON body and recognizing task event states. [1] [2]

> **Security boundary.** `ParseWebhookPayload` validates JSON syntax and requires a non-empty `event_type`. It does **not** verify an HTTP signature, enforce an authentication scheme, or perform replay protection. Your HTTP handler must apply the verification and exposure requirements prescribed by the official Manus webhook documentation before treating a payload as trusted. [1] [3]

## Register a webhook

Pass a non-empty endpoint URL in `WebhookConfig`. In API v2, the SDK sends only the `url` field. The `Events` field remains on `WebhookConfig` for source compatibility but is ignored, so new code should not depend on it to subscribe to a subset of events. [1] [2]

```go
webhook, err := client.CreateWebhook(&manusai.WebhookConfig{
    URL: "https://example.com/webhooks/manus",
})
if err != nil {
    return err
}

fmt.Println(webhook.WebhookID)
```

The response includes `WebhookID`, `OK`, and `RequestID`. Store the webhook ID if the registration must later be removed. [2]

## Build an HTTP handler

The following handler restricts the endpoint to POST requests, bounds body reading according to an application policy, parses the SDK payload, and dispatches by helper predicates. Replace the signature-verification placeholder with the mechanism specified by Manus. [1] [3]

```go
func handleManusWebhook(w http.ResponseWriter, r *http.Request) {
    if r.Method != http.MethodPost {
        http.Error(w, "method not allowed", http.StatusMethodNotAllowed)
        return
    }
    defer r.Body.Close()

    // Verify the request signature and replay protection here.

    body, err := io.ReadAll(http.MaxBytesReader(w, r.Body, 1<<20))
    if err != nil {
        http.Error(w, "could not read request", http.StatusBadRequest)
        return
    }

    payload, err := manusai.ParseWebhookPayload(body)
    if err != nil {
        http.Error(w, "invalid webhook payload", http.StatusBadRequest)
        return
    }

    switch {
    case manusai.IsTaskCreated(payload):
        log.Printf("task created: %#v", manusai.GetTaskDetail(payload))
    case manusai.IsTaskCompleted(payload):
        log.Printf("task completed: %#v", manusai.GetTaskDetail(payload))
    case manusai.IsTaskAskingForInput(payload):
        log.Printf("task requires user input: %#v", manusai.GetTaskDetail(payload))
    case manusai.IsTaskStopped(payload):
        log.Printf("task stopped: %#v", manusai.GetTaskDetail(payload))
    default:
        log.Printf("unhandled event: %s", payload.EventType)
    }

    w.WriteHeader(http.StatusOK)
}
```

`WebhookPayload` contains `EventType` and a dynamic `TaskDetail` map. It intentionally preserves task detail as `map[string]interface{}` so consumers can inspect the event shape supplied by the API. [2]

## Event helper semantics

The helper predicates have precise, limited semantics. They do not infer task success from arbitrary status fields. [1]

| Helper | Returns `true` when |
| --- | --- |
| `IsTaskCreated(payload)` | `payload` is non-nil and `EventType` is `task_created`. |
| `IsTaskStopped(payload)` | `payload` is non-nil and `EventType` is `task_stopped`. |
| `IsTaskCompleted(payload)` | It is a stopped event and `TaskDetail["stop_reason"]` is the string `finish`. |
| `IsTaskAskingForInput(payload)` | It is a stopped event and `TaskDetail["stop_reason"]` is the string `ask`. |
| `GetTaskDetail(payload)` | Returns the task-detail map, or nil for a nil payload. |
| `GetAttachments(payload)` | Returns `TaskDetail["attachments"]` only when it is `[]interface{}`; otherwise nil. |

When `IsTaskAskingForInput` is true, use the detail map to obtain the context and call `ConfirmAction` only after your application has gathered the appropriate input. The SDK forwards the input map without validating its remote schema. [1] [4]

## Inspect and remove registrations

`ListWebhooks` returns registered `Webhook` values in `WebhookListResponse.Webhooks`; their fields include ID, URL, status, and creation timestamp. `DeleteWebhook` requires a non-empty webhook ID and returns only an error. [1] [2]

```go
list, err := client.ListWebhooks()
if err != nil {
    return err
}
for _, hook := range list.Webhooks {
    fmt.Println(hook.ID, hook.URL, hook.Status)
}

if err := client.DeleteWebhook("webhook_123"); err != nil {
    return err
}
```

Use `GetWebhookPublicKey` when implementing the signature-verification process defined by the official API. The response includes the `PublicKey` and `Algorithm` fields returned by the service; the cryptographic verification itself belongs in application code. [1] [2] [3]

```go
key, err := client.GetWebhookPublicKey()
if err != nil {
    return err
}
fmt.Println(key.Algorithm)
```

## References

[1]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/webhook.go "Webhook payload helpers, v2.2.0"
[2]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/client.go "Webhook client methods, v2.2.0"
[3]: https://open.manus.im/docs/v2/introduction "Manus API v2 documentation"
[4]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/types.go "Webhook and confirmation response types, v2.2.0"
