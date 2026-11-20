Rosie needs access to the places where you want it to work. A permission allowed on its server role can still be blocked in an individual channel.

## Check Rosie's access

1. Run `/setup` as an administrator.
2. Choose **Config > Permissions**.
3. Select the feature you want to check.
4. Inspect a channel if needed and read the missing-permission details.
5. Fix the relevant role or channel permissions, then press **Refresh**.

This page checks access; it does not change permissions for you. It cannot guarantee that someone accepts DMs or that every future moderation target can be managed.

## Common requirements

| Feature | Permissions or access to check |
| --- | --- |
| Messages, panels, and automatic replies | View Channel, Send Messages, and Embed Links in the destination. |
| Tickets | Manage Channels and permission to set ticket access in the ticket categories and channels. Opening form uploads also need Attach Files at the server level and in the new ticket channel. |
| Reading ticket history | View Channel and Read Message History in the ticket. |
| Sending transcripts | Send Messages, Embed Links, and Attach Files in the transcript or fallback channel. |
| Role buttons and star rewards | Manage Roles, with Rosie's role above each role it will assign. Choose roles without Administrator. |
| Channel cleanup | Manage Messages, View Channel, and Read Message History in the selected channel. |
| Honeypot actions | Kick Members for Kick; Ban Members for Softban or Permanent Ban. Rosie must be above the member it acts on. |
| Honeypot extras | Moderate Members for rejoin timeouts, View Channel and Create Invite for generated reinvites, and Manage Channels for channel-name rotation. |

Use the Discord Permissions page for the complete checks for your configured features and destinations.

## Put Rosie's role in the right place

In Discord's **Server Settings > Roles**, move Rosie's role above the roles it should give, remove, or moderate. It cannot manage `@everyone` or roles controlled by Discord or another integration.

Administrator does not override role order. Channel permissions and role order are separate checks.

## Member and staff access

- Members need access to the channel and permission to use application commands.
- Configuring Rosie requires **Administrator**.
- Staff ticket commands require **Moderate Members** or a configured **Authorized Role** for that ticket. Discord may also restrict command access.
- Publishing with `/create` in a server requires **Moderate Members**.
- Server administrators can see private ticket channels through their Administrator permission.

Keep transcript and activity log channels private to the people who need them. Log destinations can have different access from the original ticket.