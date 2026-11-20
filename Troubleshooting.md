Start with the message Rosie shows. It often names the missing permission or setting. Administrators can check **/setup > Config > Permissions**, then press **Refresh** after making a change.

## Commands do not appear

Confirm Rosie is in the server, try a channel you can access, and check Discord's command permissions. `/setup`, `/ticket`, `/ticket-mod`, and `/stars` need a server, rather than a DM.

`/setup` requires **Administrator**. Staff commands may be hidden by Discord's command permissions. Reopen Discord if its command list appears stale after an update.

Use the current names in [Commands](https://github.com/RockinChaos/Rosie/wiki/Commands).

## My setup changes did not save

Submitting a form updates a draft. Press the **green checkmark button** on the overview and wait for **Settings Saved**.

Drafts expire after 15 minutes without activity and can end during an update or restart. Your earlier saved settings remain. Reopen `/setup` and make the unsaved changes again.

## The panel is missing, or its buttons are outdated

Check the panel's selected channel and buttons in **/setup > Reactables > Panels > Edit**. Save any corrections, then use the circular-arrow **Refresh** control under **Reactables**.

If a button was deleted, replace it with an available one in the panel. Rosie needs permission to see the channel, send messages, and embed links.

## I cannot open a ticket

Choose a ticket type from the **issue** suggestions or use its panel button. Fill in the required fields, including **Attachment** if the ticket type requires one. If Rosie says the file is too large, reopen the form and choose a smaller file.

If Rosie says you already have open tickets, you have reached that type's open-ticket limit. If ticket creation fails, an administrator should check the selected ticket category and **Permissions > Tickets**.

## A ticket will not close

Use the close control or `/ticket close` inside that ticket. Check for a pending lock confirmation, proposed solution, or deletion delay.

If a required transcript failed, check the selected transcript destination and **Permissions > Transcripts & Ticket Logs**, fix the problem, and retry closing. Rosie keeps the ticket available when a required delivery fails.

## I did not receive a transcript DM

The server may have disabled participant delivery. You must also still belong to the server and have ticket access. Staff roles alone do not add you to participant DMs.

Check whether your Discord privacy settings allow DMs from Rosie. If a DM fails and the ticket type has an active fallback, look for the file attached to the closing embed in the ticket. You can also ask staff about the configured transcript channel.

If no transcript destination was configured, or no eligible recipient remained with no log destination, the ticket may have closed without a transcript. See [Transcripts](https://github.com/RockinChaos/Rosie/wiki/Transcripts).

## The transcript does not include my uploaded file

Transcripts keep filenames and other attachment details, without copies or download links for the original uploads. Save needed files before closing a ticket. A transcript also cannot recover a message already deleted from Discord.

## My transcript shows anonymous message placeholders

Check your **Message logging** preference with `/privacy`. Opted-out messages use a generic author and avatar with **Message logging opted out.** in place of the content. Attachments show only their type. Forwarded content can also be generalized if Rosie cannot identify its author. Opting back in applies to future transcript generation and does not change files already delivered.

## Rosie leaves immediately after being invited

The server may be blacklisted by Rosie's operator. A blacklist clears that server's saved Rosie settings and makes Rosie leave again if re-added. Contact the [support server](https://discord.gg/D5FnJ7C) if you believe the restriction is mistaken. Server administrators cannot remove an operator blacklist.

## A role button or star reward cannot assign a role

Check **Manage Roles** and move Rosie's role above the selected roles. Role buttons and star rewards block roles with **Administrator**. Roles controlled by Discord or an integration cannot be assigned by Rosie.

For an incomplete role-button result, check which changes succeeded before retrying. For an incomplete star reward, fix access and participate again so Rosie can retry it.

## A trigger is not replying

Check its saved matching phrases and selected locations. Matching ignores capitalization, but the phrase must be present in the message. Rosie does not reply to other bots or in an enabled honeypot channel.

Check **Permissions > Triggers**. If access and settings look correct, contact support.

## The honeypot did nothing

Check **Enable Honeypot**, its selected channel, **Test Mode**, and the saved action. Owners, administrators, bot accounts, and exempt roles are always skipped.

Test Mode logs triggers without enforcement. To check logs, use a willing non-exempt member while Test Mode is on. For live actions, check **Permissions > Honeypot** and Rosie's role position.

## Messages keep disappearing

For cleanup, review **Config > Settings > Purge Settings**. Messages become eligible at their configured age, then are removed during a later check. Pinned messages and registered panels remain.

## Still need help?

Ask your server's staff first for questions about its setup. For a Rosie problem, join the [support server](https://discord.gg/D5FnJ7C) and include:

- What you tried and what you expected.
- The command or button involved.
- Rosie's exact error message and whether it happens again.
- A screenshot with private conversation content hidden, if useful.

Do not post passwords, access tokens, or private ticket transcripts publicly. For personal data questions or deletion requests, follow the [Privacy Policy](https://github.com/RockinChaos/Rosie/wiki/Privacy-Policy).