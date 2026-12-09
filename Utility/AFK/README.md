# AFK System — Version 2
> Version 2 is an expanded AFK system I wrote for YAGPDB.xyz. It keeps the core AFK features from Version 1 and adds database-based configuration, safety controls, and moderation commands.

- [Jump to Installation](#installation) or scroll down.

## Features

- ✅ Set an AFK status with a reason and optional duration.
  - Use the configured separator between the reason and duration. For example, with the default `&&&`, use `-afk Out for lunch &&& 2h`.
  - If no reason is supplied, the configured default message is used (or a reason can be required by your configuration).
- ✅ Shows how long a member has been AFK and, when a duration was set, how much time remains.
- ✅ Detects AFK members when they are mentioned or when someone replies to their message.
- ✅ Supports multiple mentioned/replied-to AFK members in one response.
- ✅ Can add an AFK nickname prefix or suffix, react to AFK set/remove messages, and send reply messages.
- ✅ Supports AFK reasons containing line breaks and message attachments (when uploads are enabled).
- ✅ Supports removing AFK on any message or only when the member uses the AFK command.
- ✅ Includes role-based allow/deny restrictions and a restricted-role setting.
- ✅ Includes staff commands to list AFK members, clear a member's AFK, toggle a member's restricted role, load configuration, or reset all AFK statuses.
- ✅ Includes help and guild-configuration commands, plus optional moderation logging.
- ✅ Removes AFK data when a member leaves the server using the leave-feed code.

### Commands

The default prefix is `-`; it can be changed in the configuration inside `Regex-2.yag`.

| Command | What it does |
| --- | --- |
| `-afk {reason} [&&& {duration}]` | Set or update your AFK status. Duration is optional. |
| `-afk` | Remove your AFK manually. |
| `-afkhelp` | Show the help message. |
| `-afkguildconfig` | Show the saved guild configuration. |
| `-afklist` | List AFK members (staff only). |
| `-afkload {reason}` | Save the configuration to the database (staff only). |
| `-afkreset {reason}` | Clear all AFK statuses (staff only). |
| `-afkclear @user {reason}` | Clear a member's AFK status (staff only). |
| `-afktoggle @user {reason}` | Toggle the configured restricted role for a member (staff only). |

Staff commands that change data require a reason when `RequireReason` is enabled. Staff access is granted to members with Administrator/Manage Server permissions or a configured staff role.

## Configuration

Version 2's settings are in `Regex-2.yag`, inside the `$C` configuration near the top of the file. Edit them for your server, then run `-afkload {reason}` to save the settings to the database.

The main settings include:

- `Command`: command prefix/name, separator, upload support, whether AFK is removed on any message, and nickname prefix/suffix settings.
- `Safety`: staff roles, allow/deny role list, restricted role, whether staff commands need a reason, and the moderation-log channel.
- `Use`: set/remove reactions and replies, and whether those reply messages should be deleted after a delay.
- `Message`: messages shown when users are blocked by safety settings and the default AFK reason.

**Important:** Replace the example role IDs and log-channel ID in the supplied configuration with IDs from your own server. Review all settings before running `-afkload`; the configuration file contains example IDs that are specific to my server.

If you do not want the bot to change member nicknames, set `Command.Nick.Enabled` to `false`. To stop AFK from being removed on every message, set `Command.RemoveOnM` to `false`.

---

## Demo

The images below show the AFK command examples. The configured replies/reactions and other settings affect what appears.

<details>
<summary>1</summary>
<img src="https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/main/Assets/Assets/Commands/AFK/Command_AFK_1.jpg" alt="AFK demo 1" width="400">
</details>

<details>
<summary>2</summary>
<img src="https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/main/Assets/Assets/Commands/AFK/Command_AFK_2.jpg" alt="AFK demo 2" width="400">
</details>

<details>
<summary>3</summary>
<img src="https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/main/Assets/Assets/Commands/AFK/Command_AFK_3.jpg" alt="AFK demo 3" width="400">
</details>

<details>
<summary>4</summary>
<img src="https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/main/Assets/Assets/Commands/AFK/Command_AFK_4.jpg" alt="AFK demo 4" width="400">
</details>

<details>
<summary>5</summary>
<img src="https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/main/Assets/Assets/Commands/AFK/Command_AFK_5.jpg" alt="AFK demo 5" width="400">
</details>

---

## Installation

### 1. Add the message handler

Copy [Regex-1.yag](https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/main/Utility/AFK/Version%202:%20Code%20Files/Regex-1.yag) into a new YAGPDB custom command.

- Trigger type: `Regex`
- Trigger: `\A` (or `.*`) so the command can check messages for AFK status, mentions, and replies.

### 2. Add the commands and configuration

Copy [Regex-2.yag](https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/main/Utility/AFK/Version%202:%20Code%20Files/Regex-2.yag) into a second custom command.

- Trigger type: `Regex`
- Trigger: `\A` (or `.*`) so it can process the AFK and staff commands.
- Update the configuration for your server, especially the role and log-channel IDs.
- Run `-afkload {reason}` with a staff-authorized account to save the configuration to the database.

### 3. Add the leave-feed cleanup

Copy [LeaveFeed.yag](https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/main/Utility/AFK/Version%202:%20Code%20Files/LeaveFeed.yag) into **Notifications & Feed → General → User Leave Feed**. This deletes the AFK data for members who leave your server.

> **Note:** Regex-1 runs on messages throughout the server. I recommend enabling **Redirect errors to selected channel** or disabling **Output errors as command response** for both custom commands. Make sure YAGPDB has the permissions needed to read messages, send messages, add reactions, and edit nicknames if you enable those features.

---

## Support

- For help with my code, contact me in my testing Discord server [Qwerty](https://discord.com/invite/2gjARJxh9V).
- For help with YAGPDB.xyz, contact the official [YAGPDB Community & Support](https://discord.com/invite/Yagpdb) server.
