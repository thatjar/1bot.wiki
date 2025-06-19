# Category: Starboard

Starboard is only usable in servers with 1Bot installed on the server, not on an account.

## /starboard_set

Set the channel and threshold for the starboard. This will enable the starboard if it is not already enabled.

**Options:**  
`channel` (required): The channel to set the starboard in.  
`min_stars` (optional): Threshold of star reactions required for a message to be added to the starboard. Must be between 2-20. Default: 5.

**Permissions Required:** Manage server (can be overridden).

## /starboard_disable

Disable the starboard for the current server.

**Permissions Required:** Manage server (can be overridden).

## /starboard view_config

View the current starboard configuration for the server.

## /starboard server_stats

View the starboard statistics for the current server, including the number of starred messages, average stars, and more.

## /starboard user_stats

View the starboard statistics for a specific user in the current server, including the number of starred messages, average stars received, and more.

**Options:**  
`user` (optional): The user to view statistics for. Default: you.
