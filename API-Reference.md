This page is a compact index of the public SDK surface in **v2.2.0**. It is designed for navigation; use the workflow pages for context and the linked package documentation for declaration comments. Method parameters and return types below match the exported Go API. [1] [2]

## Create and configure a client

| Symbol | Signature | Description |
| --- | --- | --- |
| `NewClient` | `NewClient(apiKey string, opts ...ClientOption) (*Client, error)` | Creates a v2 client using an API key or bearer-token option. |
| `WithBaseURL` | `WithBaseURL(baseURL string) ClientOption` | Overrides the API base URL. |
| `WithHTTPClient` | `WithHTTPClient(httpClient *http.Client) ClientOption` | Uses a custom client for API and upload calls. |
| `WithTimeout` | `WithTimeout(timeout time.Duration) ClientOption` | Changes the current client's overall timeout. |
| `WithBearerToken` | `WithBearerToken(token string) ClientOption` | Uses OAuth bearer authentication instead of an API key. |

The exported defaults are `DefaultBaseURL`, `DefaultTimeout`, and `DefaultConnectTimeout`. The current request implementation uses `DefaultBaseURL` and `DefaultTimeout` when no options are provided. [1]

## Tasks

| Method | Signature | Main response |
| --- | --- | --- |
| `CreateTask` | `CreateTask(prompt string, options *TaskOptions) (*TaskResponse, error)` | `TaskResponse` |
| `GetTasks` | `GetTasks(filters *TaskFilters) (*TaskListResponse, error)` | Paginated `TaskListResponse` |
| `GetTask` | `GetTask(taskID string) (*TaskDetail, error)` | `TaskDetail` |
| `UpdateTask` | `UpdateTask(taskID string, updates *TaskUpdate) (*TaskDetail, error)` | `TaskDetail` |
| `DeleteTask` | `DeleteTask(taskID string) (*DeleteResponse, error)` | `DeleteResponse` |
| `ListMessages` | `ListMessages(taskID string, limit int, cursor string, order string, verbose bool) (*TaskMessagesResponse, error)` | Paginated `TaskMessagesResponse` |
| `SendMessage` | `SendMessage(taskID string, message string, attachments []interface{}) (*SendMessageResponse, error)` | `SendMessageResponse` |
| `StopTask` | `StopTask(taskID string) (*StopTaskResponse, error)` | `StopTaskResponse` |
| `ConfirmAction` | `ConfirmAction(taskID string, eventID string, input map[string]interface{}) (*ConfirmActionResponse, error)` | `ConfirmActionResponse` |

Task options and list filters are documented in [Tasks](Tasks). [1] [3]

## Files and attachments

| Method or helper | Signature | Purpose |
| --- | --- | --- |
| `CreateFile` | `CreateFile(filename string) (*FileResponse, error)` | Creates a file record and returns an upload URL. |
| `UploadFileContent` | `UploadFileContent(uploadURL string, fileContent []byte, contentType string) error` | PUTs bytes to the returned URL. |
| `GetFile` | `GetFile(fileID string) (*FileDetail, error)` | Retrieves file metadata. |
| `DeleteFile` | `DeleteFile(fileID string) (*DeleteResponse, error)` | Deletes a file. |
| `ListFiles` | `ListFiles(limit int, cursor string) (*FileListResponse, error)` | Deprecated; returns a validation error in v2. |
| `NewAttachmentFromFileID` | `NewAttachmentFromFileID(fileID string) map[string]interface{}` | Makes a file-ID attachment. |
| `NewAttachmentFromURL` | `NewAttachmentFromURL(url string) map[string]interface{}` | Makes a public-URL attachment. |
| `NewAttachmentFromBase64` | `NewAttachmentFromBase64(base64Data, mimeType string) map[string]interface{}` | Makes a base64 attachment. |
| `NewAttachmentFromFilePath` | `NewAttachmentFromFilePath(filePath string) (map[string]interface{}, error)` | Reads and encodes a local file. |

See [Files and Attachments](Files-and-Attachments) for the upload sequence and attachment semantics. [1] [4]

## Projects, skills, agents, browser clients, and connectors

| Method | Signature | Main response |
| --- | --- | --- |
| `CreateProject` | `CreateProject(name, instruction string) (*ProjectResponse, error)` | `ProjectResponse` |
| `ListProjects` | `ListProjects() (*ProjectListResponse, error)` | `ProjectListResponse` |
| `ListSkills` | `ListSkills(projectID string) (*SkillListResponse, error)` | `SkillListResponse` |
| `ListAgents` | `ListAgents() (*AgentListResponse, error)` | `AgentListResponse` |
| `GetAgent` | `GetAgent(agentID string) (*AgentResponse, error)` | `AgentResponse` |
| `UpdateAgent` | `UpdateAgent(agentID, nickname, about string) (*AgentResponse, error)` | `AgentResponse` |
| `ListOnlineBrowserClients` | `ListOnlineBrowserClients() (*BrowserClientListResponse, error)` | `BrowserClientListResponse` |
| `ListConnectors` | `ListConnectors() (*ConnectorListResponse, error)` | `ConnectorListResponse` |

See [Resources](Resources) for usage examples and response fields. [2] [3]

## Webhooks

| Method or helper | Signature | Purpose |
| --- | --- | --- |
| `CreateWebhook` | `CreateWebhook(webhook *WebhookConfig) (*WebhookResponse, error)` | Registers a webhook URL. |
| `ListWebhooks` | `ListWebhooks() (*WebhookListResponse, error)` | Lists current webhook registrations. |
| `DeleteWebhook` | `DeleteWebhook(webhookID string) error` | Deletes a webhook registration. |
| `GetWebhookPublicKey` | `GetWebhookPublicKey() (*WebhookPublicKeyResponse, error)` | Retrieves public-key information from the API. |
| `ParseWebhookPayload` | `ParseWebhookPayload(jsonPayload []byte) (*WebhookPayload, error)` | Parses JSON and requires `event_type`. |
| `IsTaskCreated` | `IsTaskCreated(payload *WebhookPayload) bool` | Matches `task_created`. |
| `IsTaskStopped` | `IsTaskStopped(payload *WebhookPayload) bool` | Matches `task_stopped`. |
| `IsTaskCompleted` | `IsTaskCompleted(payload *WebhookPayload) bool` | Matches a stopped event with `stop_reason: finish`. |
| `IsTaskAskingForInput` | `IsTaskAskingForInput(payload *WebhookPayload) bool` | Matches a stopped event with `stop_reason: ask`. |
| `GetTaskDetail` | `GetTaskDetail(payload *WebhookPayload) map[string]interface{}` | Returns the task detail map or nil. |
| `GetAttachments` | `GetAttachments(payload *WebhookPayload) []interface{}` | Returns webhook attachments when present in the expected shape. |

See [Webhooks](Webhooks) for the security boundary and a handler template. [1] [5]

## Usage and websites

| Method | Signature | Main response |
| --- | --- | --- |
| `ListUsage` | `ListUsage(limit int, cursor string) (*UsageListResponse, error)` | Paginated `UsageListResponse` |
| `GetTeamUsageStatistic` | `GetTeamUsageStatistic(startDate, endDate string) (*TeamUsageStatisticResponse, error)` | `TeamUsageStatisticResponse` |
| `ListTeamUsageLog` | `ListTeamUsageLog(limit int, cursor, startDate, endDate, sortBy string, isAscending *bool) (*TeamUsageLogResponse, error)` | Paginated `TeamUsageLogResponse` |
| `GetAvailableCredits` | `GetAvailableCredits() (*AvailableCreditsResponse, error)` | `AvailableCreditsResponse` |
| `GetWebsiteStatus` | `GetWebsiteStatus(taskID, websiteID string) (*WebsiteStatusResponse, error)` | `WebsiteStatusResponse` |
| `ListWebsiteCheckpoints` | `ListWebsiteCheckpoints(taskID, websiteID string) (*WebsiteCheckpointListResponse, error)` | `WebsiteCheckpointListResponse` |
| `PublishWebsite` | `PublishWebsite(taskID, websiteID, visibility string) (*WebsitePublishResponse, error)` | `WebsitePublishResponse` |
| `UpdateWebsite` | `UpdateWebsite(taskID, websiteID, title, visibility string) error` | No response body is exposed. |

See [Usage and Websites](Usage-and-Websites) for parameter behaviour and examples. [2] [3]

## Agent-profile helpers

| Symbol | Signature or value | Purpose |
| --- | --- | --- |
| `AgentProfileManus16` | `"manus-1.6"` | Current profile constant. |
| `AgentProfileManus16Lite` | `"manus-1.6-lite"` | Current profile constant. |
| `AgentProfileManus16Max` | `"manus-1.6-max"` | Current profile constant. |
| `AllAgentProfiles` | `AllAgentProfiles() []string` | Returns a copy of current known profile IDs. |
| `RecommendedAgentProfiles` | `RecommendedAgentProfiles() []string` | Returns a copy of recommended profile IDs. |
| `IsValidAgentProfile` | `IsValidAgentProfile(profile string) bool` | Tests the current-profile collection. |
| `IsDeprecatedAgentProfile` | `IsDeprecatedAgentProfile(profile string) bool` | Tests compatibility-only legacy profiles. |

The legacy `AgentProfileSpeed` and `AgentProfileQuality` constants remain available for source compatibility but are not valid API v2 profiles. [6]

## Errors

The package exposes `Error`, `AuthenticationError`, and `ValidationError`. Each has `Message`, `StatusCode`, and `Err` fields and implements `error`; use `errors.As` for classification. See [Errors and Troubleshooting](Errors-and-Troubleshooting). [7]

## References

[1]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/client.go "Client and core methods, v2.2.0"
[2]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/resources.go "Resource, usage, and website methods, v2.2.0"
[3]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/types.go "Public SDK types, v2.2.0"
[4]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/attachment.go "Attachment helpers, v2.2.0"
[5]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/webhook.go "Webhook helpers, v2.2.0"
[6]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/agent_profile.go "Agent profile helpers, v2.2.0"
[7]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/errors.go "SDK error types, v2.2.0"
