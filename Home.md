**Welcome to the 1Bot Wiki. This serves as documentation for all of 1Bot's commands and features.**

# Quick tips

## Context menu commands

1Bot has various commands that also have a context-menu version.  
There are two types of context menu commands: Message commands and User commands.  
**Message commands:** On desktop, right click a message and go to Apps. On mobile, hold down a message and go to Apps.  
**User commands:** On desktop, right click a user (their name or avatar on a message, or their entry in the member list) and go to Apps. On mobile, open their profile, tap the three-dot menu and go to Apps.

## Support server

Join [the support server](https://discord.gg/JGcnKxEPsW) to get help with 1Bot.  
If you don't have a GitHub account, you can also submit bug reports and suggestions in the server.

# FAQ

## 1. How can I disable a command?

With the Manage Server permission, you can go to Server Settings > Integrations > 1Bot and look for the command you want to disable. If you want to disable it for all users, add a role override for the `@everyone` role and deny the command for it. Similarly, you can also override commands for other roles or for channels.  
Some commands you may want to disable to keep language clean include /urban, /lyrics, /define, and /xkcd.

## 2. How can I select a non-member for a command (e.g., /ban or /userinfo)?

Make sure you have Developer Mode enabled on Discord and input the user's User ID - which can be obtained by right-clicking a user (or tapping and holding on mobile and opening the three-dot menu)

## 3. Why can't I use some commands with 1Bot installed on my account?

1Bot does not have access to everything that it would if it were installed on the server. For the full feature set, you will need 1Bot installed on a server.
