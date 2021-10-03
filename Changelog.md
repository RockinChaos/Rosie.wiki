Rosie Wiki
---

<p align="center">
Rosie-v1.0.7
</p>
<p align="center">
**10/02/2021**
</p>

## Changelog

**Overview:**
* Reactions have been changed to clickable buttons.
* Transcripts are now viewable via a clickable link instead of a hard to see blue text.
* Lots of bug and stability fixes.
* Any references to reaction have now been renamed to interact.
  * `reaction_ticket` command is now called `interact_ticket`
* Added the `-escalate` command.
  * You can now escalate tickets to be visually different or specify a category to move them to.
  * `-value escalate_category` will allow you to specify the new location of escalated tickets.
* Both `ticket_category` and `esclate_category` now accept the "long id" version of the category viewable when developer mode is enabled on discord.
  * You can simply right-click on the category and click copy id and use that when specifying the category.
  * Useful when your category has spaces as Discord doesn't usually successfully parse messages with spaces containing a fixed value.
* Fixed a lot of issues with permissions.
* You can now specify certain permissions for moderators in order to use Rosie bot "admin" commands.
  * `-value` command will require the user to have the `MANAGE_ROLES` permission in order to execute the command.
  * `-config` command will require the user to have the `MANAGE_ROLES` permission in order to execute the command.
  * `-newsudo` command will require the user to have the `MESSAGE_MANAGE` permission in order to execute the command.
  * `-escalate` command will require the user to have the `MESSAGE_MANAGE` permission in order to execute the command.
  * `-interact_ticket` command will require the user to have the `MESSAGE_MANAGE` permission in order to execute the command.