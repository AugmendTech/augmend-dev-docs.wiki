# Video Upload API Documentation

## Endpoint: `/api/v0/upload-video-file`

This API endpoint is designed to handle video file uploads. It supports POST requests for uploading video files along with metadata.

### HTTP Method

- POST

### Authorization

This endpoint requires authorization. You must provide a valid authentication token or an API key with the "video-upload" permission.

### Request Body

The request body must be a JSON object containing the following fields:

- `name` (optional): The name of the video. If not provided, a unique ID will be generated and used as the name.
- `downloadUrl` (required): The URL from which the video can be downloaded.
- `callbackUrl` (required): A URL to which a callback will be sent after the video upload process is completed.

### Query Parameters

- `source` (optional): The source of the upload. The value is capitalized and used in metrics recording. Defaults to "Api" if not provided.

### Success Response

- **Code**: 200 OK
- **Content**: A JSON object containing the status of the operation:
  ```json
  {
    "status": "SUCCESS"
  }