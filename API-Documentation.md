# Session Endpoints

### /me

- GET: Returns current user's information
- PUT: Updates a user's information
- DELETE: Deletes current user

### /login
- POST: Logs in user with valid credentials and returns current user's information

### /signup

- POST: Creates a new user, logins in user, and returns current user's information

### /me/servers

- GET: Returns all current user's servers
- POST: Creates a new server

# User Endpoints

### /users
 - GET: get all users
 - POST: create user

### /users/:userId
 - get one user
 - PUT: update one user
 - DELETE: delete one user

# Server Endpoints

### /servers
 - GET :get all servers
 - POST: create a server

### /servers/:serverId
  - get a server
  - PUT: update a server
  - DELETE: delete a server 

# Channels within Server Endpoints

### /servers/:serverId/channels
  - GET: get all channels for the server
  - POST: create channel for server

### /servers/:serverId/channels/:channelId
  - get one server channel
  - PUT: update server channel
  - DELETE: delete server channel

# Direct Messaging Channels

### /me/channels
  - GET: get all direct message channels
  - POST: create direct message channel

### /me/channels/:channelId
  - DELETE: delete channel
  - PUT: update channel 

# Message Endpoints

### /channels/:channelId/messages
  - GET: get messages for a channel
  - POST: create messsage for a channel

### /messages/:messageId
  - PUT: update message
  - DELETE: delete message