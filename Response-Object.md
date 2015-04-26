### Success Response
```
{
	"status": "ok",
	"payload": []
{
```

### Failed Response
The `error` key includes a string constant as defined below.<br>
The `code` key represents the HTTP-Statuscodes as defined in [RFC-2616]
(http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html). 
```
{
	"status": "error",
	"error": "ERROR_CONSTANT",
	"error_message": "Human readable message",
	"code": HTTP-Statuscode
{
```

#### Possible ERRORS
```
  NO_CONTENT: 204
  BAD_REQUEST: 400
  UNAUTHORIZED: 401
  INVALID_ACCESS_TOKEN: 401
  NO_AUTHENTICATION_PROVIDER: 401
  FORBIDDEN: 403
  NOT_FOUND: 404
  METHOD_NOT_ALLOWED: 405
  UNSUPPORTED_MEDIA_TYPE: 415
  INTERNAL_ERROR: 500
```