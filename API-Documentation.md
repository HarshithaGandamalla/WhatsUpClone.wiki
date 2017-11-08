**Status Codes used in the APIs**
* 200 - OK
* 400 - Bad Request
* 404 - Resource Not Found
* 412 - Precondition Failed.


Login API

> URL: /usernameCheck
> Description: To check if username is already taken or not.
> Method: POST
> URL Params: None
> Data Params: username 
> Sample request body: { "username" : "Dimpu" }
> Sample response body: {"error" : "true"}
