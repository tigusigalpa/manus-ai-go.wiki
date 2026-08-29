The SDK exposes read-only methods that return usage-related records supplied by the API, as well as methods for querying and managing a website associated with a task. This page documents the Go interfaces and returned fields; service eligibility, values, and operational semantics remain controlled by the Manus API. [1] [2]

## Usage methods

The client provides four usage-related calls. The list endpoints use cursor pagination, while date-range arguments are added only when they are non-empty strings. [1]

| Method | Parameters | Return type | SDK behaviour |
| --- | --- | --- | --- |
| `ListUsage(limit, cursor)` | Positive limit and optional cursor. | `*UsageListResponse` | Sends `limit` only when greater than zero and `cursor` only when non-empty. |
| `GetTeamUsageStatistic(startDate, endDate)` | Optional start and end date strings. | `*TeamUsageStatisticResponse` | Sends non-empty values as `start_date` and `end_date`. |
| `ListTeamUsageLog(limit, cursor, startDate, endDate, sortBy, isAscending)` | Optional pagination, date, sort, and direction inputs. | `*TeamUsageLogResponse` | Sends `is_asc` only when the boolean pointer is non-nil. |
| `GetAvailableCredits()` | None. | `*AvailableCreditsResponse` | Makes an unparameterized request. |

```go
usage, err := client.ListUsage(50, "")
if err != nil {
    return err
}
for _, record := range usage.Records {
    fmt.Println(record.TaskID, record.Credits)
}

available, err := client.GetAvailableCredits()
if err != nil {
    return err
}
fmt.Println(available.Credits.TotalCredits)
```

`UsageListResponse` has `Records`, `HasMore`, and `NextCursor`. Reuse `NextCursor` as the next `cursor` argument only while `HasMore` is true. Its `UsageRecord` values expose task ID, optional title, credits, creation timestamp, optional type, and collaborator information. [3]

```go
cursor := ""
for {
    page, err := client.ListUsage(100, cursor)
    if err != nil {
        return err
    }

    // Process page.Records here.

    if !page.HasMore || page.NextCursor == "" {
        break
    }
    cursor = page.NextCursor
}
```

`TeamUsageStatisticResponse.Records` holds daily `Date` and `Credits` values. `TeamUsageLogResponse.Records` contains `UserID`, optional user name and email, task count, and credits. `AvailableCreditsResponse.Credits` has the numeric and timing fields returned by the API, including totals, component values, and refresh-related timestamps. [3]

```go
ascending := false
teamLog, err := client.ListTeamUsageLog(
    50,
    "",
    "2026-01-01",
    "2026-01-31",
    "credits",
    &ascending,
)
if err != nil {
    return err
}
for _, record := range teamLog.Records {
    fmt.Println(record.UserID, record.TaskCount, record.Credits)
}
```

## Task websites

The website methods require both a non-empty task ID and a non-empty website ID. The SDK validates these identifiers before building a request. [1]

| Method | Purpose | Return |
| --- | --- | --- |
| `GetWebsiteStatus(taskID, websiteID)` | Retrieve publication status and site URLs. | `*WebsiteStatusResponse` |
| `ListWebsiteCheckpoints(taskID, websiteID)` | Retrieve the website's version history. | `*WebsiteCheckpointListResponse` |
| `PublishWebsite(taskID, websiteID, visibility)` | Request publication with an optional visibility string. | `*WebsitePublishResponse` |
| `UpdateWebsite(taskID, websiteID, title, visibility)` | Change the title and/or visibility. | `error` |

```go
status, err := client.GetWebsiteStatus("task_123", "website_123")
if err != nil {
    return err
}
fmt.Println(status.PublishStatus, status.SiteURLs)

published, err := client.PublishWebsite(
    "task_123",
    "website_123",
    "private",
)
if err != nil {
    return err
}
fmt.Println(published.WebsiteID, published.VersionID)
```

`WebsiteStatusResponse` includes the website ID, publish status, site URLs, optional version ID, status-update timestamp, and optional visibility. `WebsiteCheckpointListResponse` contains a collection of checkpoints and an optional published version ID; each checkpoint offers a version ID, optional message and status, and a creation timestamp. [3]

`PublishWebsite` accepts an empty `visibility`, in which case the SDK omits the field. `UpdateWebsite` instead requires at least one non-empty title or visibility argument and returns a `ValidationError` otherwise. [1]

```go
if err := client.UpdateWebsite(
    "task_123",
    "website_123",
    "SDK documentation demo",
    "private",
); err != nil {
    return err
}

history, err := client.ListWebsiteCheckpoints("task_123", "website_123")
if err != nil {
    return err
}
for _, checkpoint := range history.Checkpoints {
    fmt.Println(checkpoint.VersionID, checkpoint.CreatedAt)
}
```

## References

[1]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/resources.go "Usage and website methods, v2.2.0"
[2]: https://open.manus.im/docs/v2/introduction "Manus API v2 documentation"
[3]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/types.go "Usage and website response types, v2.2.0"
