`NewClient` constructs the SDK client. With no options, it targets `https://api.manus.ai` and uses an `http.Client` whose overall request timeout is 30 seconds. The constructor validates the base URL, rejects a nil HTTP client, and requires exactly one authentication mode: an API key or a bearer token. [1]

## API-key authentication

Pass an API key as the first argument. The SDK sends it in `x-manus-api-key` and sets `Accept: application/json` and `Content-Type: application/json` for API requests. [1]

```go
client, err := manusai.NewClient(os.Getenv("MANUS_AI_API_KEY"))
if err != nil {
    return err
}
```

Use this mode for the normal API-key workflow. The client trims surrounding whitespace only when checking whether an API key is empty; applications should still store the exact secret value supplied by Manus. [1]

## OAuth bearer-token authentication

For an OAuth Open App, pass an empty API-key argument and select `WithBearerToken`. When this option is non-empty, the SDK sends `Authorization: Bearer <token>` instead of `x-manus-api-key`. Supplying both an API key and bearer token is a local validation error. [1]

```go
client, err := manusai.NewClient(
    "",
    manusai.WithBearerToken(accessToken),
)
if err != nil {
    return err
}
```

## Configuration options

Client options are applied in the order provided to `NewClient`. `WithTimeout` changes the timeout field on the SDK client, whereas `WithHTTPClient` replaces that client entirely. Therefore, place `WithTimeout` after `WithHTTPClient` if you expect the supplied duration to modify the custom client. This ordering follows directly from option application and the implementation of the two options. [1]

| Option | Purpose | Important behaviour |
| --- | --- | --- |
| `WithBaseURL(baseURL)` | Override the API origin, usually for a test server. | Trailing `/` characters are trimmed. The resulting URL must be absolute and use `http` or `https`. |
| `WithHTTPClient(httpClient)` | Use a client with a custom transport, proxy, retry layer, or tracing. | Passing `nil` causes `NewClient` to return a validation error. The client is also used for upload PUT requests. |
| `WithTimeout(timeout)` | Set the overall timeout. | It updates the SDK's current HTTP client. Use it after `WithHTTPClient` when both are supplied. |
| `WithBearerToken(token)` | Use OAuth bearer authentication. | It is mutually exclusive with a non-empty API key. |

## Custom timeout

A custom timeout is appropriate when task-management calls need a deadline different from the default. This timeout covers the entire HTTP operation, not merely TCP connection establishment. [1]

```go
client, err := manusai.NewClient(
    os.Getenv("MANUS_AI_API_KEY"),
    manusai.WithTimeout(45*time.Second),
)
if err != nil {
    return err
}
```

## Custom HTTP client

Use a custom client when your application requires a transport-level configuration. Do not pass a client with a zero timeout accidentally unless the behaviour is intentional; the SDK does not add the default timeout after a custom client replaces its internal one. [1]

```go
httpClient := &http.Client{
    Timeout: 45 * time.Second,
    Transport: &http.Transport{
        MaxIdleConns: 20,
    },
}

client, err := manusai.NewClient(
    os.Getenv("MANUS_AI_API_KEY"),
    manusai.WithHTTPClient(httpClient),
)
if err != nil {
    return err
}
```

## Test-server base URL

`WithBaseURL` is intended for controlled testing and can point at a local HTTP server. Production clients should use the default Manus API origin unless Manus documents another origin for the integration. [1] [2]

```go
client, err := manusai.NewClient(
    "test-key",
    manusai.WithBaseURL(testServer.URL),
    manusai.WithTimeout(2*time.Second),
)
if err != nil {
    return err
}
```

## References

[1]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/client.go "Client configuration implementation, v2.2.0"
[2]: https://open.manus.im/docs/v2/introduction "Manus API v2 documentation"
