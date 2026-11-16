# Commands

Type `/` in Discord and choose Rosie. Discord shows the choices for each command. Run `/help` to browse Rosie's commands and their usage details.

The options below are the fields Discord offers after you choose a command. Select members, channels, and issue types from Discord's suggestions.

## General commands

| Command | What it does | Who can use it |
| --- | --- | --- |
| `/help` | Browse commands and view help, website, support, and About controls. | Members; also available in DMs. |
| `/setup` | Configure Rosie through private menus. | Server administrators. |
| `/stars` | Show your stars and stardust in this server. | Members in a server. |

The About control in `/help` shows bot information and has an Updates link. Shutdown is an operator-only control, not a server setup command.

## Open and close tickets

| Command | Option | What it does |
| --- | --- | --- |
| `/ticket new` | `issue` (required) | Choose a configured ticket type, then fill in the opening form. |
| `/ticket close` | None | Open the closing form for the ticket channel you are in. |

For example, choose `/ticket new`, then select `General Support` in **issue**. You can also open a ticket using a server's panel button.

Ticket commands are used in a server. Use `/ticket close` inside the ticket you want to close. The server's settings determine whether a reason is required.

## Staff ticket commands

Use these **inside the ticket you want to manage**. You need **Moderate Members** (Discord's timeout permission) or an **Authorized Role** for that ticket. Discord's own command permissions must also allow you to use the command.

| Command | Required option | What it does |
| --- | --- | --- |
| `/ticket-mod type` | `issue` | Change the issue type, its staff access, and its ticket category. |
| `/ticket-mod add` | `member` | Give a member access to the ticket. |
| `/ticket-mod remove` | `member` | Remove a member's ticket access. Administrator access is not revoked. |
| `/ticket-mod rename` | `name` | Rename the ticket channel. |
| `/ticket-mod merge` | `channel` | Continue in another ticket and send this ticket's transcript there. |
| `/ticket-mod escalate` | None | Move the ticket to its configured escalation category. |
| `/ticket-mod solution` | None | Send a proposed solution with buttons to accept it or reply. |

For example, select `/ticket-mod add` and choose the member in **member**. For a merge, **channel** is the ticket you want to keep. You must be able to view and manage both tickets.

## Right-click shortcuts

Right-click a member or message and look under **Apps**. On mobile, open the item's menu to find the available app actions.

| Shortcut | Where to find it | What it does |
| --- | --- | --- |
| **Create Ticket** | Member or message menu | Choose a ticket type and create a ticket for that member or the message's author. Message-based creation includes the selected message's text. |
| **Add Ticket** | Member menu | Choose an available ticket to add that member to. |
| **Locate Tickets** | Member menu | List matching tickets where both you and the member have direct ticket access. |

Creating a ticket for someone else or using **Add Ticket** requires Administrator or an Authorized Role for the chosen ticket type. A shortcut in the menu doesn't guarantee you can complete the action.

## Create messages

These commands require **Moderate Members** in a server. They are also available in DMs with Rosie.

| Command | Optional attachment | What it does |
| --- | --- | --- |
| `/create message` | `file` | Open a form for a plain message and optionally include a file. |
| `/create embed` | `image` | Open a form for a styled message with a title, description, footer, and color. |

Run the command in the channel where the message should appear. Submitting the form sends the message there. With an image and description, the embed shows a thumbnail; an image without a description appears as its main image.

## Adult content commands (18+)

In servers, these commands require an **age-restricted channel** and enabled NSFW commands. Discord may also limit access. The NSFW section of `/help` is hidden outside eligible server channels, including in DMs.

| Commands | Options |
| --- | --- |
| `/hentai`, `/boobs`, `/cum`, `/thigh`, `/tentacles` | None. Request media in the named category. |
| `/kitsune`, `/neko`, `/yuri`, `/pussy` | None. Request media in the named category. |
| `/fuck` | `user` (required). Select the target of the adult action message. |

Administrators can control these commands in **/setup > Config > Settings > General Settings**. Automatic adult image schedules have their own settings. See [Server Settings](https://github.com/RockinChaos/Rosie/wiki/Server-Settings).