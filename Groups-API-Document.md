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

# User API