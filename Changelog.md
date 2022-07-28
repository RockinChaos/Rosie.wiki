Rosie Wiki
---

<p align="center">
Rosie-v1.1.0
</p>
<p align="center">
07/27/2022
</p>

## Changelog

**Overview:**
* Commands have been migrated to slash commands.
* Slash commands now have their own categories.
  * `/rosie`       - Rosie related commands--`rosie help`, `rosie info`, `rosie config`.
  * `/ticket`      - Ticket related commands--`ticket new`, `ticket add`, `ticket rename`, `ticket close`, `ticket escalate`, `ticket interactable`.
  * `/nsfw`        - NSFW related commands.
  * `/nsfw-action` - NSFW-ACTION related commands--`/nsfw-action fuck`.
* Ticket logs are now fancy and easier to read, no longer using GIT.
* Ticket logs can now be directly downloaded for easy HTML viewing.
* Added NSFW schedule to config.
  * Randomized NSFW images can be sent every x second(s) to a specified channel.
* Added Privacy Policy; https://craftationgaming.com/api/discord/bots/rosie/site/privacy-policy/
  * This is per Discord's Policy to be approved for (ticket logs).
* Various other bug fixes and optimizations.