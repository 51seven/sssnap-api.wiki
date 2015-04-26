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