### HTML
***

* `GET /` - `StaticPagesController#FrontendIndex`

### API ENDPOINTS
***
`session`
* `GET /api/session` - restore session
* `POST /api/session` - login 
* `DELETE /api/session` - logout

`users`
* `GET /api/users/?workspaceId=` - retrieve users for a given workspace
* `POST /api/users` - create a user
* `PATCH /api/users` - update user's attribute
* `GET /api/users/:id` - get info abt user along with all the workspaceId and channelId info

` workspaces`
* `GET /api/workspaces/?ids=` - retrieve workspaces for a given  user, ids will be coming from the currentUser slice of state
* `POST /api/workspaces` - create a workspace
* `PATCH /api/workspaces` - update a workspace

`workspace_members`
* `POST /api/workspace_members` - to add a user to workspace
* `DELETE /api/workspace_members` - to remove a user/leave a workspace

`channels`
* `GET /api/channels/?workspaceId=` - retrieve channels for a given  workspace
* `POST /api/channels` - create a channel, if is_channel is true, then the user creating should be admin of workspace
* `PATCH /api/channels` - update a channel , only by admins
* `DELETE /api/channels` - delete a channel, only by admins

`channel_members`
* `POST /api/workspace_members` - to add a user to a channel
* `DELETE /api/workspace_members` - to remove a user/ leave a channel

`messages`
* `GET /api/messages` - retrieve direct messages for a given user, all messages that a user has access to.
* `POST /api/messages` - create a workspace
* `PATCH /api/messages` - patch a message
* `DELETE /api/messages` - delete a message






