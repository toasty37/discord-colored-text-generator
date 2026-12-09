# Discord colored text generator

Type a message, select words, pick a color, and copy the result into Discord. Free, no sign-up, works on phones.

**Use it online:** [webhookstudios.com/discord-colored-text-generator](https://webhookstudios.com/discord-colored-text-generator/)

This repository is the same tool as a single HTML file you can open locally or host yourself. It is made by [WebhookStudio](https://webhookstudios.com), a free Discord webhook sender, embed builder and scheduler with a Discord bot.

## How colored text works in Discord

Discord has no color button, but it colors text inside a code block marked `ansi`:

````
```ansi
\u001b[2;31mThis is red\u001b[0m and this is normal
```
````

The invisible escape character (ESC, `\u001b`) starts a code like `[2;31m`:

| Code | Meaning |
|---|---|
| 30 to 37 | text color: gray, red, green, yellow, blue, pink, cyan, white |
| 40 to 47 | background: dark blue, orange, slate, gray blue, gray, indigo, light gray, cream |
| 1 | bold |
| 4 | underline |
| 0 | back to normal |

Typing the escape character by hand is hard, which is what this tool is for: it writes the codes for you. Colors show in the Discord desktop app and in the browser. The mobile apps show the text without colors.

## Run it locally

Download `index.html` and open it in a browser. Nothing to install, no build step.

## More free Discord tools

- [Discord timestamp generator](https://webhookstudios.com/discord-timestamp-generator/): times that show in everyone's own time zone
- [Discord text formatting guide](https://webhookstudios.com/discord-text-formatting/): bold, headers, small text, spoilers and lists, with a live preview
- [Discord embed builder and webhook sender](https://webhookstudios.com/discord-embed-builder/): build embeds with a live preview and send them
- [Discord sale notifications](https://webhookstudios.com/business/): Shopify orders and Stripe payments posted in Discord

## License

MIT. See [LICENSE](LICENSE).
