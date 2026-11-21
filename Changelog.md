# Release: v2.0.0 (November 18th 2026)

### Commands that moved or changed

| Before v2.0.0 | In v2.0.0 |
| --- | --- |
| `/rosie help` or `/ticket help` | Run `/help` to browse commands. |
| `/rosie info` | Run `/help` and choose **About**. |
| `/rosie config` | Run `/setup` to configure Rosie. |
| `/ticket interactable` | Open **Reactables > Panels** in `/setup` to manage the messages that hold ticket buttons. |
| `/ticket add` | Run `/ticket-mod add` to give someone access. |
| `/ticket rename` | Run `/ticket-mod rename` to change the channel name. |
| `/ticket escalate` | Run `/ticket-mod escalate` to move the ticket to its escalation category. |
| Open a ticket with `/ticket new` | Choose the issue type in `/ticket new`, then fill out the form. |
| Open a ticket for someone else with `/ticket new` | Open their member or message menu and choose **Apps > Create Ticket**. |
| Enter a reason as an option in `/ticket close` | Run `/ticket close` inside the ticket and fill out the closing form. |

Staff ticket commands require Discord's **Moderate Members** permission or a staff role authorized for the ticket. Discord's command permissions also apply. [Command guide](https://github.com/RockinChaos/Rosie/wiki/Commands)

### Create multiple ticket types

Servers can now create multiple ticket types, each with its own button, welcome message, staff roles, and closing rules. For example, send General Support tickets to your support team and Report a Problem tickets to your moderators.

- Staff can switch an open ticket to another type, remove someone's access, or merge two tickets. They can also send an answer the member can accept to close the ticket or reply to if they still need help.
- Ticket types can allow or require one attachment when someone opens a ticket. Configure this in the ticket type's **Behavior** settings.
- Each ticket type can choose whether new channels inherit category permission overrides. Inheritance is on by default.
- Open a member's **Apps** menu and choose **Locate Tickets** to find shared tickets you can both still view. **Add Ticket** rechecks your access before adding someone. Open-ticket limit replies are private and link only to tickets you can view.
- Existing panels and supported ticket channels can carry over when the server upgrades. New ticket types allow up to three open tickets per member by default. Imported types keep their saved limits.

### Post multiple panels

A panel is a Discord message with ticket buttons, role buttons, or both. Servers can now post multiple panels and choose which buttons go on each one. For example, put ticket buttons in `#support` and role buttons in `#choose-roles`.

Create a panel under **Reactables > Panels** in `/setup`. [Panel guide](https://github.com/RockinChaos/Rosie/wiki/Panels)

### Ticket transcripts are now files in Discord

When the server has transcript delivery set up, Rosie attaches the conversation as an HTML file to its closing or merge embed. This replaces hosted transcript links. Download the file and open it in your browser to search the conversation, switch between light and dark themes, or print it. Long tickets may arrive in numbered parts.

The file can go to the server's transcript channel or arrive by DM, depending on the ticket settings. DMs can go to the opener and members added to the ticket who still have access. When a DM fails, Rosie can leave a copy in the ticket for an hour or longer. Set the fallback duration to `0` to disable the in-ticket copy. If required delivery fails, Rosie keeps the ticket available so staff can fix the problem and try again.

Save any uploads you need before the ticket closes. Transcripts include file details such as names and sizes. [Transcript guide](https://github.com/RockinChaos/Rosie/wiki/Transcripts)

### Preview server settings before saving

`/setup` opens private menus for server administrators. Pick roles and channels from lists and preview what members will see before you save. Open **Config > Permissions** to see which permissions Rosie needs and which ones it already has. [Setup guide](https://github.com/RockinChaos/Rosie/wiki/Using-Setup)

### New tools for your server

- Members can add or remove their own roles by clicking a role button. Role buttons and star rewards block roles with **Administrator**.
- Set Rosie to reply automatically when someone uses a phrase you choose in selected channels.
- Reward participation with stars and roles. Members can check their progress with `/stars`.
- Create a honeypot, a channel marked off-limits where posting can trigger a kick, softban, or permanent ban. Use Test Mode to log posts while setting it up. Administrators can choose a reusable invite link or a generated, single-use invite tied to the recipient. [Honeypot guide](https://github.com/RockinChaos/Rosie/wiki/Moderation)
- Write and post a plain or styled message with `/create message` or `/create embed`. Add an optional file or image in the form. Posting in a server requires **Moderate Members**.

### Terms of Service, privacy, and reporting

- Added Rosie's Terms of Service, which explain what members and server administrators agree to when they use the bot. Discord requires apps in its App Directory to provide their own terms. [Terms of Service](https://github.com/RockinChaos/Rosie/wiki/Terms-of-Service)
- Run `/privacy` to opt out of message logging across Rosie servers or opt back in. Opting out hides your message text in new transcripts, messages copied into tickets, and honeypot incident logs. [Privacy Policy](https://github.com/RockinChaos/Rosie/wiki/Privacy-Policy)
- Run `/report` to report a server for abusing Rosie. Enter the server ID and explain what happened. [Reporting abuse](https://github.com/RockinChaos/Rosie/wiki/Reporting-Abuse)

### Other changes

- Servers can log member joins and departures and star awards. Role logs show member and channel names and IDs.
- Rosie sends fewer repeat notices after errors or restarts.
- Rosie's built-in Discord notices and activity log embeds display developer credit.
- NSFW commands and features were removed.

---

# Release: v1.1.0 (July 27th 2022)

### Overview:
* Commands have been migrated to slash commands.
* Slash commands now have their own categories.
    * `/rosie`       - Rosie related commands--`rosie help`, `rosie info`, `rosie config`.
    * `/ticket`      - Ticket related commands--`ticket new`, `ticket add`, `ticket rename`, `ticket close`, `ticket escalate`, `ticket interactable`.
* Ticket logs are now fancy and easier to read, no longer using GIT.
* Ticket logs can now be directly downloaded for easy HTML viewing.
* Added [Privacy Policy](https://github.com/RockinChaos/Rosie/wiki/Privacy-Policy)
    * This is per Discord's Policy to be approved for (ticket logs).
* Various other bug fixes and optimizations.