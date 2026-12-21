# Pokobot for Gemini CLI

A Gemini CLI extension that sets WhatsApp reminders with [Pokobot](https://www.pokobot.com), a reminder bot that lives in WhatsApp. Made by Radical Labs, the team behind Pokobot.

Ask Gemini to remind you about something, and Pokobot pings you on WhatsApp at the right time.

## Install

```
gemini extensions install https://github.com/Radical-Labs-Dev/pokobot-gemini-extension
```

Then sign in once, inside Gemini CLI:

```
/mcp auth pokobot
```

A Pokobot page opens in your browser. Enter your WhatsApp number and the code Pokobot sends you on WhatsApp. New numbers get a 7-day free trial, no card needed.

## Example

> **You:** Remind me on WhatsApp tomorrow at 10am to call the bank.
>
> **Gemini:** Set: call the bank, tomorrow (Sat 6 Dec) at 10:00 am, India time. It will arrive on your WhatsApp.

## What it does

- One-time reminders: `Remind me in 2 hours to check the deploy`
- Repeating reminders: `Remind me every Monday at 9am to send the report`
- Repeats that pause overnight: `every 2 hours between 9am and 8pm`
- Listing and cancelling reminders
- Any language you write in

## What it runs, sends, and fetches

- **Runs:** nothing on your computer. The extension is one skill file (`skills/pokobot/SKILL.md`) and one MCP server entry in `gemini-extension.json`.
- **Sends:** the reminder text, its time, and its repeat rule go to Pokobot's MCP server at `https://mcp.pokobot.com/mcp`, which delivers it to your own WhatsApp. List and cancel requests go to the same server. Nothing else from your conversation is sent.
- **Sign-in:** OAuth on a Pokobot page in your browser. You type your WhatsApp number there and a one-time code Pokobot sends on WhatsApp. Gemini never sees your number, and the server never returns it.
- **Not signed in:** the skill only writes a `https://wa.me/` link with the reminder typed in. Nothing happens until you press Send in WhatsApp.
- **No API keys** are stored in the extension or read from your environment.

Privacy policy: https://www.pokobot.com/privacy. Terms: https://www.pokobot.com/terms.

## Cost

The extension is free. Pokobot is free for 7 days, then a paid plan that depends on your country. See [pricing](https://www.pokobot.com/pricing).

## License

MIT
