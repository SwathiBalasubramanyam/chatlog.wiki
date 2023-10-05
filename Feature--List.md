Welcome to the ChatLog Feature List !! ChatLog, a clone of Slack, is a messaging service that allows users to send messages to another user or to a channel they have access to.

### 1. Planning/Design docs/Hosting on Render (0.5 days)
### 2. User Authentication (2 days)
     * Users can signup, sign-in, logout.
     * Users can use demo login to try the site.
     * Front-end pages for user sign-in flow
### 3. Work-spaces (2 days)
     * Users should be able to create a workspace.
     * Users will be an admin(if workspace created by them)/member.
     * All workspace members can read/retrieve a workspace.
     * Admins can edit a workspace, members don't have the permissions to edit.
     * Front-end pages for all the CRU operations.
### 4. Channels (2 days)
     * has a is_channel flag to differentiate between Channel and direct messages.
     * general and random channels are created by default and all the members of the workspace are automatically added to these channels 
       when they join a workspace.
     * Admins of a workspace should be able to create a channel. 
     * Should be able to add members to a channel.
     * Updates to channel should be done only by admins of channel
     * Read permissions for all members
     * Admins should be able to delete a channel. 
### 5. Direct Messages (2 days)
     * Direct messages are a type of channel.
     * Any member can create a direct messages channel.
     * Ability to add a member of the work-space into the channel.
     * A default direct message channel, with only user as member is created.
### 6. Messages (2 days)
     * setup web-sockets
     * users should be able to create a Message in the channel, direct messages channel or as a reply to the message.
     * update/delete can be done only by owners of the message
     * channel members can read the messages.
     * If a member leaves a channel, the messages are still kept and are shown to other users.
### 7. Production READ-ME (0.5 days)
### 8. Bonus features
      * emoji reactions
      * formatting text
      * search
      * file sharing