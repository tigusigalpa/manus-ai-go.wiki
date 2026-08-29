Tasks are the central resource in `manus-ai-go`. The client can create a task, retrieve its details, page through task summaries, change supported metadata, continue its conversation, request cancellation, submit input for an action, and delete the task. All task methods validate a blank task ID before making a request. [1]

## Create a task

`CreateTask(prompt, options)` accepts a non-empty prompt and optional `*TaskOptions`. The SDK serializes the prompt as the first text item in `message.content`; configured connectors, skills, and attachments are placed in that message object, while task-level options are placed in the request payload. [1]

```go
interactive := true
hidden := false

task, err := client.CreateTask("Summarize this design decision.", &manusai.TaskOptions{
    AgentProfile:     manusai.AgentProfileManus16,
    Locale:           "en-US",
    Title:            "Design summary",
    ShareVisibility:  "private",
    HideInTaskList:   &hidden,
    InteractiveMode:  &interactive,
    ProjectID:        "project_123",
    Connectors:       []string{"connector_123"},
    EnableSkills:     []string{"skill_123"},
    ForceSkills:      []string{"skill_456"},
})
if err != nil {
    return err
}

fmt.Println(task.TaskID, task.TaskURL)
```

`TaskOptions` uses zero values as “not provided.” Pointer booleans are intentional: use a non-nil `*bool` when the request must explicitly include `true` or `false`. [2]

| `TaskOptions` field | Request field or placement | Notes |
| --- | --- | --- |
| `AgentProfile` | `agent_profile` | Prefer a current SDK profile constant. |
| `Locale` | `locale` | Passed only when non-empty. |
| `Title` | `title` | Passed only when non-empty. |
| `ShareVisibility` | `share_visibility` | Passed only when non-empty. |
| `ProjectID` | `project_id` | Associates the task with a project. |
| `HideInTaskList` | `hide_in_task_list` | Passed when the pointer is non-nil. |
| `InteractiveMode` | `interactive_mode` | Lets the agent ask follow-up questions when needed. |
| `StructuredOutputSchema` | `structured_output_schema` | Passed when the map is non-nil. |
| `Connectors` | `message.connectors` | Included only when the slice is non-empty. |
| `EnableSkills` | `message.enable_skills` | Included only when the slice is non-empty. |
| `ForceSkills` | `message.force_skills` | Included only when the slice is non-empty. |
| `Attachments` | additional `message.content` items | Each value must be a `map[string]interface{}`. |

`EnableAskUser` remains as a compatibility alias. If `InteractiveMode` is nil, the SDK uses `EnableAskUser`; if both are supplied, `InteractiveMode` takes precedence. [1] [2]

### Agent profiles

The SDK currently exposes three recommended v2 profiles. `AgentProfileSpeed` and `AgentProfileQuality` are retained for source compatibility but are marked deprecated and are not accepted as v2 API profile values. Use the profile helpers when you need to inspect the values known to the installed SDK. [3]

| Constant | Value | Status |
| --- | --- | --- |
| `AgentProfileManus16` | `manus-1.6` | Current |
| `AgentProfileManus16Lite` | `manus-1.6-lite` | Current |
| `AgentProfileManus16Max` | `manus-1.6-max` | Current |
| `AgentProfileSpeed` | `speed` | Compatibility only; deprecated |
| `AgentProfileQuality` | `quality` | Compatibility only; deprecated |

```go
for _, profile := range manusai.RecommendedAgentProfiles() {
    fmt.Println(profile)
}

if manusai.IsDeprecatedAgentProfile(manusai.AgentProfileSpeed) {
    // Select one of the current profile constants instead.
}
```

## List and inspect tasks

`GetTasks(filters)` returns a `TaskListResponse` with task summaries in `Tasks`. It supports cursor pagination through `HasMore` and `NextCursor`; pass the next cursor back through `TaskFilters.Cursor` to retrieve the following page. [1] [2]

```go
filters := &manusai.TaskFilters{
    Limit:     20,
    Order:     "desc",
    ProjectID: "project_123",
}

for {
    page, err := client.GetTasks(filters)
    if err != nil {
        return err
    }

    for _, item := range page.Tasks {
        fmt.Printf("%s — %s\n", item.ID, item.AgentStatus)
    }

    if !page.HasMore || page.NextCursor == "" {
        break
    }
    filters.Cursor = page.NextCursor
}
```

| `TaskFilters` field | Query parameter |
| --- | --- |
| `Cursor` | `cursor` |
| `Limit` | `limit`, when greater than zero |
| `Order` | `order` |
| `Scope` | `scope` |
| `AgentID` | `agent_id` |
| `ProjectID` | `project_id` |
| `OAuthClientID` | `oauth_client_id` |
| `APIKeyID` | `api_key_id` |

Call `GetTask(taskID)` for a single `TaskDetail`. The response contains the identifier, title, agent status, sharing state, credit usage, URLs, and creation/update timestamps exposed by the SDK. [1] [2]

```go
detail, err := client.GetTask(task.TaskID)
if err != nil {
    return err
}
fmt.Println(detail.AgentStatus)
```

## Update and delete task metadata

`UpdateTask` requires a task ID and at least one supported field. It can change the title, share visibility, or whether the task appears in the task list. [1] [2]

```go
title := "Revised title"
visible := true

updated, err := client.UpdateTask(task.TaskID, &manusai.TaskUpdate{
    Title:                    &title,
    EnableVisibleInTaskList: &visible,
})
if err != nil {
    return err
}
fmt.Println(updated.Title)
```

`TaskUpdate.HideInTaskList` is a compatibility alias. If `EnableVisibleInTaskList` is nil, the SDK sends the inverse of `HideInTaskList` as `enable_visible_in_task_list`; the newer field wins when both are supplied. [1] [2]

Delete only after your application has preserved any data it must retain. The method returns `DeleteResponse`, which includes `Deleted` alongside the standard `OK` and `RequestID` fields. [1] [2]

```go
result, err := client.DeleteTask(task.TaskID)
if err != nil {
    return err
}
fmt.Println(result.Deleted)
```

## Read progress, continue a task, stop it, and confirm input

`ListMessages` retrieves a paginated task conversation. Its `limit`, `cursor`, and `order` arguments are omitted from the HTTP query when zero or empty; `verbose` is sent only when `true`. [1]

```go
messages, err := client.ListMessages(task.TaskID, 50, "", "desc", true)
if err != nil {
    return err
}
for _, message := range messages.Messages {
    fmt.Println(message.ID, message.Type, message.Timestamp)
}
```

`SendMessage` creates a new text item in the task conversation and optionally appends attachment maps. Use the helpers described in [Files and Attachments](Files-and-Attachments) rather than hand-building attachments. [1] [4]

```go
_, err = client.SendMessage(
    task.TaskID,
    "Please make the summary more concise.",
    nil,
)
if err != nil {
    return err
}
```

`StopTask` asks the remote service to stop a running task. When a task is waiting for a user action, use `ConfirmAction(taskID, eventID, input)`, supplying the event ID and the input shape required by the remote action. The SDK validates only that task and event IDs are non-empty; it forwards the `input` map unchanged. [1]

```go
_, err = client.StopTask(task.TaskID)
if err != nil {
    return err
}

_, err = client.ConfirmAction(task.TaskID, "event_123", map[string]interface{}{
    "confirmed": true,
})
if err != nil {
    return err
}
```

## References

[1]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/client.go "Task methods and request construction, v2.2.0"
[2]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/types.go "Task option and response types, v2.2.0"
[3]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/agent_profile.go "Agent profile constants and helpers, v2.2.0"
[4]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/attachment.go "Attachment helpers, v2.2.0"
