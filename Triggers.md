# Triggers

Triggers let Rosie answer messages that contain phrases you choose. They are useful for repeated questions such as how to verify or where to find the rules.

## Create an automatic reply

1. Open **/setup > Triggers > Create**.
2. In **Trigger Matching**, give it a unique name and enter one matching phrase per line.
3. In **Trigger Locations**, choose channels or categories where Rosie should answer.
4. In **Message**, write the response and optionally add a title, footer, or image.
5. Preview, then save with the **green checkmark button**.

## Example: verification help

Name the trigger `Verification Help`. Enter these matching phrases:

```text
how do i verify
where do i verify
verification help
```

Set the response to:

```text
Open the verification channel and follow the pinned instructions.
If you still need help, use the ticket button in the support channel.
```

Choose your help channel in **Trigger Locations** to keep the reply where it is useful.

## How matching works

Rosie looks for a phrase within a member's message and ignores capitalization. It does not need the whole message to be an exact match.

One trigger responds once if any of its phrases match. Separate matching triggers can each respond, so avoid overlapping rules if you want just one reply.

Selected channels and categories are alternatives: a message can match in either. **Leaving both location lists empty allows the trigger throughout the server.** Rosie ignores bot messages and messages in an enabled honeypot channel.

Use specific phrases. A short word such as `help` can match many unrelated conversations.

## Edit, stop, or count replies

Open **Triggers > Edit** to change its phrases, locations, or response. Use **Delete** and confirm to remove it.

The response can include `%trigger_count%`, which Rosie replaces with that trigger's use count. Other features' words, such as `%user%`, are not supported in trigger replies.

If it does not respond, check its saved phrases and locations, then **/setup > Config > Permissions > Triggers**. Report a continuing problem to [Rosie support](https://discord.gg/D5FnJ7C).