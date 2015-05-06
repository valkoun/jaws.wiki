[Click here to view the auto-generated documentation](http://evision.ucclouds.com/darter/).

***

### Event Shouters and Listeners

Shouters are fired when certain events happen in Jaws, and allow Listeners to subscribe to these events. Below is a list of current event Shouters:

    Core            onAddComment
    Core            onDeleteComment
    Core            onUpdateComment
    Core            onAddUser
    Core            onDeleteUser
    Core            onUpdateUser
    Core            onAddGroup
    Core            onDeleteGroup
    Core            onUpdateGroup
    Core            onAddUserToGroup
    Core            onAddUserToFriend
    Core            onDeleteUserFromFriend
    Core            onFriendGroup
    Core            onDefriendGroup
    Core            onInstallTheme
    Core            onUninstallTheme
    Core            onDisableTheme
    Core            onUpdateMenuItem
    Core            onDeleteMenuItem
    Core            onAfterInsertMenuItem
    Core            onAfterUpdateMenuItem
    Core            onAfterDeleteMenuItem
    Core            onAddContent
    Core            onUpdateContent
    Core            onRemoveContent
    Core            onBeforeShouterCalled
    Core            onShouterCalled

***

### Gadget Shouters and Listeners

To learn about the Event Shouters and Listeners that each Gadget provides, please view the respective Gadget wiki pages, under the heading "Shouters and Listeners".

***

### Custom Listeners for Shouters

**Shouters** would be no good without **Listeners** to "subscribe" to the event that was shouted. Custom Listeners can be added to each site's:

    /data/hooks/Shout.php

file. This file should contain methods with the name of the Shouter we're listening for.

For example, to add a custom Listener for the `onAddUser` Shouter, you would add the following method to `/data/hooks/Shout.php`:

    function onAddUser($params) {
     $user_id = $params;
    }