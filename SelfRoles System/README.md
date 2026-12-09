# SelfRoles System

> [!IMPORTANT]
> This README.md text was written by Copilot. For any confusion, please join my discord server. [Code was written was me, The Sub].

A YAGPDB custom command system for creating and managing Discord role-selection panels. Moderators can build a panel visually, then members can select roles using buttons or a select menu.

## Features

- Create self-role panels with up to 25 roles
- Choose between a button-based panel or a select menu
- Limit how many roles each member can hold from a panel
- Restrict panel access using allow or deny role lists
- Preview panels before sending
- Resave or delete existing panels
- Ephemeral status messages show roles that were added, removed, or held

## Files

| File | Purpose |
| --- | --- |
| `Code FIles  /Command.yag` | Main setup, resave, and delete command |
| `Code FIles  /Component1.yag` | Builder controls, panel sending, and style settings |
| `Code FIles  /Component2.yag` | Handles button/menu interactions and role changes |
| `Code FIles  /Modal.yag` | Saves label and maximum-role settings from the style modal |

## Setup

In `Command.yag`, add the role IDs that should be allowed to manage the self-role system to `ModRoles`:

```go
"ModRoles" (cslice 1517437185236799498)
```

You may add multiple IDs to the slice:

```go
"ModRoles" (cslice
    123456789012345678
    234567890123456789
)
```

The server owner can always use the management command, even if their role ID is not included in `ModRoles`.

## Installation

Install the `.yag` files as YAGPDB custom commands:

1. Create a custom command from `Command.yag` and configure it with the prefix you want to use.
2. Create component commands for `Component1.yag`, `Component2.yag`, and `Modal.yag`.
3. Enable component interactions, messages, and required role-management permissions according to your YAGPDB setup.
4. Ensure YAGPDB's role can manage every role that will appear in a panel.

> YAGPDB may need permission to view, mention, and manage roles. The bot role must be positioned above all roles it is expected to assign or remove.

## Usage

Run the setup command without a subcommand to display the available commands:

```text
-selfroles
```

Create a new panel:

```text
-selfroles setup
```

This opens the `SelfRoleBuilder`, which expires after 15 minutes. Builder interactions are restricted to the moderator who started the session.

Delete or resave a panel using its panel message ID:

```text
-selfroles delete <panel-message-id>
-selfroles resave <panel-message-id>
```

## Building a Panel

The builder provides these controls:

- **Self Roles**: Select up to 25 role options.
- **Channel**: Choose where the finished panel should be sent.
- **Restrict Roles**: Select roles used by either allow or deny restrictions.
- **Style**: Set the panel label and maximum role limit.
- **Panel Type**: Switch between buttons and a select menu.
- **Restrict Type**: Switch between `Allow` and `Deny`.
- **Send**: Publish the panel and save it in YAGPDB's database.

Before sending, a panel requires:

- A label
- At least one self role
- A destination channel

## Panel Modes

The **Max Roles** value controls how many roles a member can hold from that panel:

- **Single**: A member may hold one role. Selecting another role replaces the current role.
- **Limited**: A member may hold a specific number of roles.
- **Multiple**: The maximum equals the number of roles in the panel.

The maximum is automatically adjusted so it cannot be less than 1 or greater than the number of selected roles.

## Restrictions

The restriction menu supports two modes:

### Deny

The panel cannot be used by members who hold any selected role.

### Allow

The panel can only be used by members who hold at least one selected role.

An allow restriction with no selected roles is rejected so it does not accidentally lock everyone out.

## Customization

`Command.yag` contains the system configuration in `$SRB`:

- `ModRoles`: Roles allowed to manage the system
- `ID`: Prefix used for custom IDs
- `Icons`: Discord custom emoji IDs used by the builder and panels
- `RoleIndex`: Up to 25 emoji IDs used to index role options

When changing the role emoji list, make sure the number of entries matches or exceeds the maximum number of self roles. If a role is removed or a role ID is no longer valid, recheck the corresponding icon configuration.

## Database Keys

The system stores settings using YAGPDB's database:

- `SelfRoleBuilder`: Stores the server configuration and active builder sessions
- `SelfRolePanel`: Stores published panel settings, linked by panel message ID

Builder sessions expire after 15 minutes. Existing published panels remain active until the panel message or database entry is deleted.
