This guide installs `manus-ai-go`, initializes a client, and creates a task. The module declares Go **1.21** as its minimum language version and is imported at the versioned path `github.com/tigusigalpa/manus-ai-go/v2`. [1]

## Install the module

Add the dependency from the directory containing your Go module:

```bash
go get github.com/tigusigalpa/manus-ai-go/v2
```

The major-version suffix is part of the import path. Omitting `/v2` selects a different module path and will not import this release line. [1]

## Provide credentials safely

Create an API key through the Manus product and place it in a secret manager or environment variable rather than a source file. For local development, the following shell command is a convenient option:

```bash
export MANUS_AI_API_KEY="your-api-key"
```

The SDK's default authentication mode sends the configured key in the `x-manus-api-key` request header. An OAuth access token is supported as an alternative and is covered in [Client Configuration](Client-Configuration). [2]

> **Security note.** Do not commit API keys, bearer tokens, upload URLs, or webhook secrets. A repository can be public long after a leaked credential is rotated, and examples should always use environment variables or redacted placeholders.

## Create the first task

The following complete program reads the API key from the environment, creates a default client, then creates a task with a profile and title. `NewClient` returns an error if no usable authentication value is provided, and `CreateTask` rejects blank prompts before making a network request. [2]

```go
package main

import (
    "fmt"
    "log"
    "os"

    manusai "github.com/tigusigalpa/manus-ai-go/v2"
)

func main() {
    client, err := manusai.NewClient(os.Getenv("MANUS_AI_API_KEY"))
    if err != nil {
        log.Fatal(err)
    }

    task, err := client.CreateTask(
        "Write a short release note for my Go project.",
        &manusai.TaskOptions{
            AgentProfile: manusai.AgentProfileManus16,
            Title:        "Release note",
        },
    )
    if err != nil {
        log.Fatal(err)
    }

    fmt.Printf("Created task %s: %s\n", task.TaskID, task.TaskURL)
}
```

A successful `CreateTask` call returns `TaskResponse`. Its principal fields are `TaskID`, `TaskTitle`, `TaskURL`, and, where applicable, `ShareURL` and `ShareVisibility`. The `OK` and `RequestID` fields are also retained from the API response for observability. [3]

| Need | Recommended next step |
| --- | --- |
| Configure a custom timeout or OAuth token | [Client Configuration](Client-Configuration) |
| Add project, skills, connectors, structured output, or attachments to task creation | [Tasks](Tasks) |
| Wait for progress, send a follow-up, or fetch messages | [Tasks](Tasks) |
| Handle returned errors systematically | [Errors and Troubleshooting](Errors-and-Troubleshooting) |

## Verify the setup

Run the program with `go run .`. If initialization fails with an authentication error, verify that the environment variable is present in the same shell and that exactly one authentication mode is configured. If task creation produces an HTTP error, retain the SDK error's status code and request ID where available before consulting the upstream API documentation. [2] [4]

## References

[1]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/go.mod "Module declaration, v2.2.0"
[2]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/client.go "Client initialization and authentication, v2.2.0"
[3]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/types.go "TaskResponse definition, v2.2.0"
[4]: https://open.manus.im/docs/v2/introduction "Manus API v2 documentation"
