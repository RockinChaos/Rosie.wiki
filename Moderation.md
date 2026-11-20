Rosie's optional **honeypot** is a clearly marked channel where members should never post. It can help stop spam from compromised accounts or regular accounts used for automated spam.

**Any message from a non-exempt member in the enabled trap triggers its selected action.** Rosie does not decide whether that message looks like spam. Explain the channel clearly to your members.

## Set it up

1. Create a text channel such as `#do-not-post`.
2. Open **/setup > Moderation > Honeypot**.
3. In **General**, select the trap channel, a private **Log Channel**, and any **Exempt Roles**.
4. Enable **Honeypot** and keep **Test Mode (Logs Only)** on while checking the setup.
5. Choose the action you want to use after testing.
6. Customize **Message**, preview the warning, then save with the **green checkmark button**.

Owners, administrators, all Discord bot accounts, and exempt roles are ignored. An administrator posting in the trap will not test enforcement. For a test, use a willing non-exempt member while **Test Mode** is on.

Messages in threads under the trap channel can also trigger it.

## Choose an action

| Action | What happens |
| --- | --- |
| **Kick** | Remove the member from the server. Optional message cleanup applies only to the honeypot's main channel. |
| **Softban (Recommended)** | Briefly ban, then unban the member so they can return. Optional cleanup removes their recent messages across the server. |
| **Permanent Ban** | Ban the member until staff unbans them. Optional cleanup removes their recent messages across the server. |

**Test Mode** records triggers in the chosen log channel without kicking, banning, deleting the member's messages, or applying rejoin timeouts.

Before turning Test Mode off, check **/setup > Config > Permissions > Honeypot**. Rosie needs the permissions for the selected action and a role above the affected member.

## Cleanup and return options

Open **Cleanup & Rejoin**. These settings use **minutes**.

| Setting | What it does |
| --- | --- |
| **Delete Previous Messages** | Choose how far back to clean up, from `0` to `10080` minutes (seven days). `0` disables cleanup. |
| **Rejoin Timeout** | For Kick or Softban, time out the member if they return. `0` disables it; maximum `40320` minutes (28 days). |
| **Reinvite Channel** | Choose where Rosie creates an invite to send by DM after Kick or Softban. It is valid for the recipient's account, expires after 24 hours, and can be used once. |
| **Reusable Reinvite Link** | Supply an existing invite to this server for the DM. This link takes priority over **Reinvite Channel** and keeps the limits it was created with. |

Kick cleanup does not clean other channels or child threads. Softban and Permanent Ban use server-wide cleanup for the selected period. To generate an invite, Rosie needs **View Channel** and **Create Invite** in the reinvite channel. Reinvite DMs can fail when the member blocks DMs.

Rejoin protection waits up to 28 days for a return. Once the member returns, the timeout has a fixed end time; leaving and returning again does not restart it.

## Warning appearance and counts

In **Message**, set the warning title, description, footer, and images. Use `%action%` to show the current selected action.

In **Display & Activity**, choose its color and optional daily warning replacement or daily channel-name changes. Enter one possible channel name per line. Daily warning replacement removes the previous warning before posting a new one.

The warning's count button shows this server's count for its selected action. Clicking it gives a private explanation and server/global totals. It does not reveal other servers' names or incident messages.

## Logs and disabling the trap

Incident logs can include the triggering message, member details, attachment details, and action result. If the author has used `/privacy` to opt out of message logging, the message text and attachment details are omitted. The moderation action and incident information remain. Keep the destination private and read the [Privacy Policy](https://github.com/RockinChaos/Rosie/wiki/Privacy-Policy).

To stop enforcement, reopen **General**, turn off **Enable Honeypot**, and save. Rosie tries to mark the old warning **Inactive Honeypot** when you disable or move the trap. To keep observing without enforcement, leave it enabled with **Test Mode** on instead.