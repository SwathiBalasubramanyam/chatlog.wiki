### HTML
***

* `GET /` - `StaticPagesController#FrontendIndex`

### API ENDPOINTS
***
## session
* `GET /api/session` - restore session
* `POST /api/session` - login 
* `DELETE /api/session` - logout

## users
* `GET /api/users/?workspaceId=` - retrieve users for a given workspace
* `POST /api/users` - create a user
* `PATCH /api/users` - update user's attribute
* `GET /api/users/:id` - get info abt user along with all the workspaceId and channelId info

## workspaces
* `GET /api/workspaces/?ids=` - retrieve workspaces for a given  user, ids will be coming from the currentUser slice of state
* `POST /api/workspaces` - create a workspace
* `PATCH /api/workspaces` - update a workspace

## channels
* `GET /api/channels/?workspaceId=` - retrieve channels for a given  workspace
* `POST /api/channels` - create a channel
* `PATCH /api/channels` - update a channel

## messages
* `GET /api/messages` - retrieve direct messages for a given user, all messages that a user has access to.
* `POST /api/messages` - create a workspace





