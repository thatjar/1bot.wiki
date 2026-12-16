# Category: Moderator Commands

All the commands in this category are only usable in servers with 1Bot installed on the server, not on an account.

## /embed

Create a rich embed with a custom title, content, thumbnail, and image. You can also choose whether you want to be displayed as the author.

**Permissions required:**  
Manage messages (can be overridden).

## Command group: /purge

A group of commands that allow you to bulk delete messages in the current channel with various filters.  
**Due to Discord limitations, only up to 100 messages can be deleted at once and they must be less than two weeks old.**

**Common option:**  
`count`: Number of messages to delete. Must be between 1-100.

**Permissions Required (for all subcommands):** Manage messages, Read message history.

## /purge any

Bulk delete messages (standard; no filters applied).

## /purge bots

Bulk delete messages sent by bots only.

## /purge humans

Bulk delete messages sent by humans only.

## /purge user

Bulk delete messages sent by a specific member.

**Options:**  
`user` (required): The user whose messages to delete.

## /disablethreads

Disable permissions to create public and private threads for a role in the current channel.

**Options:**  
`role` (optional): The role to set permissions for. Default: `@everyone`.  
`reason` (optional): Reason that appears in the audit log.

**Permissions Required:** Manage roles.

## /slowmode

View the current slowmode in the current channel or change it. Leave the options blank to view the slowmode.

**Options:**  
`amount` (optional): Amount to set slowmode to, corresponding to the unit set in the unit option. Decimal numbers allowed. Default: None, view current slowmode.  
`unit` (optional): Unit for the amount (seconds, minutes, hours). Default: seconds.

**Permissions Required:** Manage channels.

## /lock

Make the current channel read-only for a role (disable their permissions to send messages and create threads)

**Options:**  
`role` (optional): The role to set permissions for. Default: `@everyone`.  
`disablethreads` (optional): Whether to also disable thread creation permissions for this role. Default: True.  
`reason` (optional): Reason that appears in the audit log.  
`silent` (optional): Whether to hide the lock message (perform the lock without sending any message publicly). Default: False.

**Permissions Required:** Manage roles.

## /unlock

Reset message and thread creation permissions in the current channel for a role.

**Options:**  
`role` (optional): The role to reset permissions for. Default: `@everyone`.  
`resetthreads` (optional): Whether to also reset thread creation permissions for this role. Default: True.  
`reason` (optional): Reason that appears in the audit log.  
`silent` (optional): Whether to hide the unlock message (perform the unlock without sending any message publicly). Default: False.

**Permissions Required:** Manage roles.

## /timeout

Time out a member for some amount of time, or remove timeout from them.
Leave the duration blank to remove timeout.  
Note: All duration options add up and their total will be the actual timeout duration. Total duration cannot exceed 28 days.

**Options:**  
`user` (required): The member to set timeout for.  
`minutes` (optional): Number of minutes of timeout duration. Default: 0.  
`hours` (optional): Number of hours of timeout duration. Default: 0.  
`days` (optional): Number of days of timeout duration. Default: 0.  
`reason` (optional): Reason that appears in the audit log.  
`silent` (optional): Whether to hide the timeout message (perform the timeout without sending any message publicly). Default: False.

**Permissions Required:** Time out users.

## /ban

Ban any user (member or non-member) from the server and customise the bulk deletion of their messages.  
Note: Duration from days and hours are added up and the total is the actual message history to delete.

**Options:**  
`user` (required): The user to ban. If they are not a member, input their [user ID](home#2-how-can-i-select-a-non-member-for-a-command-eg-ban-or-userinfo).  
`delete_days` (optional): Number of days of message history to delete. Default: 0.  
`delete_hours` (optional): Number of hours of message history to delete. Default: 1.  
`reason` (optional): Reason that appears in the audit log.  
`silent` (optional): Whether to hide the ban message (perform the ban without sending any message publicly). Default: False.

**Permissions Required:** Ban members.
