## Endpoint: `/api/v0/upload-video-file`

This API endpoint is designed to handle video file uploads. It supports POST requests for uploading video files along with metadata.

### HTTP Method

- POST

### Authorization

This endpoint requires authorization. You must provide a valid authentication token or an API key with the "video-upload" permission.
You must include an [`Authorization` header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Authorization) in your request with the [`Bearer` authorization scheme](https://datatracker.ietf.org/doc/html/rfc6750#section-2.1).

#### Example
```
Authorization: Bearer YWxhZGRpbjpvcGVuc2VzYW1l
```

### Request Body

The request body must be a JSON object containing the following fields:

- `name` (optional): The name of the video. If not provided, a unique ID will be generated and used as the name.
- `downloadUrl` (required): The URL from which the video can be downloaded, this must be publicly accessible.
- `callbackUrl` (required): A URL to which a callback will be sent after the video upload process is completed, this must be publicly accessible.

#### Example
```json
{
  "name": "My Video",
  "downloadUrl": "https://example.com/video.mp4",
  "callbackUrl": "https://yourdomain.com/callback"
}
```

### Success Response

- **Code**: 200 OK
- **Content**: A JSON object containing the status of the operation and workspaceId created from the video:
  ```json
  {
    "status": "OK",
    "workspaceId": "1234"
  }
  ```

### Error Response
- **Code**: Non-200 HTTP status code
- **Content**: A JSON object containing the error details:
  ```json
  {
    "status": "ERROR",
    "error": "Failed to download video"
  }
  ```

### Example Request
```sh
curl -X POST https://augumend.com/api/v0/upload-video-file \
     -H "Authorization: Bearer YOUR_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"name": "My Video", "downloadUrl": "https://example.com/video.mp4", "callbackUrl": "https://yourdomain.com/callback"}'
```