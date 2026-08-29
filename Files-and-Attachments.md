The SDK supports two related workflows. Use **file management** to create an upload slot, upload bytes, and retain the returned file ID. Use an **attachment helper** to place a file reference, public URL, or base64-encoded content in `CreateTask` or `SendMessage`. [1] [2]

## Upload a file and attach it to a task

The normal upload path is a three-step process. First, call `CreateFile(filename)` to obtain `FileResponse`, including `FileID` and a pre-authorized `UploadURL`. Next, PUT the content to that URL with `UploadFileContent`. Finally, refer to the file ID through `NewAttachmentFromFileID` in the task or message. [1] [3]

```go
contents, err := os.ReadFile("report.pdf")
if err != nil {
    return err
}

file, err := client.CreateFile("report.pdf")
if err != nil {
    return err
}

if err := client.UploadFileContent(
    file.UploadURL,
    contents,
    "application/pdf",
); err != nil {
    return err
}

task, err := client.CreateTask("Review the attached report.", &manusai.TaskOptions{
    Attachments: []interface{}{
        manusai.NewAttachmentFromFileID(file.FileID),
    },
})
if err != nil {
    return err
}

fmt.Println(task.TaskID)
```

`CreateFile` rejects an empty filename. `UploadFileContent` rejects a blank URL, uses `application/octet-stream` when `contentType` is empty, sends a PUT request, and treats only 2xx responses as successful. It uses the same configured HTTP client as API calls. [1]

| `FileResponse` field | Meaning |
| --- | --- |
| `FileID` | Identifier to retain for later attachment, metadata lookup, or deletion. |
| `Filename` | Name returned for the created file record. |
| `UploadURL` | Destination URL for the bytes in the upload step. |
| `ExpiresAt` | Expiration timestamp returned for the upload URL. |
| `OK`, `RequestID` | Standard API response metadata. |

> **Important.** Treat `UploadURL` as a secret, short-lived capability URL. Do not log it verbatim or expose it in browser-visible output.

## Choose an attachment helper

Attachment helpers return `map[string]interface{}` because that is the exact value accepted by the `Attachments` arguments. They always emit `type: "file"` plus the relevant source fields. [2]

| Helper | Use case | Produced fields |
| --- | --- | --- |
| `NewAttachmentFromFileID(fileID)` | A file already uploaded to Manus. | `type`, `file_id` |
| `NewAttachmentFromURL(url)` | A publicly reachable file URL. | `type`, `file_url` |
| `NewAttachmentFromBase64(data, mimeType)` | Content already encoded as base64. | `type`, `file_data`, `mime_type` |
| `NewAttachmentFromFilePath(path)` | Small local file for which in-memory base64 encoding is acceptable. | `type`, `file_data`, `mime_type` |

```go
fromFileID := manusai.NewAttachmentFromFileID("file_123")
fromURL := manusai.NewAttachmentFromURL("https://example.com/report.pdf")
fromBase64 := manusai.NewAttachmentFromBase64(encoded, "application/pdf")
fromPath, err := manusai.NewAttachmentFromFilePath("report.pdf")
if err != nil {
    return err
}

_ = []interface{}{fromFileID, fromURL, fromBase64, fromPath}
```

The `CreateTask` and `SendMessage` methods accept attachment values only when each value has the dynamic type `map[string]interface{}`. Any other value produces a `ValidationError`; use the helpers to avoid malformed input. [1]

## Local-path attachments and memory use

`NewAttachmentFromFilePath` checks that the path exists, reads the **entire file** into memory, infers a MIME type from the extension, falls back to `application/octet-stream` if it cannot infer one, and base64-encodes the bytes. [2]

This is concise for small, controlled local files. For large files, prefer the upload flow: it lets your application choose how to read the source while the task receives only a file ID. The library's upload method itself accepts a `[]byte`, so callers that need streaming or very large-object handling should use a suitable storage/API workflow documented by Manus. [1] [3]

## Inspect and delete files

`GetFile(fileID)` returns `FileDetail`, including filename, status, byte size, creation time, and expiration time. `DeleteFile(fileID)` returns `DeleteResponse`. Both methods validate a blank file ID locally. [1] [4]

```go
detail, err := client.GetFile("file_123")
if err != nil {
    return err
}
fmt.Println(detail.Filename, detail.SizeBytes)

result, err := client.DeleteFile(detail.FileID)
if err != nil {
    return err
}
fmt.Println(result.Deleted)
```

`ListFiles` remains in the public client only for compatibility. In this release it always returns a validation error because Manus API v2 does not provide a file-list endpoint. Persist file IDs returned by `CreateFile` if the application must look up or delete files later. [1]

## References

[1]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/client.go "File and attachment request handling, v2.2.0"
[2]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/attachment.go "Attachment helper implementations, v2.2.0"
[3]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/README.md "README file-upload workflow, v2.2.0"
[4]: https://github.com/tigusigalpa/manus-ai-go/blob/v2.2.0/types.go "File response types, v2.2.0"
