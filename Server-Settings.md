Open **/setup > Config > Settings** to change these options. Submit each form, then use the **green checkmark button** to save the complete draft.

## General Settings

Choose Rosie's general message color and whether NSFW commands are enabled. Individual ticket, panel, trigger, and reward messages can have their own colors.

For activity logs, choose an **Activity Log Channel** and the events to record:

| Option | What appears in the log |
| --- | --- |
| **Member Joins and Departures** | Members joining or leaving the server. This does not track their online status. |
| **Slash Commands** | Recorded command activity, including supplied command options. |
| **Star Awards** | New star awards after logging is enabled. |

Ticket transcripts and role-button activity logs have separate destinations in their own setup pages. Choosing an activity channel does not set the ticket transcript channel.

## Purge Settings

Purge means automatically cleaning up old messages in selected channels.

1. Choose the **Purge Channels**.
2. Set **Message Lifetime (Seconds)** to how old a message should be before it can be removed. The minimum is `10` seconds.
3. Optionally enable **Show Public Purge Warning** to tell members that ordinary messages will be cleaned up.
4. Submit and save.

For example, `86400` makes messages eligible after one day. Cleanup happens during a later check, so the warning's time is not a promise of deletion at that exact second.

Pinned messages and registered Rosie panels are kept. Cleanup checks up to 50 recent messages at a time, so it is not a tool for clearing a channel's entire history; older messages outside that group may remain.

To stop cleanup in a channel, deselect it and save. A blank lifetime keeps existing values. Entering a number applies it to the selected channels; newly selected channels need a value.

## Scheduled NSFW Images (18+)

This optional feature posts random adult images or GIFs in selected **age-restricted channels**.

1. Choose the **Posting Channels**.
2. Set **Posting Interval (Seconds)**. The minimum is `60` seconds.
3. Submit and save.

For example, `3600` requests a post about once an hour. Availability and delivery can affect when a post appears.

**Automatic posting is separate from NSFW commands.** Turning off **Enable NSFW Commands** does not stop existing image schedules. To stop automatic posts, deselect their posting channels and save.

Only use this feature in clearly marked adult channels for members aged 18 or older, following Discord's rules.

## Permissions and reset

Return to **Config > Permissions** to check what each feature needs and Rosie's current access.

**Config > Reset** removes this server's saved Rosie data after typed confirmation. It is not needed to fix an individual setting and does not delete any existing Discord logs, DM, or downloaded transcripts.