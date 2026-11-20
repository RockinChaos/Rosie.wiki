Type `/` in Discord and choose Rosie. Discord shows the choices for each command. Run `/help` to browse Rosie's commands and their usage details.

The options below are the fields Discord offers after you choose a command. Select members, channels, and issue types from Discord's suggestions.

## General commands

| Command | What it does | Who can use it |
| --- | --- | --- |
| `/help` | Browse commands and view help, website, support, and About controls. | Members; also available in DMs. |
| `/privacy` | Opt out of message logging across servers, or opt back in. | Members; also available in DMs. |
| `/report` | Report a server for abusing Rosie, with its ID and details. | Members; also available in DMs. |
| `/setup` | Configure Rosie through private menus. | Server administrators. |
| `/stars` | Show your stars and stardust in this server. | Members in a server. |

The About control in `/help` shows bot information and has an Updates link. Use `/privacy` for your message logging preference and `/report` for the [abuse report form](https://github.com/RockinChaos/Rosie/wiki/Reporting-Abuse).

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
| **Locate Tickets** | Member menu | Privately list tickets where you and the member both have direct ticket access and can still view the channel. |

Creating a ticket for someone else or using **Add Ticket** requires Administrator or an Authorized Role for the chosen ticket type.

## Create messages

These commands require **Moderate Members** in a server. They are also available in DMs with Rosie.

| Command | What the form accepts |
| --- | --- |
| `/create message` | A plain message and one optional upload in **File**. |
| `/create embed` | A title, description, footer, color, and one optional image upload in **Image**. |

Run the command in the channel where the message should appear. Add any upload in the form, then submit it to publish. Rosie needs **Attach Files** in the destination channel to post an upload. An embed with a description shows the image as a thumbnail. An embed without a description shows it as the main image.