Stars reward members for participating in a server. Members earn **stardust** through chatting. When they reach a configured requirement, they earn a star and any roles attached to that reward.

## Check your progress

Run `/stars` in the server. Rosie privately shows your earned star count and stardust progress.

Progress belongs to that server. If no rewards are configured, Rosie explains that stars are not enabled there.

Stardust is not awarded for every message, and sending messages rapidly does not keep increasing it. Bot messages and messages in an enabled honeypot channel do not earn stardust.

## Create a reward

1. Open **/setup > Stars > Create**.
2. In **Star Reward**, choose a unique name and the **Required Stardust**.
3. Select any **Reward Roles** you want to give. Star rewards block roles with **Administrator**.
4. Write an **Announcement**, or leave it blank and customize the reward's styled **Message** instead.
5. Preview, then save with the **green checkmark button**.

For example, make a `Helpful Member` star at `1500` stardust and award a matching role. Add higher requirements for later rewards.

Rosie announces an earned reward in the channel where the member earns it. It needs permission to post there, and **Manage Roles** with a role above the reward roles.

## Customize announcements

An announcement can say:

```text
Congratulations %user%! You earned the %star_name% star.
```

Rosie replaces `%user%` with the member and `%star_name%` with the reward's name. Reward messages also support `%role%` for the roles being awarded. See [Message Templates](https://github.com/RockinChaos/Rosie/wiki/Message-Templates).

## Logs, changes, and reset

To log future awards, open **/setup > Config > Settings > General Settings**, choose an **Activity Log Channel**, and enable **Star Awards**.

Editing a reward keeps existing member progress. It does not send all past award announcements again. If a role award fails, fix Rosie's access; incomplete rewards can be retried when the member participates again.

The reset control in **Stars** clears members' earned stars and stardust after typed confirmation. Use it only when you intend to restart everyone's progress.