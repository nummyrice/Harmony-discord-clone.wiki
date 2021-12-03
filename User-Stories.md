# Users

### Sign Up Functionality
User Story
as a user, I want to create an account (```/signup```) so I can use the service

Acceptance Criteria
- [ ] A link/button appears in the navigation for Sign Up (only when not already logged in).
- [ ] When clicking the link/button the user is redirected to a sign-up form (/signup).
- [ ] After filling out the form and clicking a Submit button an account is created.
- [ ] The user is redirected to a blank page with a menu of subscribed/created servers on the left (/${user}/main).
- [ ] The user can visually identify they’ve been logged in/signed up by having their username displayed at the bottom of the channel list to the left

### Login Functionality
User Story
As a user with an account I want to login (```/login```)to my account to utilize the service

Acceptance Criteria

- [ ] main page only renders splash unless the user is logged in
- [ ] a link button appears in the navigation bar which will drop down inputs for login credentials
- [ ] after filling out the form with username and password and clicking a Login button the user is logged in
- [ ] the user is redirected to main which will now display their profile on the bottom left under the server list
- [ ] The user is redirected to a blank page with a menu of subscribed/created servers on the left (/${user}/).


### Logout Functionality
User Story
As a user with an account I want to logout (```/logout```)of my account to ensure it is not used without my permission

Acceptance Criteria

- [ ] when selecting your profile image, you will be brought to your profile page(```/profile```). A logout link button will be displayed
- [ ] after clicking the Logout button, the user will be signed out of the session and redirected to the splash page.

# Server
### Create Server
User Story
As a signed in user I want to create and own a server so that I can communicate with those I invite.

Acceptance Criteria
- [ ] on the far bottom left there will be a plus button underneath the user's server list
- [ ] this link button, when pressed, will display a modal for creating a new server
- [ ] in the modal the user can enter a title and upload an image
- [ ] at the bottom of the modal is a submit link (```/servers```) to create your server
- [ ] the modal can be submitted without an image, but it must have a title

### Edit Server
User Story
as a server owner I want to edit the server title as a way to customize and organize servers

Acceptance Criteria
- [ ] at the top of the channel list (same column as the user profile picture) lists the server title
- [ ] next to the server title is a button that drops down with edit and delete buttons(```/servers/serverId```)
- [ ] when clicked, this will bring up a modal where you can change the title and/or upload a new server image
- [ ] the submit button at the bottom of the modal can then be pressed to update the server details

### Delete Server
User Story
As a server owner I want to delete a server I own because I have no use for it any more

Acceptance Criteria
- [ ] at the top of the channel list (same column as the user profile picture) lists the server title
- [ ] next to the server title is a button that drops down with edit and delete buttons(```/servers/serverId```)
- [ ] when the delete button is selected a modal is displayed
- [ ] in the modal is a confirmation asking you if you'd like to delete your server and all of its contents or cancel

### Invite Other Users
User Story
As a server owner I want to invite other users to my server so that we can use the server live chat

Acceptance Criteria
- [ ] at the top of the channel list (same column as the user profile picture) lists the server title
- [ ] next to the server title is a button that drops down with edit, delete, and invite buttons
- [ ] when invite is selected a modal with a link to the server is provided
- [ ] if a signed in user makes a get request to the url for a server, they will be automatically added to the server's user list (```servers/serverId```)
- [ ] the user can then back out of the modal via a x or cancel button

# Channel
### Create Channel
User Story
As a server owner I want to create channels within my server so that live chat can be organized

Acceptance Criteria
- [ ] when a user has their server selected, a plus button will be listed in the channel column
- [ ] when a user selects the plus button, a modal appears 
- [ ] the user can enter a title for the channel and select submit or cancel (```/servers/serverId```)
- [ ] if the user submits the channel they will be redirected to the channel live chat section
- [ ] the user must enter a title before submitting or an alert/error will be raised

### Edit Channel
User Story
As a server owner I want to edit the channel title to allow for change in server organization over time

Acceptance Criteria
- [ ] when a user has their server selected a cog will appear next to the channel name
- [ ] when the cog is selected a modal will appear displaying the title. The user can change the title. (this modal also contains a delete button)
- [ ] if the user submits the new information they will be redirected to that channel's most recent messages (```/servers/serverId/channelId```)
- [ ] the user must enter a title before submitting or an alert/error will be raised


### Delete Channel
User Story
As a server owner I want to delete a channel because I have no use for it anymore

Acceptance Criteria
- [ ] when a user has their server selected a cog will appear next to the channel name
- [ ] when the cog is selected a modal will appear displaying the title and an "edit" or "delete" button (```/servers/serverId/channelId```)
- [ ] the user can select delete to be prompted to confirm their decision to delete the channel and all of its messages

# Messages/Live Chat
### Add a Message
User Story
As a signed in user I want to add messages to channels to communicate with other users

Acceptance Criteria
- [ ] when selecting any channel for a server you have joined (including your own), a input will be displayed at the bottom of the page
- [ ] the user can then submit their message(```/servers/serverId/channelId```)
- [ ] the current channel will then be refreshed and any recent messages (including their own) will be displayed

### Edit a Message
User Story
As a signed in user I want to edit my message in case I made a mistake

Acceptance Criteria
- [ ] when a user hovers their mouse of one of their own messages, a button to edit will be displayed
- [ ] if the user selects the edit button, a modal will surface displaying the message which they selected in an input field
- [ ] the user can then edit or delete characters from their message
- [ ] at the bottom of the modal "update" and "cancel" buttons will be displayed(```/servers/serverId/channelId/messageId```)
- [ ] the user can choose to submit their edited message which closes the modal and refreshes the channel page
- [ ] or the user can cancel and have the modal disappear

### Delete a Message
User Story
As a signed in user I want to delete my message in case it was a mistake or decide I don't want it displayed any more

Acceptance Criteria
- [ ] if a user hovers over their posted message, along with an edit button, a delete button will appear
- [ ] when pressed, a modal to confirm they would like to delete their message will appear
- [ ] the message will be deleted from the database and the channel will refresh (the modal will also close) (```/servers/serverId/channelId```)


# Direct Messaging
### Create a DM
User Story
As a signed in user I want to "private" message one or more users so that I can more "directly" communicate with them

Acceptance Criteria
- [ ] in the top left corner there will be a DIRECT MESSAGE symbol
- [ ] a user who clicks on this will be brought to a list of all the user they have DMs with
-[ ] here they can choose to create a new DM by pressing a "new DM" button (```servers/serverId```)
- [ ] when clicked, a modal will appear that allows a user to search for a username

### Edit a Message
User Story
As a signed in user I want to edit my message in case I made a mistake

Acceptance Criteria
- [ ] when a user hovers their mouse over one of their own messages, a button to edit will be displayed
- [ ] if the user selects the edit button, a modal will surface displaying the message which they selected in an input field
- [ ] the user can then edit or delete characters from their message
- [ ] at the bottom of the modal "update" and "cancel" buttons will be displayed(```/servers/serverId```)
- [ ] the user can choose to submit their edited message which closes the modal and refreshes the PM server channel
- [ ] or the user can cancel and have the modal disappear

### Delete a Message
User Story
As a signed in user I want to delete my message in case it was a mistake or decide I don't want it displayed any more

Acceptance Criteria
- [ ] if a user hovers over their posted message, along with an edit button, a delete button will appear
- [ ] when pressed, a modal to confirm they would like to delete their message will appear
- [ ] the message will be deleted from the database and the PM server channel will refresh (the modal will also close) (```/servers/serverId```)