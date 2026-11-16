# Using Setup

Run `/setup` in your server to configure Rosie. You need **Administrator**, and the menu is private to you.

## Where to find each feature

| Menu | What you will find |
| --- | --- |
| **Reactables > Tickets** | Ticket buttons, staff access, welcome messages, and closing options. |
| **Reactables > Roles** | Buttons that add or remove roles. |
| **Reactables > Panels** | Messages that hold ticket buttons, role buttons, or both. |
| **Reactables > Refresh** | The circular-arrow button to refresh missing or outdated panels. |
| **Triggers** | Automatic replies to phrases you choose. |
| **Stars** | Participation rewards, stardust requirements, and reward roles. |
| **Moderation > Honeypot** | A trap channel, its warning, moderation action, and rejoin options. |
| **Config > Settings** | General appearance, activity logs, cleanup, and adult content options. |
| **Config > Permissions** | Feature requirements and Rosie's access. |
| **Config > Reset** | Remove this server's saved Rosie data after confirmation. |

## Create or edit something

1. Open its category and choose **Create** or **Edit**. For an edit, select the item you want to change.
2. Use **Edit a section** to open a form.
3. Change its fields, then submit the form. This updates your draft.
4. Review the overview and preview the message if available.
5. Press the **green checkmark button** to save the complete draft.

Wait for **Settings Saved**. A form submission or preview does not save the complete setup by itself.

## What the controls mean

| Control | What it does |
| --- | --- |
| Eye button | Shows a private message preview. |
| Plus / minus preview buttons | Show the role-added and role-removed messages. |
| Green checkmark button | Saves the complete draft. For a panel, this also posts or updates its message. |
| Back arrow | Returns to the previous menu. |
| Cross button | Starts leaving a changed draft. Choose **Keep Editing** or **Discard**. |

Previews may show words such as `%user%` because there is no real recipient yet. See [Message Templates](https://github.com/RockinChaos/Rosie/wiki/Message-Templates).

## Selections and time values

Saved channel and role selections are normally already selected. Deselect one to remove it from the draft. If a form offers **Add to Existing**, **Remove Selected**, or **Replace All**, read the description first: **Replace All** also replaces saved choices that are not currently shown.

Most ticket timers and channel schedules use **seconds**. Honeypot cleanup and rejoin timeouts use **minutes**. Read the unit beside each field.

| Time | Seconds | Minutes |
| --- | --- | --- |
| 1 minute | 60 | 1 |
| 1 hour | 3600 | 60 |
| 1 day | 86400 | 1440 |

The field description explains whether `0` disables an option or makes it happen immediately.

## Expired sessions, deleting items, and reset

Drafts expire after **15 minutes without activity**. An update or restart can also end a session. Previously saved settings remain; reopen `/setup` to continue with a fresh draft.

**Delete** asks you to confirm the selected item. Deleting a panel also removes its posted message. **Config > Reset** clears the server's saved Rosie data and requires typed confirmation. Neither is a way to undo an edit or erase every previously delivered log or transcript.