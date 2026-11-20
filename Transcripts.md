A transcript is a readable record of a ticket conversation. Rosie sends it as an `.html` file in Discord when a ticket closes or merges and a delivery destination applies.

## Read a transcript

1. Find the HTML file attached to Rosie's closing or merge embed in Discord.
2. Download it and open it in a web browser.
3. Use **Search**, the **Light Theme / Dark Theme** button, or **Print** as needed.

Messages appear oldest first. If the conversation arrives in numbered parts, download each part to read the complete record. Search works within the file you have open.

## Where transcripts go

Administrators configure each ticket type under **/setup > Reactables > Tickets**.

| Setting or action | Destination |
| --- | --- |
| **Channels > Transcript Channel** | The configured server channel. |
| **Behavior > Send Transcripts to Opener** | DMs to the eligible opener and explicitly added human participants. |
| Participant DMs fail and fallback applies | A fallback copy attached to the closing embed in the ticket. |
| Merge tickets | The destination ticket, so the conversation can continue there. |

Participant DM recipients must still belong to the server and still have access to the ticket. Staff do not receive these DMs just because their roles give them access.

If no transcript channel is selected and participant DMs are disabled, ordinary tickets close without a transcript. If DMs are the only destination and nobody remains eligible, the ticket can also close without one. A merge still requires a transcript in the destination ticket.

## What is included

Rosie reads the ticket history it can access at the time of closing. This can include message text, replies, authors, times, embeds, reactions, and supported message details. The transcript also identifies the ticket and its participants.

**Original uploaded files are not saved in the transcript.** Rosie keeps their details, such as filenames and sizes, without original attachment downloads or previews. Save any files you need before the ticket closes.

A transcript cannot recover messages already deleted from Discord. It records the available message text when generated, rather than a complete history of every edit.

## Message logging preference

Run `/privacy` to **Opt out** or **Opt in**. Your choice applies across all servers using Rosie and survives leaving a server.

This preference does not remove the messages from Discord or erase transcripts already delivered. Ticket details, closing reasons, other participants' names and IDs, and content deliberately submitted through ticket forms can still appear. It does not change who receives a transcript. See the [Privacy Policy](https://github.com/RockinChaos/Rosie/wiki/Privacy-Policy) for the other records Rosie keeps.

## If delivery fails

When an eligible participant cannot receive a DM, **Transcript Fallback Duration** controls how long Rosie keeps the ticket available with a fallback copy. Use `0` to disable it or set at least `3600` seconds (one hour). Collect any fallback file while the channel is available.

If a configured transcript channel is missing, access is blocked, or required file delivery fails, Rosie keeps the ticket available. Staff should check **/setup > Config > Permissions > Transcripts & Ticket Logs**, fix the destination, and retry closing.

## Keep private conversations private

Anyone who can read a transcript's destination or has downloaded a copy can read and share it. A transcript channel or merged ticket may have different access from the original ticket.

Deleting the ticket does not delete files already delivered to logs or DMs. Opening a transcript can load remote avatars and other images. See the [Privacy Policy](https://github.com/RockinChaos/Rosie/wiki/Privacy-Policy) for details and deletion requests.