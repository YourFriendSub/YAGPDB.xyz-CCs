# AFK System
> This is an AFK system I wrote from scratch. It includes features inspired by several bots and addresses features missing from the AFK command in YAGPDB.xyz's custom-command repository.

- [Jump to Version 1](#version-1)
- [Jump to Version 2](#version-2)
- [Jump to Installation](#installation)
- [Jump to Demo](#demo)

---

> [!IMPORTANT]
> This README.md was text was written by Copilot. For any confusion, please join my discord server. [Code was written was me, The Sub].

# Version 1

Version 1 is the standalone AFK command. Its settings are configured directly inside the command file.

## Features

- ✅ Feature 1 - You can add a duration for how long you're going to be AFK.
- ✅ Feature 2 - It shows how long you have been AFK and, if a duration was supplied, how much time remains.
  - [Click here](#demo) to jump to demo images.
- ✅ Feature 3 - The command includes variables for customization.
  - `{{$Command := "-afk"}}`: Choose the AFK trigger.
  - `{{$RemoveOnM := true}}`: Remove AFK automatically when a member sends a message.
    - `true`: AFK is removed on any message, including images and stickers.
    - `false`: AFK is removed only when the member uses the configured AFK command.
  - `{{$ByeR := "👋"}}`: React to the AFK set/update message.
  - `{{$ByeM := true}}`: Reply to the AFK set/update message.
  - `{{$NickAFK := "[AFK] "}}`: Add a prefix to the member nickname while AFK.
  - `{{$WelcomeR := "🙌"}}`: React when the AFK state is removed.
  - `{{$WelcomeM := true}}`: Reply when the AFK state is removed.
  - `{{$Separator := "&&& "}}`: Separate the AFK reason from the duration.

> **Note:** If no reason or duration is supplied, the `No AFK Message.` text is used as the AFK reason.

### Version 1 configuration

The following settings are available under `{{/* Configuration */}}` in `Command.yag`:

| Variable | Purpose |
| --- | --- |
| `{{$Command}}` | Sets the AFK command and trigger. |
| `{{$RemoveOnM}}` | Enables or disables automatic removal on the member's next message. |
| `{{$ByeR}}` | Sets the reaction used when AFK is set or updated. |
| `{{$ByeM}}` | Enables or disables the set/update reply. |
| `{{$NickAFK}}` | Sets the nickname prefix used while AFK. |
| `{{$WelcomeR}}` | Sets the reaction used when AFK is removed. |
| `{{$WelcomeM}}` | Enables or disables the removal reply. |
| `{{$Separator}}` | Separates the reason and duration. |

---

# Version 2

Version 2 keeps the core AFK behavior and expands it with database-based configuration, safety controls, staff commands, and moderation logging.

## Features

- ✅ Set or update AFK with a reason and optional duration.
  - Example: `-afk Out for lunch &&& 2h`
- ✅ Show elapsed AFK time and remaining duration.
- ✅ Detect AFK users when mentioned or when replying to their messages.
- ✅ Support multiple mentioned or replied-to AFK users in one response.
- ✅ Set an AFK nickname prefix or suffix.
- ✅ React or reply when AFK is set, updated, or removed.
- ✅ Support AFK reasons with line breaks and message attachments.
- ✅ Remove AFK on any message or only when the member uses the AFK command.
- ✅ Restrict usage with configured role allow/deny lists and a restricted role.
- ✅ Include staff commands for listing, clearing, toggling, loading, and resetting AFK statuses.
- ✅ Log administrative AFK actions to a configured moderation channel.
- ✅ Delete AFK data automatically when a member leaves the server.

## Version 2 commands

The default prefix is `-`. It can be changed in `Regex-2.yag`.

| Command | Purpose |
| --- | --- |
| `-afk {reason} [&&& {duration}]` | Set or update AFK. |
| `-afk` | Remove AFK manually. |
| `-afkhelp` | Display help information. |
| `-afkguildconfig` | Display the saved guild configuration. |
| `-afklist` | List AFK members. Staff only. |
| `-afkload {reason}` | Save the configuration to the database. Staff only. |
| `-afkreset {reason}` | Clear every stored AFK status. Staff only. |
| `-afkclear @user {reason}` | Clear a member's AFK status. Staff only. |
| `-afktoggle @user {reason}` | Toggle the configured restricted role. Staff only. |

Staff commands that change data require a reason when `RequireReason` is enabled. Staff access is granted to members with Administrator or Manage Server permissions, or by configured staff role IDs.

## Version 2 configuration

Version 2 stores configuration in the database. Settings are defined inside `$C` near the top of `Regex-2.yag`.

- `Command`: prefix, command name, separator, nickname settings, upload support, and remove-on-message behavior.
- `Safety`: staff roles, allow/deny role list, restricted role, reason requirement, and moderation log channel.
- `Use`: reactions, replies, and delayed deletion of response messages.
- `Message`: blocked-user messages and the default AFK reason.

**Important:** Replace the example role IDs and log-channel ID in `Regex-2.yag` with IDs from your own server before loading the configuration.

---

# Demo

**Note:** These demos show the default or fully enabled configuration. Individual reactions, replies, nicknames, and durations vary with the selected settings.

<details>
<summary>1</summary>
<img src="https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/main/Assets/Assets/Commands/AFK/Command_AFK_1.jpg" alt="1" width="400">
</details>

<details>
<summary>2</summary>
<img src="https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/main/Assets/Assets/Commands/AFK/Command_AFK_2.jpg" alt="2" width="400">
</details>

<details>
<summary>3</summary>
<img src="https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/main/Assets/Assets/Commands/AFK/Command_AFK_3.jpg" alt="3" width="400">
</details>

<details>
<summary>4</summary>
<img src="https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/main/Assets/Assets/Commands/AFK/Command_AFK_4.jpg" alt="4" width="400">
</details>

<details>
<summary>5</summary>
<img src="https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/main/Assets/Assets/Commands/AFK/Command_AFK_5.jpg" alt="5" width="400">
</details>

---

# Installation

## Version 1

### 1. Add the main command

Copy [Command.yag](https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/main/Utility/AFK/Version%201:%20Code%20Files/Command.yag) into a YAGPDB custom command.

- Trigger type: `Regex`
- Trigger: `\A` or `.*`, so the command runs on every possible server message.
- Configure the variables under `{{/* Configuration */}}`.
- Set `NickAFK` to an empty string if you do not want nicknames changed.

### 2. Add the leave-feed cleanup

Copy [LeaveFeed.yag](https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/main/Utility/AFK/Version%201:%20Code%20Files/LeaveFeed.yag) into **Notifications & Feed → General → User Leave Feed**.

This deletes an AFK entry when a server member leaves.

## Version 2

### 1. Add the message handler

Copy [Regex-1.yag](https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/main/Utility/AFK/Version%202:%20Code%20Files/Regex-1.yag) into a custom command.

- Trigger type: `Regex`
- Trigger: `\A` or `.*`
- This command handles AFK removal/update checks and detects mentioned or replied-to AFK members.

### 2. Add the commands and configuration

Copy [Regex-2.yag](https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/main/Utility/AFK/Version%202:%20Code%20Files/Regex-2.yag) into a second custom command.

- Trigger type: `Regex`
- Trigger: `\A` or `.*`
- Replace the example role IDs and log-channel ID in `$C`.
- Run `-afkload {reason}` with a staff-authorized account to save the configuration.

### 3. Add the leave-feed cleanup

Copy [LeaveFeed.yag](https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/main/Utility/AFK/Version%202:%20Code%20Files/LeaveFeed.yag) into **Notifications & Feed → General → User Leave Feed**.

### YAGPDB recommendations

- Enable **Redirect errors to selected channel** or disable **Output errors as command response**, because these commands run on many messages.
- Ensure YAGPDB has permission to read and send messages and add reactions.
- Enable nickname-edit permissions only if nickname changes are enabled.
- Review all role IDs and log-channel IDs before using the Version 2 configuration.

---

# Support

- For assistance with my code, contact me in my testing Discord server [Qwerty](https://discord.com/invite/2gjARJxh9V).
- For assistance with YAGPDB.xyz, contact their official [YAGPDB Community & Support](https://discord.com/invite/Yagpdb) server.
