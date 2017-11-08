**Status Codes used in the APIs**
* 200 - OK
* 400 - Bad Request
* 404 - Resource Not Found
* 412 - Precondition Failed.


# Login API

## **URL: /usernameCheck**
* **Description**: _To check if username is already taken or not._
* **Method**: _POST_
* **URL Params**: _None_
* **Data Params**: _username_
* **Sample request body**: _{ "username" : "Dimpu" }_
* **Sample response body**: _{"error" : "true"}_


## **URL: /login**
* **Description**: _To check if username is already taken or not._
* **Method**: _POST_
* **URL Params**: _None_
* **Data Params**: _username_ , _password_
* **Sample request body**: _{ "username" : "Dimpu", "password" : "dimpu"}_
* **Sample response body**: 
_{ 
"error" : "false",
"userId" : "59fbd21d034f29380cf0024a",
"message" : "User logged in" 
}_

