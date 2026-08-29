# manus-ai-go Wiki

`manus-ai-go` is an independent, idiomatic Go client for **Manus API v2**. It provides typed entry points for creating and administering tasks, continuing task conversations, managing files and attachments, registering webhooks, discovering account resources, reviewing usage, and managing task websites. This Wiki documents the public API available in release **v2.2.0**. [1] [2]

> **Scope.** This SDK is a community-maintained client. The remote API controls accepted values, account permissions, available resources, and service behaviour. Consult the official Manus API documentation whenever you upgrade an integration or need service-level semantics. [3]

## Start here

Begin with [Getting Started](Getting-Started), then use the workflow pages below. The examples assume the module import path `github.com/tigusigalpa/manus-ai-go/v2`; the `/v2` suffix is required for the v2 module. [1]

| If you want to… | Read |
| --- | --- |
| Install the module, set an API key, and create the first task | [Getting Started](Getting-Started) |
| Use an API key or OAuth bearer token; set timeouts or a custom transport | [Client Configuration](Client-Configuration) |
| Create, inspect, list, update, stop, delete, or continue tasks | [Tasks](Tasks) |
| Upload a local file or add a file, URL, or base64 attachment | [Files and Attachments](Files-and-Attachments) |
| Receive task events through an HTTP endpoint | [Webhooks](Webhooks) |
| Work with projects, skills, agents, browser clients, and connectors | [Resources](Resources) |
| Inspect credits or publish a task website | [Usage and Websites](Usage-and-Websites) |
| Classify errors and diagnose common integration problems | [Errors and Troubleshooting](Errors-and-Troubleshooting) |
| Move an older SDK integration to API v2 | [Migration from v1](Migration-from-v1) |
| Find every exported client method in one place | [API Reference](API-Reference) |

## SDK capabilities

The library deliberately keeps the HTTP details behind a small `Client` type while returning Go structs for the common API responses. Empty required identifiers and malformed client configuration are rejected locally before a request is sent; API, transport, and decoding failures are returned as ordinary Go errors. [2] [4]

| Area | Main SDK entry points |
| --- | --- |
| Tasks | `CreateTask`, `GetTasks`, `GetTask`, `UpdateTask`, `DeleteTask`, `ListMessages`, `SendMessage`, `StopTask`, `ConfirmAction` |
| Files | `CreateFile`, `UploadFileContent`, `GetFile`, `DeleteFile`, and attachment helpers |
| Webhooks | `CreateWebhook`, `ListWebhooks`, `DeleteWebhook`, `GetWebhookPublicKey`, plus payload parsing helpers |
| Account resources | `CreateProject`, `ListProjects`, `ListSkills`, `ListAgents`, `GetAgent`, `UpdateAgent`, `ListConnectors`, `ListOnlineBrowserClients` |
| Usage and websites | `ListUsage`, team usage methods, `GetAvailableCredits`, and website status/publication methods |

## Conventions used in this Wiki

Code samples use `manusai` as the package alias and expect errors to be handled immediately. IDs such as `task_123`, `file_123`, and `project_123` are illustrative placeholders, not valid credentials or fixed formats. Unix timestamps returned by response structs are represented as `int64`; applications may convert them with `time.Unix` when a `time.Time` value is needed. [4]

Each page links directly to the relevant source files for traceability. The [API Reference](API-Reference) is an index rather than a substitute for GoDoc: use the package documentation for declaration-level comments and the official API documentation for server-side requirements. [3] [5]

## References

[1]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/README.md "manus-ai-go README, v2.2.0"
[2]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/client.go "Client implementation, v2.2.0"
[3]: https://open.manus.im/docs/v2/introduction "Manus API v2 documentation"
[4]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/types.go "Public response and option types, v2.2.0"
[5]: https://pkg.go.dev/github.com/tigusigalpa/manus-ai-go/v2 "Package documentation on pkg.go.dev"
