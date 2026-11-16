# Message Templates

You can personalize the messages Rosie sends when members open tickets, click role buttons, earn stars, or trigger automatic replies.

## Write a styled message

Open the relevant feature in `/setup` and choose its message section.

| Field | What to put there |
| --- | --- |
| **Title** | A short heading. |
| **Description** | The main message. |
| **Footer** | A short note at the bottom. |
| **Image URL** | A link to an image you want in the message. |
| **Footer Icon URL** | A link to the small image beside the footer. |

Leave optional fields blank to remove them. Use real image links that Discord can display. Appearance or button sections contain color settings; a color can be written like `#45494c`.

Use line breaks in descriptions. A literal `\n` also creates a line break. Discord formatting such as `**bold**` works where Discord supports it.

## Words Rosie fills in for you

Special words surrounded by `%` are replaced when Rosie sends the message. They are different for each feature.

| Message | Supported words | Meaning |
| --- | --- | --- |
| Ticket welcome | `%user%`, `%subject%`, `%reason%` | The opener's display name, subject, and opening reason. |
| Role added / removed | `%user%`, `%role%` | The member's display name and affected role names. |
| Star reward | `%user%`, `%star_name%`, `%role%` | The member mention, star name, and roles being awarded. |
| Trigger response | `%trigger_count%` | That trigger's use count. |
| Panel | `%emote%` | An emoji from the panel's selected buttons. |
| Panel | `%Button Label%` | A selected button's emoji, using its exact label between `%` signs. |
| Honeypot warning | `%action%` | The selected action: Kick, Softban, or Permanent Ban. |

For example, a panel with a button labeled `General Support` can use `%General Support%` in its text.

These words are not interchangeable between features. Honeypot warnings do not support `%user%`, and trigger replies do not support ticket words.

## Examples

Ticket welcome:

```text
Thanks for opening a ticket, %user%.
Subject: %subject%
Tell us more about your issue while you wait for the support team.
```

Role confirmation:

```text
%user%, your roles have been updated: %role%.
```

Honeypot warning:

```text
Do not post in this channel.
Posting here results in a %action%.
```

## Preview and save

Use the eye button for a private preview. For role messages, use the plus and minus buttons to preview both outcomes. A preview may leave special words visible until there is a real member or ticket to fill them in.

Submit the form, then use the **green checkmark button** to save the complete draft. If Rosie reports that a message is too long or cannot be previewed, shorten it or check its color and image links.

For a one-time message rather than a saved template, use `/create message` or `/create embed` in its destination channel. See [Commands](https://github.com/RockinChaos/Rosie/wiki/Commands).