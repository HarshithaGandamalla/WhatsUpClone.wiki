**Status Codes used in the APIs**
* 200 - OK
* 400 - Bad Request
* 404 - Resource Not Found
* 412 - Precondition Failed.


# Home API

## **URL: /userSessionCheck**
* **Description**: _To check if username is online or offline._
* **Method**: _POST_
* **URL Params**: _None_
* **Sample request body**: _{ "userId" : "59fbd21d034f29380cf0024a" }_
* **Sample response body**: _{"error" : "false" "username" : "Dimpu", "message" : "User logged in"}_

## **URL: /getMessages**
* **Description**: _To get messages from userId to toUserId_
* **Method**: _POST_
* **URL Params**: _None_
* **Sample request body**: _{ "userId" : "59fbd21d034f29380cf0024a", "toUserId" : "59fbd21d034f29380cf0024a"}_
* **Sample response body**: 
_{ 
"error" : "false",
"message": {}
}_


