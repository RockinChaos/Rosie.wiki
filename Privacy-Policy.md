**Last updated: November 19th 2026**

Rosie is a Discord bot maintained by RockinChaos. "We," "us," and "our" mean Rosie's operator, RockinChaos. This policy explains what information Rosie uses, keeps, and shares while providing its features.

This policy covers the Rosie service we operate. Server administrators choose which features to enable and who can read their channels and logs.

## Information Rosie Uses

Rosie receives information from Discord and from commands, forms, buttons, and messages. Its access depends on Discord permissions and enabled features.

- **Account and server details:** Discord user, server, channel, role, and message IDs; usernames and display names; avatar and server icon links; membership; and roles and permissions. Rosie may temporarily hold member details even when someone has not used a command.
- **Settings and submitted content:** Server settings, buttons, panels, message templates, trigger phrases and responses, selected roles and channels, and content entered into commands or forms. Ticket subjects, descriptions, closing reasons, selected message text, and solution replies can appear in ticket messages and transcripts. Rosie downloads files submitted through ticket and message creation forms to repost them in the ticket or where you ran `/create`.
- **Personal preferences and abuse reports:** Your user ID and global message logging preference; server reports with the reporting user ID, reported server ID, submitted details, time, and review status; and server blacklist records with the server ID, reason, action time, and acting owner ID.
- **Ticket records:** The ticket channel, its type and number, opener, explicitly added participants, and information needed for closing, transcript delivery, and scheduled actions.
- **Stars and triggers:** Member IDs, stardust progress, earned stars, reward settings, and trigger use counts. Rosie reads messages to match enabled triggers and award participation rewards.
- **Honeypot records:** Trap settings, warning messages, action counts, and user IDs and times needed for rejoin protection or unfinished softban recovery. Triggering messages are read to carry out the selected action and produce optional incident logs.
- **Operational records:** Diagnostic logs and records used to avoid repeated automatic actions. Logs can include server names and IDs, relevant user or channel IDs, command or interaction names, timings, errors, and information included in error details.

Rosie does not receive your Discord password, account email address, payment information, IP address, or device details through ordinary bot access. Information you choose to put into a message or support request can still be processed. Do not submit passwords, access tokens, payment details, or other sensitive information.

## How Information Is Used

Rosie uses information to respond to interactions, remember settings, manage tickets and roles, match triggers, award stars, provide configured logs and transcripts, run scheduled actions, check access, and investigate failures.

Rosie does not sell Discord data, use it for advertising, or use message content to train AI models.

### Activity Logs

When administrators enable them, activity logs can record member joins and departures, commands and their supplied options, and new star awards. Role-button logs can record role additions and removals. These are posted to the destinations chosen for those features.

Other features can still process messages and produce their own records, such as ticket transcripts, trigger replies, and honeypot incident logs.

### Honeypot Moderation

An enabled honeypot can kick, softban, or permanently ban a member who posts in its trap channel, with optional message cleanup for up to seven days. Test Mode records triggers without enforcement.

Optional incident logs can copy the triggering text, account and member details, attachment details, and action result into the chosen Discord log channel. When the author has opted out of message logging, Rosie omits the message text and attachment details while retaining the incident and action information. The honeypot does not keep a separate general message-text history on Rosie's host.

Optional reinvite DMs contain an explanation and a server invite. Rosie can send a saved invite link chosen by the server administrator or ask Discord to create a single-use invite for the recipient's account that expires after 24 hours. The public warning's count button gives a private explanation and server/global totals, without revealing other servers' identities or incident contents.

## Ticket Transcripts

When delivery applies to a closing or merged ticket, Rosie reads the ticket history available to it and creates an HTML transcript. This can include:

- Message text, authors, IDs, timestamps, replies, and edit timestamps.
- Embeds, button labels, reactions, stickers, polls, and other supported message details.
- Server and channel details, the closing reason, opener, added participants, and staff or other members with access when the transcript is created.
- Attachment details, such as filenames, sizes, file types, dimensions, descriptions, and other available details.

**Rosie does not download or archive the original attachment files as part of transcript creation.** Their details appear without original-file download buttons or previews. Avatars, icons, emojis, stickers, and supported external media may still use remotely hosted images.

The current transcript system creates files temporarily and uploads them directly to Discord. It does not save a transcript archive on Rosie's host or publish new transcripts on a Rosie website.

Transcripts may go to:

- The server's configured transcript channel.
- The destination ticket during a merge.
- DMs to the eligible opener and explicitly added participants, when participant delivery is enabled. Recipients must still be server members and have ticket access when delivery is checked.
- The source ticket as a fallback if enabled participant delivery fails.

Staff do not receive participant DMs solely because their roles give them ticket access. They may still read a server log channel or fallback message.

Ordinary tickets can close without a transcript when there is no configured log destination and participant delivery is disabled, or when DMs are the only destination, and nobody remains eligible. A merge still requires delivery to its destination ticket.

Transcript destinations can have different access from the original ticket. Anyone who can read the destination or has downloaded a copy can read or share it. Deleting the ticket does not delete delivered copies. These statements describe current transcript creation, not the deletion of copies created by older versions.

## Message Logging Preference and Abuse Reports

Use `/privacy` to opt out or opt back in. This personal preference applies across servers to new ticket transcripts, reply previews, message-based ticket context, and honeypot incident logs.

The preference does not stop Rosie from processing messages to run its features, change moderation actions, erase messages from Discord, or remove previously delivered copies. Ticket and participant information, closing reasons, content deliberately submitted through forms, and other activity records can still be kept. It does not change transcript recipient eligibility.

Use `/report` to report a server for abusing Rosie. Rosie saves your account ID, the server ID, your details, the submission time, and review status for the bot owner to investigate and act on. Reports are reviewed through owner-only controls, are not sent to the reported server by this feature, and do not automatically blacklist a server. Avoid including unnecessary personal information.

## Storage and Retention

Rosie keeps settings, ticket records, star progress, trigger counts, and moderation records. Temporary information and unsaved setup drafts are held while Rosie is running.

There is no single automatic expiry period for all saved records. The current cleanup behavior includes:

- Ticket records are removed after successful channel deletion or when Rosie handles the channel-deletion event.
- When Rosie handles removal from a server, it clears that server's active saved bot records. Blacklisting also clears its server settings and ticket records. Global message logging preferences, abuse reports, and blacklist records are kept separately and survive server removal or reset.
- Opting back in removes your saved opt-out preference. Reviewing a report changes its status without deleting its contents. Reports and blacklist records have no automatic expiry. The owner can remove a blacklist, which does not restore deleted server settings.
- Leaving a server does not automatically erase every record associated with your user ID, including star records.
- Honeypot rejoin protection waits up to 28 days for a return. After a return, its fixed timeout deadline can remain for up to 28 further days. Disabling protection clears its pending bot records. Unfinished softban recovery records remain until resolved, or the server's data is reset or removed.
- Diagnostic logs rotate daily and by size. By default, Rosie retains 30 archived log files plus the active log. The operator can change this file count. It is not a guaranteed number of days, and failed cleanup can leave files longer.

Cleanup depends on Rosie receiving events and successfully saving changes. Resetting settings or removing the bot does not by itself erase delivered Discord logs, transcript copies, backups, or archives made by older versions. Discord messages and files do not have a universal bot-enforced expiry period.

We handle verified deletion requests for records and copies within our control as described below. Contact us if your request concerns a backup or an older transcript.

## Who Can Access Information

Discord receives the information needed to perform bot actions and deliver messages and files. Within a server, access follows channel permissions and destinations chosen by administrators. Staff, ticket participants, and transcript recipients can receive information as explained above.

Rosie's operator can access its saved records and diagnostic logs. Hosting providers may have access as part of providing infrastructure. Bot messages and transcript files are not end-to-end encrypted. We may disclose information when required by applicable law.

## External Services

Discord handles accounts, messages, and uploaded files under the [Discord Privacy Policy](https://discord.com/privacy).

When bot-listing integrations are configured, Rosie sends its bot identifier and aggregate server, cached-user, and connection counts to top.gg, discord.bots.gg, and Discord Bot List. These statistics do not include individual user or server IDs, message content, or transcripts.

Opening a transcript can load remote avatars, icons, emojis, or media from their hosts. Those hosts may receive your IP address and browser request information.

The public wiki is hosted by GitHub, whose handling of visitor information is covered by the [GitHub General Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement). Rosie does not add advertising trackers or analytics scripts to these Markdown pages or its generated transcripts. Linked services have their own privacy practices.

## Your Choices and Deletion Requests

You can change your message logging preference with `/privacy` at any time.

Administrators can use `/setup` to change available logs, transcript destinations, triggers, rewards, moderation, and other features. They should limit access to private records and explain their server's practices to members.

For a server's logs or transcript copies, contact its administrators. For access, correction, or deletion of information held by Rosie's operator, join the Rosie [support server](https://discord.gg/D5FnJ7C) and ask to contact **RockinChaos privately**.

Include your Discord user ID, relevant server ID, and the type of information involved. We may ask you to verify that the request concerns your account or a server you administer. Do not post private ticket content or credentials publicly.

We handle verified requests in accordance with Discord's requirements and applicable law, including deletion when required, unless applicable law requires continued retention. We cannot erase copies independently kept by server staff, recipients, or other platforms, but can explain whom to contact. Depending on your location, you may have additional privacy rights, including the right to complain to your local data protection authority.

## Changes and Contact

We publish policy updates on this page and update its date. For privacy questions or requests, contact RockinChaos through the Rosie [support server](https://discord.gg/D5FnJ7C).