Tickets give a member and your support staff a separate channel to discuss an issue. A ticket type can have its own button, staff roles, category, ticket embed message, and closing options.

## Open a ticket

1. Click a ticket button on your server's panel, or use `/ticket new` and choose an **issue** type.
2. Fill in the subject and reason. Your server may require both. If the form shows an **Attachment** field, you can upload one file.
3. Submit the form and follow the **View** link to your ticket.
4. Explain your issue and wait for the server's support staff.

Rosie posts the attachment with the welcome message in the ticket. If Rosie says it could not post the file, upload it directly in the ticket.

If you have reached the open-ticket limit for that type, Rosie replies privately with links to tickets you can view. Continue in one of those tickets or ask staff for help.

The opener, explicitly added members, and configured staff roles receive ticket access. Server administrators can also see tickets. Inherited category permissions can grant access to other roles or members.

## Close a ticket

Use the ticket embed message's **Close Ticket** button or run `/ticket close` inside the ticket. Enter a closing reason if requested.

If **Require Lock Confirmation** is enabled, the ticket embed message's button is labeled **Lock** and shows an extra confirmation with **Unlock** and **Close**. Use **Unlock** to cancel that step or **Close** to continue.

If Rosie announces delayed deletion, a new member reply can cancel the scheduled closure. Other automatic closing options can still apply later.

Transcripts follow the server's delivery settings. Read [Transcripts](https://github.com/RockinChaos/Rosie/wiki/Transcripts) before closing if you need a copy of the conversation.

## Manage tickets as staff

See [Commands](https://github.com/RockinChaos/Rosie/wiki/Commands) for the full `/ticket-mod` list.

- **Add / remove:** give or block a member's ticket access. Administrator access is not revoked.
- **Rename:** make the channel name easier to recognize.
- **Type:** move the ticket to another issue type and use that type's staff roles and category. Resolve any pending lock, solution, or closure first.
- **Escalate:** move the ticket to its configured escalation category.
- **Merge:** choose another ticket to keep. Rosie gives eligible participants access there and posts the source conversation as a transcript. It does not repost the old conversation as individual messages.
- **Solution:** post a proposed answer. Participants can accept it to close the ticket or reply that they still need help.

Merging requires access to manage both tickets. Members whose source-ticket access was revoked are not added back just because they participated earlier.

## Configure a ticket type

Open **/setup > Reactables > Tickets**, then **Create** or **Edit**.

| Section | What to set |
| --- | --- |
| **Button** | Button label, emoji, button color, channel prefix, and ticket embed message color. |
| **Channels** | Ticket category, escalation category, transcript channel, and whether new tickets inherit category permissions. |
| **Authorized Roles** | Staff roles that should see and manage this type of ticket. |
| **Behavior** | Required reasons, opening attachments, transcript DMs, 48-hour inactivity closure, lock confirmation, mentions, queue order, ticket limits, and the next ticket number. |
| **Timers** | Empty-ticket, deletion, solution, lock, and transcript fallback timings. |
| **Message** | Ticket embed title, description, footer, and images. |

**Inherit Category Permissions** is on by default for new and existing ticket types. Rosie copies compatible category permission overrides when it opens a ticket. Turn this off to create future tickets using the access Rosie sets for the opener, the bot, and the authorized roles. Discord's **Administrator** access still applies.

Opening attachments are off by default. In **Behavior**, turn on **Allow Attachments** to offer one optional file, or turn on **Require an Attachment** to make the upload mandatory. These settings apply to panel buttons and `/ticket new`. Rosie needs **Attach Files** at the server level and in the new ticket channel.

Save with the **green checkmark button**. Add the button to a [panel](https://github.com/RockinChaos/Rosie/wiki/Panels) so members can use it.

For example, create `General Support` for your support team and `Report a Problem` for your moderation team. Give each type the appropriate staff roles and private log destination.

## Understand the timers

Ticket timers use **seconds**.

| Setting | What it means |
| --- | --- |
| **Empty Ticket Timeout** | Close an empty ticket after this delay. A file successfully posted from the opening form counts as content. `0` disables this timer. |
| **Deletion Delay** | Wait before deleting a ticket being closed. `0` skips the wait. |
| **Solution Response Window** | Allow time to respond to a proposed solution before automatic closure. `0` disables the automatic timer. |
| **Locked Ticket Timeout** | Close after a lock confirmation remains unanswered. `0` disables the timer. |
| **Transcript Fallback Duration** | Keep the ticket available with a transcript when a participant DM fails. Use `0` to disable it, or set at least `3600` seconds (one hour). |

The separate **Close Inactive Tickets After 48 Hours** option closes tickets with no new messages for 48 hours. Rosie also attempts to close a ticket when its opener leaves the server.

If a required transcript cannot be delivered, Rosie keeps the ticket available. Staff should fix the delivery problem and retry closing it. Automatic failures do not keep posting repeated closure attempts.