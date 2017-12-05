##  Login and Registration Page

### 1) Account Registration

In order to create an account for using the instant-messaging services, the user needs to input the following details in the login page:

* Username: Username is unique, hence the user needs to choose a username which is not present in the database. For the ease of selection, we automatically warn the user if the username is already taken dynamically. 

* Password: The user can enter a password of his choice, but stronger the password, better the security is.

* Email: The user needs to enter his email id to register for this service. 

After entering these details, the user needs to click <kbd> Create Account </kbd> on the register account page and if the account creation is successful, the user is taken to his unique homepage. If the account creation is unsuccessful, an appropriate alert is popped up to inform the user about the error. 

### Expected Outputs:

**1. Redirection to Home Page:** This implies that the user has successfully created an account and his credentials are successfully stored in the database. 

**2. Username can't be empty for registration:** This implies that the user tried to register for an account without entering a username.
 
**3. Password can't be empty for registration:** This implies that the user tried to register for an account without entering a password.

**4. Email can't be empty for registration:** This implies that the user tried to register for an account without entering an e-mail id.

![Account Creation](https://github.com/HarshithaGandamalla/WhatsUpClone/blob/master/whatsappclone/gifs/Account%20Creation.gif)


### 2) Login to your account

After Creating an account, the user can log in to his account anytime by entering the following credentials in the login page.

* Username: The username which is entered by the user during the registration step.

* Password: The password chosen by the user during the registration step. 

Note that it is not mandatory for the user to enter his email. He/She can either enter the email it or not during the login process. 

* After entering these credentials, the user needs to click on the <kbd>login</kbd> button at the bottom. 
* If the login is successful, the user is redirected to the homepage. 
* If the details he/she entered is incorrect, he will be notified by an appropriate alert. 

![Login](https://github.com/HarshithaGandamalla/WhatsUpClone/blob/master/whatsappclone/gifs/Login.gif)

### Expected Outputs:

**1. Redirection to Home Page:** This implies that the user has successfully logged in and his Online tag in the database is set to 'Y' which indicates the online users. 

**2. Username can't be empty.:** This implies that the user tried to log into the account without entering a username.
 
**3. Password can't be empty.:** This implies that the user tried to log into the account without entering a password.

**4. Invalid Credentials:** This implies that the user tried to log into the account with either a wrong username or a wrong password.

**5. User not found ,please register:** This implies that the user tried to log into the account with a userid which is not in the database i.e. there is no account registered with that particular username.

## Home Page

### 1) Online and Offline

* After logging in, the user can see all his friends who are currently online by looking at the list of users under the <kbd>online</kbd> tab. 
* The user can also see the offline users by clicking on the <kbd>Offline</kbd> tab.

![Online&Offline](https://github.com/HarshithaGandamalla/WhatsUpClone/blob/master/whatsappclone/gifs/Online%20and%20Offline.gif)


### 2) Send and Receive messages: 

* User can send messages to his friends or receive messages from his friends on the home page. 
* The user can send a message by selecting the friend who is either online or offline. 
* In order to enhance the user experience, the user can use the elastic search functionality to find his friends. He/She can achieve this by simply clicking on the <kbd>search</kbd> tab and typing the name of his recipient. 
* After selecting the recipient, the user can send a message to the recipient by entering his/her message in the chat footer. 
* After entering his message, the user can click on the <kbd>send</kbd> button to send the message. 
* All the messages user sent is on the right side with green border whereas all the messages user receive is on the left side with yellow border. 

![Send_MSG](https://github.com/HarshithaGandamalla/WhatsUpClone/blob/master/whatsappclone/gifs/Send%20Message.gif)


### 3) Updating Status

* User can update his status by clicking on the <kbd>Update Status</kbd> button on the top left-hand side. 
* After clicking on this button, the user can enter his new status in the text box and then click on the <kbd>Update Status</kbd> button below. 
* If he is successful, the user is automatically alerted with an alert saying 'status updated successfully.'

![Status Update](https://github.com/HarshithaGandamalla/WhatsUpClone/blob/master/whatsappclone/gifs/Status%20Update.gif)

### 4) Creating a Group

* One of the most important features of this application is the handling the ability the user to create groups. 
* In order to create the group, the user needs to click the <kbd>Create Group</kbd> button on the top left hand side.
* After clicking on this button, the user can enter the name of his group in the text box and then click on the create group button below. 

![Group Creation](https://github.com/HarshithaGandamalla/WhatsUpClone/blob/master/whatsappclone/gifs/Group%20Creation.gif)

### 5) Add users to the Group

* After creating the group, the user can add members to the group by clicking on the add button adjacent to the group's name in the <kbd>Online </kbd>tab. 
* After clicking on the <kbd> add </kbd> button, the list of friends the user have is displayed and the user can simply add the users to the group by marking the checkbox adjacent to the desired user. 

![Add Users](https://github.com/HarshithaGandamalla/WhatsUpClone/blob/master/whatsappclone/gifs/Add%20Users.gif)

### 6) Delete Users from the Group

* The user can delete users from the group in the similar way he/she added the users. 
* The user can delete members from the group by clicking on the <kbd> delete </kbd> button adjacent to the group's name in the Online tab. 
* After clicking on the <kbd> delete </kbd> button, the list of friends in the group is displayed and the user can simply delete the users from the group by un-marking the checkbox adjacent to the desired user. 

![Delete Users from the group](https://github.com/HarshithaGandamalla/WhatsUpClone/blob/master/whatsappclone/gifs/Delete%20users%20in%20a%20group.gif)

### 7) Send and receive messages in the Group

* After creating, adding and deleting the members in the group, members of the group can send and receive the messages in the group among themselves. 
* Whenever the user sends a message in the group once, all the members of the group can read this message and can reply to this message by clicking on the <kbd>group's name</kbd> in the online tab

![SendMessages1](https://github.com/HarshithaGandamalla/WhatsUpClone/blob/master/whatsappclone/gifs/Send%20message%20in%20a%20group.gif) 

![SendMessages2](https://github.com/HarshithaGandamalla/WhatsUpClone/blob/master/whatsappclone/gifs/Send%20message%20in%20a%20group%202.gif)
### 8) Update Profile Pic
* Click on the <kbd> Menu </kbd> at the top to open the profile of the User. 
* Later Click on <kbd> Update Profile</kbd> to Update the Profile Picture
* The Image is stored in AWS S3 cloud and retreived from there
![Profile Pic1](https://github.com/HarshithaGandamalla/WhatsUpClone/blob/master/whatsappclone/gifs/picUpload.gif)
![Profile Pic Upload2](https://github.com/HarshithaGandamalla/WhatsUpClone/blob/master/whatsappclone/gifs/Uploadprofile2.gif)

### 9) Change Password
* Click on the <kbd> Change Password </kbd> at the top right of the screen. 
* You'll get a text field where you can input your password.  
* Input your text in the text box and click on <kbd> Change Password </kbd> at the bottom. 
![Change Password](https://github.com/HarshithaGandamalla/WhatsUpClone/blob/master/whatsappclone/gifs/ChangePassword.gif)
### 10) View Your Profile
* To view your username, profile picture, status and your email id, please click on the top left menu button, it'll direct the user to his/her profile page.
  ![Profile](https://github.com/HarshithaGandamalla/WhatsUpClone/blob/master/whatsappclone/gifs/Profile.gif)
### 11) LogOut
* Click on the <kbd> LogOut </kbd> at the top to LogOut from the Session. 
![Logout](https://github.com/HarshithaGandamalla/WhatsUpClone/blob/master/whatsappclone/gifs/logout1.gif)
