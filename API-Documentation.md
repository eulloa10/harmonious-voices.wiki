# /users
 - GET: get all users
 - POST: create user

# /users/:userId
 - get one user
 - PUT: update one user
 - DELETE: delete one user

# /servers
 - GET :get all servers
 - POST: create a server

# /servers/:serverId
  - get a server
  - PUT: update a server
  - DELETE: delete a server 

# /servers/:serverId/channels
  - GET: get all channels for the server
  - POST: create channel for server

# /servers/:serverId/channels/:channelId
  - get one server channel
  - PUT: update server channel
  - DELETE: delete server channel

# /channels/me
  - GET: get all direct message channels
  - POST: create direct message channel

# /channels/me/:channelId
  - DELETE: delete channel
  - PUT: update channel 

# /channels/:channelId/messages
  - GET: get messages for a channel
  - POST: create messsage for a channel

# /mesesages/:messageId
  - PUT: update message
  - DELETE: delete message


# IDEAS...

# Session Endpoints

### /me

- GET: Returns current user's information
- PUT: Updates a user's information
- DELETE: Deletes current user

### /login
- POST: Logs in user with valid credentials and returns current user's information

### /signup

- POST: Creates a new user, logins in user, and returns current user's information


# Server Endpoints

### /me/servers

- GET: Returns all current user's servers
- POST: Creates a new server

### /me/servers/:serverId
- PUT: Updates a server owned by the current user
- DELETE: Deletes a server owned by the current user


# Channels within Servers Endpoints

### /servers/:serverId/channels
- GET: Returns all channels that belong to a certain channel
- POST: Authorized user can create a new channel for a certain server

### /servers/:serverId/channels/:channelId
- PUT: Authorized user can update a certain channel's settings
- DELETE: Authorized user can delete a certain channel


# Direct Messaging Endpoints

### /me/direct-channels
- GET: Returns all of the current user's direct messaging channels
- POST: Authorized user can create a new direct messaging channel

### /me/direct-channels/:channelId
- PUT: ???
- DELETE: Authorized user can delete a direct messaging channel


# Messages

## Messages in Servers

### /me/servers/:serverId/channels/:channelId/messages
- GET: Returns all messages in a certain channel within a server
- POST: Authorized user can post a message inside a channel within a server

### /me/servers/:serverId/channels/:channelId/messages/:messageId
- PUT: Authorized user can edit their message in a channel within a server
- DELETE: Authorized user can delete a message in a channel within a server

## Messages in Direct Messaging

### /me/direct-channels/:channelId/messages
- GET: Returns all messages in a certain direct messaging channel
- POST: Authorized user can post a message inside a direct messaging channel

### /me/direct-channels/:channelId/messages/:messageId
- PUT: Authorized user can edit their message in a direct messaging channel
- DELETE: Authorized user can delete a message in a direct messaging channel