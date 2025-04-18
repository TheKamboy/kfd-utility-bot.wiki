<!-- markdownlint-disable MD028 -->

# Guides

## Setting up ban functions

### Roles

> [!NOTE]
> Unfinished

> [!IMPORTANT]
> *Required Variables that doesn't use defaults:*
>
> `LOG_CHANNEL`
>
> All Owner and Moderator related roles.
>
> Some other variables are taught on how to be configured here.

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
Then, add a channel called "info" or "banned-info".
Optionally, you can also have a channel where banned people can chat, if you want.

Here's the setup my server uses:

![banned category](./assets/guides/ban/channel-category-setup.png)

In the **Info Channel**, put a message similar to the one in the screenshot:

![banned info message](./assets/guides/ban/banned-info-msg.png)
