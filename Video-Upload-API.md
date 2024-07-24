## Endpoint: `/api/v0/upload-video-file`

This API endpoint is designed to handle video file uploads. It supports POST requests for uploading video files along with metadata.

### HTTP Method

- POST

### Authorization

This endpoint requires authorization. You must provide a valid authentication token or [an API key](https://github.com/AugmendTech/augmend-dev-docs/wiki/Manage-API-Keys). You must include an [`Authorization` header](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Authorization) in your request with the [`Bearer` authorization scheme](https://datatracker.ietf.org/doc/html/rfc6750#section-2.1).

To create an API Key, follow the instructions [here](https://github.com/AugmendTech/augmend-dev-docs/wiki/Manage-API-Keys), with the
perquisite of creating an Augmend account [here](https://augmend.com/signin). 

#### Example
```
Authorization: Bearer YWxhZGRpbjpvcGVuc2VzYW1l
```

### Request Body

The request body must be a JSON object containing the following fields:

- `name` (optional): The name of the video. If not provided, a unique ID will be generated and used as the name.
- `downloadUrl` (required): The URL from which the video can be downloaded, this must be publicly accessible.
- `callbackUrl` (required): A URL to which a callback will be sent after the video upload process is completed, this must be publicly accessible. Callback's requests POST body looks like [this](https://github.com/AugmendTech/augmend-dev-docs/wiki/Video-Upload-API#callback-request).

#### Example
```json
{
  "name": "My Video",
  "downloadUrl": "https://example.com/video.mp4",
  "callbackUrl": "https://yourdomain.com/callback"
}
```

### Initial Response type
```ts
type Response = {
    status: 'OK' | 'ERROR';
    error?: string;
    workspaceId?: string;
}
```

#### Success Response

- **Code**: 200 OK
- **Content**: A JSON object containing the status of the operation and workspaceId created from the video:
  ```json
  {
    "status": "OK",
    "workspaceId": "1234"
  }
  ```

#### Error Response
- **Code**: Non-200 HTTP status code
- **Content**: A JSON object containing the error details:
  ```json
  {
    "status": "ERROR",
    "error": "Failed to download video"
  }
  ```

### Callback Request
Once the video has finished processing and your recording is ready, the Augmend platform will `POST` a HTTP request to the provided callback. This will be in the body of the request.

```ts
type Chapter = {
  // Chapter title
  title: string,
  // POSIX timestamp of the chapter start time.
  start: string,
  // POSIX timestamp of the chapter's end time.
  end: string,
};

type CallbackBody = {
  // Unique identifier of the recording (workspace).
  wid: string,
  // Title of recording.
  title: string,
  // The video is segmented into chapters, like a book.
  chapters: Chapter[]
  // Markdown document, a guided instruction rendition of the video content.
  steps: string,
  // Markdown document, a progress report rendition of the video's content.
  status_update: string,
  // A summary of the video's content.
  synopsis: string,
};
```

### Example Request
```sh
curl -X POST https://augumend.com/api/v0/upload-video-file \
     -H "Authorization: Bearer YOUR_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"name": "My Video", "downloadUrl": "https://example.com/video.mp4", "callbackUrl": "https://yourdomain.com/callback"}'
```