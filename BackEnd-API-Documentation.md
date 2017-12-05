# Content
1. [Groups API](#groups-api)
2. [User API](#user-api)

# Groups API
## register group 
### Description
To register new group into the database.
### Endpoint
<pre>
/registerGroup
</pre>
### Method
<pre>
POST
</pre>
#### Fields

<table>
<thead>
<tr>
<td> Key </td>
<td> Description </td>
<td> Required </td>
</tr>
</thead>
<tbody>
<tr>
<td> username </td>
<td> User name of group creator </td>
<td> Yes </td>
</tr>
<tr>
<td> userId </td>
<td> Unique Id of user </td>
<td> Yes </td>
</tr>
<tr>
<td> groupName </td>
<td> The name of the group being created </td>
<td> Yes </td>
</tr>
</tbody>
</table>

### Request
Example:
<pre>
{"username":"manisha","userId":"5a04b06997749137b491e194","groupName":"TeamWork!"}
</pre>
### Response
Description: Adds the group name into the groups array of the user creating the group and returns the result.
Example:
<pre>
{"error":false,"message":{"_id":"5a04b09c97749137b491e196","username":"manisha","userId":"5a04b06997749137b491e194","groupsArray":["Software Engineering","Holiday Plans!","TeamWork!"]}}
</pre>

## get group messages

### Description
Fetches messages of group selected.
### Endpoint
<pre>
/getGroupMessages
</pre>
### Method
<pre>
POST
</pre>

#### Fields
<table>
<thead>
<tr>
<td> Key </td>
<td> Description </td>
<td> Required </td>
</tr>
</thead>
<tbody>
<tr>
<td> groupName </td>
<td> The name of the group selected by user </td>
<td> Yes </td>
</tr>
</tbody>
</table>

### Request
Example:
<pre>
{"groupName":"TeamWork!"}
</pre>
### Response
Description: Fetches the messages of given group from database.
Example:
<pre>
{"error":false,"message":[{"_id":"5a08ceb6f9f91422b854b0cf","groupName":"TeamWork!","message":"hi","fromUserId":"5a04b06997749137b491e194","fromUser":"manisha","timestamp":1510526646}]}
</pre>


## remove group from user group array in database.

### Description
Unregisters user from group.
### Endpoint
<pre>
/deregisterGroup
</pre>
### Method
<pre>
POST
</pre>

#### Fields
<table>
<thead>
<tr>
<td> Key </td>
<td> Description </td>
<td> Required </td>
</tr>
</thead>
<tbody>
<tr>
<td> groupName </td>
<td> The name of the group user is being removed from. </td>
<td> Yes </td>
</tr>
<tr>
<td> username </td>
<td> The name of the user. </td>
<td> Yes </td>
</tr>
<tr>
<td> userId </td>
<td> The Id of the user. </td>
<td> Yes </td>
</tr>
</tbody>
</table>

### Request
Example:
<pre>
{"groupName":"Holiday Plans!","username":"dimpu","userId":"5a1f0b80dd889909ccb548a6"}
</pre>
### Response
Description: Removes user from group.
Example:
<pre>
 {"lastErrorObject":{"updatedExisting":true,"n":1},"value":{"_id":"5a1f3425e2782915c402016b","username":"dimpu","userId":"5a1f0b80dd889909ccb548a6","groupsArray":["SE","SE2"]},"ok":1}
</pre>



## Add users to group

### Description
Registering users to a group.
### Endpoint
<pre>
/addGroupUsers
</pre>
### Method
<pre>
POST
</pre>

#### Fields
<table>
<thead>
<tr>
<td> Key </td>
<td> Description </td>
<td> Required </td>
</tr>
</thead>
<tbody>
<tr>
<td> groupName </td>
<td> The name of the group user is being removed from. </td>
<td> Yes </td>
</tr>
<tr>
<td> userarray </td>
<td> Array of users to be added to group. </td>
<td> Yes </td>
</tr>
</tbody>
</table>

### Request
Example:
<pre>
 [{"username":"dimpu","userId":"5a1f0b80dd889909ccb548a6"}]
</pre>
### Response
Description: Adds the user to the group and returns the result.
Example:
<pre>
 {"_id":"5a1f4a4fcba9ae0d6cced10b","userIdArray":[{"username":"becky","userId":"5a1f0baddd889909ccb548a7"},{"username":"manisha","userId":"5a1f0bd3dd889909ccb548a8"},{"username":"john","userId":"5a1f45c016e645233400516b"},{"username":"ajantha","userId":"5a1f0b46dd889909ccb548a5"},{"username":"dimpu","userId":"5a1f0b80dd889909ccb548a6"}],"groupName":"Holiday Plans!"}
</pre>


## Fetch members registered to a group.

### Description
Gets members of a group.
### Endpoint
<pre>
/fetchMembers
</pre>
### Method
<pre>
POST
</pre>
#### Fields
<table>
<thead>
<tr>
<td> Key </td>
<td> Description </td>
<td> Required </td>
</tr>
</thead>
<tbody>
<tr>
<td> groupName </td>
<td> The group name for which users are being fetched. </td>
<td> Yes </td>
</tr>
</tbody>
</table>

### Request
Example:
<pre>
 {"groupName":"Holiday Plans!"}
</pre>
### Response
Description: Fetches users from group.
Example:
<pre>
 [{"_id":"5a1f4a4fcba9ae0d6cced10b","userIdArray":[{"username":"becky","userId":"5a1f0baddd889909ccb548a7"},{"username":"manisha","userId":"5a1f0bd3dd889909ccb548a8"},{"username":"john","userId":"5a1f45c016e645233400516b"},{"username":"ajantha","userId":"5a1f0b46dd889909ccb548a5"}],"groupName":"Holiday Plans!"}]
</pre>

# User API
## get messages of selected user 
### Description
Fetches messages of user selected.
### Endpoint
<pre>
/getMessages
</pre>
### Method
<pre>
POST
</pre>
#### Fields
<table>
<thead>
<tr>
<td> Key </td>
<td> Description </td>
<td> Required </td>
</tr>
</thead>
<tbody>
<tr>
<td> userId </td>
<td> Unique Id of client</td>
<td> Yes </td>
</tr>
<tr>
<td> toUserId </td>
<td> User Id of selected user in the chat list </td>
<td> Yes </td>
</tr>
</tbody>
</table>

### Request
Example:
<pre>
{"userId":"5a04b06997749137b491e194","toUserId":"5a04b05097749137b491e193"}
</pre>
### Response 
Example:
<pre>
{"error":false,"message":[{"_id":"5a05047cd48e850ee0a384a4","fromUserId":"5a04b06997749137b491e194","message":":smile:","toUserId":"5a04b05097749137b491e193","fromSocketId":null,"timestamp":1510278268},{"_id":"5a08b84d2c7de2301c0fff26","fromUserId":"5a04b06997749137b491e194","message":"hi","toUserId":"5a04b05097749137b491e193","fromSocketId":null,"timestamp":1510520909},{"_id":"5a08b8982c7de2301c0fff27","fromUserId":"5a04b06997749137b491e194","message":"Whats up?","toUserId":"5a04b05097749137b491e193","fromSocketId":null,"timestamp":1510520984}]}
</pre>


## login
### Endpoint
<pre>
/login
</pre>
### Method
<pre>
POST
</pre>
#### Fields
<table>
<thead>
<tr>
<td> Key </td>
<td> Description </td>
<td> Required </td>
</tr>
</thead>
<tbody>
<tr>
<td> username </td>
<td> User name with which is client is registered. </td>
<td> Yes </td>
</tr>
<tr>
<td> password </td>
<td> Password of the client entered during registration. </td>
<td> Yes </td>
</tr>
</tbody>
</table>

### Request
Example:
<pre>
{"username":"manisha","password":"manisha"}
</pre>
### Response 
Example:
<pre>
{"error":false,"userId":"5a04b06997749137b491e194","message":"User logged in."}
</pre>

## Register User
### Endpoint
<pre>
/registerUser
</pre>
### Method
<pre>
POST
</pre>
#### Fields
<table>
<thead>
<tr>
<td> Key </td>
<td> Description </td>
<td> Required </td>
</tr>
</thead>
<tbody>
<tr>
<td> username </td>
<td> User name of the client registering </td>
<td> Yes </td>
</tr>
<tr>
<td> email </td>
<td> email Id of the client </td>
<td> Yes </td>
</tr>
<tr>
<td> password </td>
<td> Password of the client </td>
<td> Yes </td>
</tr>
</tbody>
</table>

### Request
Example:
<pre>
{"username":"JohnDoe","email":"jon@gmail.com","password":"jonxx"}
</pre>

### Response 
Example:
<pre>
{"error":false,"userId":"5a08d574f9f91422b854b0d0","message":"User registration successful."}
</pre>

## Duplicate user name check.
### Endpoint
<pre>
/usernameCheck
</pre>
### Method
<pre>
POST
</pre>
#### Fields
<table>
<thead>
<tr>
<td> Key </td>
<td> Description </td>
<td> Required </td>
</tr>
</thead>
<tbody>
<tr>
<td> username </td>
<td> User name of the client registering </td>
<td> Yes </td>
</tr>
</tbody>
</table>

### Request
Example:
<pre>
{"username":"emilyRivers"}
</pre>

### Response 
Example:
<pre>
{"error":false}
</pre>

## Update User Status.
### Endpoint
<pre>
/updateStatus
</pre>
### Method
<pre>
POST
</pre>
#### Fields
<table>
<thead>
<tr>
<td> Key </td>
<td> Description </td>
<td> Required </td>
</tr>
</thead>
<tbody>
<tr>
<td> username </td>
<td> User Name of the client registering </td>
<td> No </td>
</tr>
<tr>
<td> userid </td>
<td> User ID of the client registering </td>
<td> Yes </td>
</tr>
<tr>
<td> status </td>
<td> Status of the client registering </td>
<td> Yes </td>
</tr>
</tbody>
</table>

### Request
Example:
<pre>
{"userId":"5a04b06997749137b491e194",
"status":"Hey There, This is my new Status"}
</pre>

### Response 
Example:
<pre>
{"error":false,"userId":"5a04b06997749137b491e194","message":"User status changed successfully"}
</pre>

## Change User Password.
### Endpoint
<pre>
/changePassword
</pre>
### Method
<pre>
POST
</pre>
#### Fields
<table>
<thead>
<tr>
<td> Key </td>
<td> Description </td>
<td> Required </td>
</tr>
</thead>
<tbody>
<tr>
<td> username </td>
<td> User Name of the client registering </td>
<td> No </td>
</tr>
<tr>
<td> userid </td>
<td> User ID of the client registering </td>
<td> Yes </td>
</tr>
<tr>
<td> Password </td>
<td> Password of the client registering </td>
<td> Yes </td>
</tr>
</tbody>
</table>

### Request
Example:
<pre>
{"userId":"5a04b06997749137b491e194",
"password":"new_password"}
</pre>

### Response 
Example:
<pre>
{"error":false,"userId":"5a04b06997749137b491e194","message":"Password changed successfully"}
</pre>