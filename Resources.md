This page covers account-level resources exposed by the SDK: projects, skills, custom agents, online browser clients, and installed connectors. These methods return the server-provided resources visible to the current authentication context; availability depends on the account and remote API permissions. [1] [2]

## Projects

A project has an ID, name, optional instruction, and creation timestamp. `CreateProject(name, instruction)` requires a non-empty name. The instruction is omitted from the request when it is an empty string. Use `ListProjects()` to retrieve the projects available to the authenticated caller. [1] [3]

```go
project, err := client.CreateProject(
    "Developer Relations",
    "Use a concise, technical writing style.",
)
if err != nil {
    return err
}

fmt.Println(project.Project.ID, project.Project.Name)

projects, err := client.ListProjects()
if err != nil {
    return err
}
for _, item := range projects.Projects {
    fmt.Println(item.ID, item.Name)
}
```

To create a task in a project, pass the returned project ID as `TaskOptions.ProjectID`. The task-creation request includes that value only when it is non-empty. [1] [4]

```go
_, err = client.CreateTask("Draft an API changelog.", &manusai.TaskOptions{
    ProjectID: project.Project.ID,
})
```

## Skills

`ListSkills(projectID)` returns a `SkillListResponse`. With an empty argument it makes an unfiltered request; with a project ID it adds `project_id` to the request query. A `Skill` exposes ID, name, optional description, ownership and creator metadata, and timestamps. [1] [3]

```go
skills, err := client.ListSkills(project.Project.ID)
if err != nil {
    return err
}
for _, skill := range skills.Skills {
    fmt.Println(skill.ID, skill.Name)
}
```

Pass selected skill IDs as `TaskOptions.EnableSkills` to make them available to the task, or as `TaskOptions.ForceSkills` when the API workflow requires forcing them. The SDK adds either slice to the task's `message` object only when it has at least one element. [4]

## Custom agents

The SDK provides list, detail, and update operations for custom agents. `UpdateAgent` requires a non-empty agent ID and at least one non-empty `nickname` or `about` argument. [1]

```go
agents, err := client.ListAgents()
if err != nil {
    return err
}
for _, agent := range agents.Agents {
    fmt.Println(agent.ID, agent.Nickname)
}

agent, err := client.UpdateAgent(
    "agent_123",
    "Documentation assistant",
    "Creates clear developer-facing documentation.",
)
if err != nil {
    return err
}
fmt.Println(agent.Agent.Nickname)
```

| Method | Purpose | Return type |
| --- | --- | --- |
| `ListAgents()` | Retrieve custom agents in the current account. | `*AgentListResponse` |
| `GetAgent(agentID)` | Retrieve one agent by ID. | `*AgentResponse` |
| `UpdateAgent(agentID, nickname, about)` | Change a nickname and/or description. | `*AgentResponse` |

An `Agent` contains `ID`, `TaskID`, optional `Nickname`, and optional `About`. The SDK does not create or delete agents directly. [3]

## Browser clients and connectors

`ListOnlineBrowserClients()` retrieves browser clients currently connected to Manus. A `BrowserClient` has a client ID plus optional name and user-agent fields. `ListConnectors()` retrieves installed connectors; a `Connector` exposes ID, name, and optional type, description, and category. [1] [3]

```go
browsers, err := client.ListOnlineBrowserClients()
if err != nil {
    return err
}
for _, browser := range browsers.Clients {
    fmt.Println(browser.ClientID, browser.ClientName)
}

connectors, err := client.ListConnectors()
if err != nil {
    return err
}
for _, connector := range connectors.Connectors {
    fmt.Println(connector.ID, connector.Name, connector.Category)
}
```

To pass connector IDs into a new task, set `TaskOptions.Connectors`. The SDK serializes this non-empty slice as `message.connectors`, not as a top-level task field. [4]

## Reference table

| Resource | Client method | Response collection field |
| --- | --- | --- |
| Projects | `ListProjects()` | `ProjectListResponse.Projects` |
| Skills | `ListSkills(projectID)` | `SkillListResponse.Skills` |
| Agents | `ListAgents()` | `AgentListResponse.Agents` |
| Browser clients | `ListOnlineBrowserClients()` | `BrowserClientListResponse.Clients` |
| Connectors | `ListConnectors()` | `ConnectorListResponse.Connectors` |

The server response also includes `OK` and `RequestID` on every response wrapper above. Preserve a request ID in logs when escalating an API issue, but do not use it as a resource identifier. [3]

## References

[1]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/resources.go "Account resource methods, v2.2.0"
[2]: https://open.manus.im/docs/v2/introduction "Manus API v2 documentation"
[3]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/types.go "Resource data types, v2.2.0"
[4]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/client.go "Task option serialization, v2.2.0"
