# SelfRoles System
> This is a self role system, it uses Buttons, Select Menus & Modals for the setup of Self-Role Panel. On that, You can choose whether to use buttons or select menu too let users select a roles.
- [Jump To Installation](https://github.com/YourFriendSub/YAGPDB.xyz-CCs/tree/SelfRoles-System/SelfRoles%20System#installation) or Just Scroll Down.

## Features

- Create self-role panels with up to 25 roles
- Choose between a button based, or a select menu based panel
- Limit how many roles each member can hold from a panel
- Restrict panel access using allow or deny role lists
- Preview panels before sending
- Resave or delete existing panels (this needs basic `evalcc` knowledge)
- Ephemeral status messages show roles that were added, removed, or held

## Installation

### Needs
- Moderator-Role(s): The users, who will be able to use moderative commands

### Setup
- [Click Here](https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/SelfRoles-System/SelfRoles%20System/Code%20FIles%20%20/Command.yag) and copy the code.
  - Create a New Custom command and paste code in editor:
    - Trigger Type: `Command`
    - Trigger: `cselfrole`
  - Replace the `00000` in `"ModRoles" (cslice 00000)` with ID of your Moderator-Role(s). Every Role.ID you'll add here will be able to run setup commands.
    - [Server Owner can always use the management command, even if their role ID is not included in `ModRoles`.]
  - Anything else that you see there is just my way of giving you more flexibility of customizing the command.
    - All those IDs are for Custom-Emojis which you see in Setup and/or panel.
      - [*You can edit them if you don't like the emojis i used.*]
- [Click Here](https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/SelfRoles-System/SelfRoles%20System/Code%20FIles%20%20/Component1.yag) and copy the code.
  - Create a New Custom command and paste code in editor:
    - Trigger Type: `Message Component`
    - Trigger: `cselfrole_` [Must match the `"ID"` which is in above command.
 
- [Click Here](https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/SelfRoles-System/SelfRoles%20System/Code%20FIles%20%20/Component2.yag) and copy the code.
  - Create a New Custom command and paste code in editor:
    - Trigger Type: `Message Component`
    - Trigger: `cselfrole_` [Must match the `"ID"` which is in above command.

- [Click Here](https://github.com/YourFriendSub/YAGPDB.xyz-CCs/blob/SelfRoles-System/SelfRoles%20System/Code%20FIles%20%20/Modal.yag) and copy the code.
  - Create a New Custom command and paste code in editor:
    - Trigger Type: `Modal Submission`
    - Trigger: `cselfrole_` [Must match the `"ID"` which is in above command.

| File | Purpose |
| --- | --- |
| `Code FIles  /Command.yag` | Setup, Resave, and Delete command |
| `Code FIles  /Component1.yag` | Builder controls, panel sending, and style settings |
| `Code FIles  /Component2.yag` | Handles button/menu interactions and role changes |
| `Code FIles  /Modal.yag` | Saves label and maximum-role settings from the style modal |

**NOTE**: YAGPDB.xyz may need permission to view, mention, and manage roles. The bot role must be positioned above all roles it is expected to assign or remove.

## Usage
`-cselfrole setup`: Sends a SelfRole-Builder to set up a new SelfRole-Panel.
`-cselfrole resave <ID: Panel Message>`: Rebuilds an existing SelfRole-Panel by fetching the data again from database.
- **Let say,**
  - You deleted a role, but on the panel, it is looking like `@Deleted`. Which almost nobody likes.
  - You want to Change the `Mode` from 1 to N [max number of roles]. How many roles a user can hold at once.
  - Want to use Select-Menu instead of Buttons for the panel and vise versa? 
-  **So, without building the Panel from the start, you can just edit the database manually+carefully and remove that role, update the mode or change the Interaction Type and other things. After that, all you need to do is, run the command. It automatically builds the whole panel from the database again.**
`-cselfrole delete <ID: Panel Message>`:  Deletes both the database entry and the panel message.

## Building a Panel
The builder provides these controls:
- **Self Roles**: Select up to 25 role options.
- **Channel**: Choose where the finished panel should be sent.
- **Restrict Roles**: Select roles used by either allow or deny restrictions.
- **Style**: Set the panel label and maximum role limit.
- **Panel Type**: Switch between buttons and a select menu.
- **Restrict Type**: Switch between `Allow` and `Deny`.
- **Send**: Publish the panel and save it in YAGPDB's database.

## Panel Modes
The **Max Roles** value controls how many roles a member can hold from that panel:
- `Single`: A member may hold one role, Selecting another role replaces the current role.
  - In which grade you are currently? Out of given 8 grade roles.
- `Limited`: A member may hold a specific number of roles. Selecting more than configured roles sends a message to remove one of them first.
  - Which 3 games do you play the most? Out of given 25 games.
- `Multiple`: The maximum equals the number of roles in the panel. Selecting roles or removing roles, has no limitation.
  - If you want, select all. What pings do you want? Out of 7 notification roles.
The maximum is automatically adjusted so it cannot be less than 1 or greater than the number of selected roles.

## Restrictions
The restriction menu supports two modes:
- `Deny`: The panel cannot be used by members who hold any selected role.
- `Allow`: The panel can only be used by members who hold at least one selected role.

**NOTE**: an `Allow` restriction with no selected roles is rejected so it does not accidentally lock everyone out.

## Database Keys
The system stores settings using YAGPDB's database:

- `SelfRoleBuilder`: Stores the server configuration and active builder sessions
  - Uses `userID` as `.Guild.ID` by default, and uses `userID` as `.Message.ID` pf builder for Temporary Session. [It just copy-pastes the `.Guild.ID`'s data to `.Message.ID` database. I did it because i don't like filling the bot's database without any good reason]
- `SelfRolePanel`: Stores published panel settings, linked by panel message ID. You use this to use the `resave` command at it's fullest.

Builder sessions expire after 15 minutes. Existing published panels remain active until the panel message or database entry is deleted.

## Snippets
To see database as json:
```
{{/* Message ID of the panel you want to edit the database of. */}}
{{$PanelMID := PANEL_MESSAGE_ID}}

{{$S := (dbGet $PanelMID "SelfRolePanel").Value}}
```json
{{json $S true}}```
```

To Edit the database:
```
{{/* Message ID of the panel you want to edit the database of */}}
{{$PanelMID := PANEL_MESSAGE_ID}}
{{$S := (dbGet $PanelMID "SelfRolePanel").Value}}

{{/* To Edit Label */}}
{{$S.Set "Label" "Solid Colors" }}

{{/* To Edit Mode */}}
{{$S.Set "Mode" 6}}

{{/* To Edit Interaction Type: "Select Menu" or "Buttons" */}}
{{$S.Set "Type" "Select Menu"}}

{{/* To Edit Available Roles */}}
{{$S.Set "Roles" (cslice "00000" "00000" "0000" "0000" "0000" "00000") }}

{{/* To Edit Restrict Roles and type: "Allow" or "Deny" */}}
{{$S.Set "RestrictRoles" (sdict
  "Roles" (cslice "00000")
  "Type" "Deny" )
}}

{{/* To set the edited values back to database */}}
{{dbSet $PanelMID "SelfRolePanel" $S}}
```

**NOTE**: When editing the Database manually, be sure to to be precise. else, Your that panel will start giving errors.

What do you mean you set the `label` to an empty string because the person you care about the most haven't given you any nickname?

What do you mean you set the `mode` to to 100 because that's what is your place in the social zone of the person you care the most?

What do you mean you set the `Type` to Pizza because that's what you both never had together?

What do you mean you set the `Roles` to an empty cslice because the person you like the most doesn't even care about you?

What do you mean you set the `RestrictRoles`'s Roles as your roles with type as deny because you've already realized your worth?
