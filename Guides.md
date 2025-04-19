<!-- markdownlint-disable MD028 -->

# Guides

## Setting up ban functions

<!--
> [!NOTE]
> Unfinished
-->

### Roles

> [!IMPORTANT]
> *Variables that need to be configured before continuing:*
>
> `LOG_CHANNEL`
>
> All Owner and Moderator related roles.

The bot uses two roles, one for banned users,
and one for users who submitted a ban appeal.

Create a role called "Banned",
and the other called "Submitted Ban Appeal".
Once that's done, get the Role IDs.
If you don't know how to, Google it or something.

Once you have the Role IDs,
replace the default IDs in the `BANNED_ROLE` and `SUBMIT_BAN_APPEAL_ROLE` variables
with the ones from the Roles you made.

### Channel Setup

In your server, set up a category called "banned", or something like that.
Set the permissions to where only the banned users (and mod roles of your choosing)
are able to view, while the others can't. Also, make sure banned users can't chat.

Then, add a channel called "info" or "banned-info".
Optionally, you can also have a channel where banned people can chat
(if you set the roles to chat in the channel), if you want.

Here's the setup my server uses:

![banned category](./assets/guides/ban/channel-category-setup.png)

In the **Info Channel**, put a message similar to the one in the screenshot:

![banned info message](./assets/guides/ban/banned-info-msg.png)

You now should be all set!
