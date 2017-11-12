# Groups API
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
#### Description: Adds the group name into the groups array of the user creating the group and returns the result.
Example:
<pre>
{"error":false,"message":{"_id":"5a04b09c97749137b491e196","username":"manisha","userId":"5a04b06997749137b491e194","groupsArray":["Software Engineering","Holiday Plans!","TeamWork!"]}}
</pre>


## **URL: /getGroupMessages**
* **Description**: _To fetch messages of a group._
* **Method**: _POST_
* **URL Params**: _None_
* **Data Params**: _groupName_
* **Sample request body**: _{ "groupName" : "SE Project"}_
* **Sample response body**: _{"error" : "true", message: ["Hi","Hello","Working on User functionality today.."]}_