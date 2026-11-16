# Getting Started

**For server administrators.** You can set up Rosie entirely in Discord.

## 1. Add Rosie

1. [Invite Rosie](https://discord.com/oauth2/authorize?client_id=734376116810285078&permissions=1100854193232&scope=bot%20applications.commands).
2. Choose your server and review the permissions Discord asks you to allow.
3. Open a server channel and type `/help`.

If your server is missing from the invite list, ask its owner or someone who can add apps. If commands do not appear, see [Troubleshooting](https://github.com/RockinChaos/Rosie/wiki/Troubleshooting).

## 2. Prepare your support area

Create a channel such as `#support` where members can find the ticket panel. Create a category such as `Support Tickets` for the private ticket channels.

Choose a staff role, such as `Support Team`. If you want to keep closed ticket records, create a private channel such as `#ticket-logs` that only the right staff can read.

## 3. Create a ticket button

1. Run `/setup` and choose **Reactables > Tickets > Create**.
2. In **Button**, set a label such as `General Support` and a channel prefix such as `support`.
3. In **Channels**, choose your ticket category and, if wanted, your transcript channel.
4. In **Authorized Roles**, choose the staff who should see these tickets.
5. Review **Behavior**, **Timers**, and **Message**. Start with the options you need.
6. Use the eye button to preview the message, then the **green checkmark button** to save.

Creating a button saves its settings. Put it on a panel so members can click it.

## 4. Create the panel members will use

1. Return to **Reactables > Panels > Create**.
2. In **Panel Settings**, choose `#support` and select your new ticket button.
3. In **Message**, add a short explanation, such as `Need help? Choose a button below.`
4. Preview the message, then save with the **green checkmark button**.

Saving the panel posts it in the selected channel. Members can now click its button to open a ticket.

## 5. Check that it works

Click your ticket button, fill in the form, and follow the link to the new channel. Confirm that the intended staff can see it. Close the test ticket and check that transcripts go where you chose.

If something fails, open **/setup > Config > Permissions**, choose the relevant feature, and use **Refresh** after fixing its access.