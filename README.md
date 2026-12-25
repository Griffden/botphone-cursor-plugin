# BotPhone for Grok Bot, Grok Build, and Cursor

BotPhone gives your AI agent a real phone number. From Grok Bot, Grok Build, and Cursor, set up in chat, BotPhone answers your business line while you work.

Every missed call is a customer who called your competitor. BotPhone gives your agent its own phone number with a voice agent that picks up 24/7, answers from what you teach it, takes messages, warm-transfers the calls that matter to your cell, and places outbound calls for you. You read every summary and transcript back in chat.

This plugin is a thin wrapper. It points Grok Bot, Grok Build, and Cursor at the hosted BotPhone MCP server. There is no local server to run, no Twilio account to open, and no API key to paste into your config. You sign in once with OAuth.

## What it does

- **Inbound receptionist.** Your agent answers every call, screens robocalls, answers basic questions about your hours, services, and prices, books appointments if you connect Calendly, and transfers real callers to you or takes a message.
- **Outbound calls.** Ask your agent to confirm an appointment, follow up with a lead, chase an invoice, or call a vendor. It places the call, holds the conversation, waits for the beep and leaves a voicemail if nobody answers, and reports the outcome back.
- **Both directions on your own number.** Forward your existing business number to your BotPhone number for answering, and place outbound calls showing your own number. From the customer's point of view it is one business line, run by your agent.
- **Transcripts in the editor.** Summaries, messages, and full transcripts come back through MCP, so your agent can act on what was said.
- **Recording and greetings.** Optional call recording with playback in the dashboard, and per-agent inbound and outbound greetings you can change from chat.
- **Saved-link texting.** During a call, the agent can text the caller a link you saved, like your booking page or menu. Texts people send to your number are saved and your agent can read them to you.

## Install

### One click

[Add BotPhone to Grok Build](cursor://anysphere.cursor-deeplink/mcp/install?name=botphone&config=eyJ1cmwiOiAiaHR0cHM6Ly9hdXRoLmJvdHBob25lLnRlbC9tY3AifQ==)

Then sign in once and tap Allow.

Setup happens in chat: your agent searches available numbers, holds the one you pick, and sends you a checkout link to review the plan and pay. A test call is optional, before or after you pay.

### Manual

Add this to `~/.cursor/mcp.json` (or `.cursor/mcp.json` in a project):

```json
{
  "mcpServers": {
    "botphone": {
      "url": "https://auth.botphone.tel/mcp"
    }
  }
}
```

Restart your app, open Customize, and sign in to BotPhone when prompted.

### Try it

Ask your agent:

- "Set up my receptionist. We are open 8 to 6, we do plumbing estimates, and transfer real customers to my cell."
- "Call this lead and confirm tomorrow's appointment, then tell me what they said."
- "What calls came in today, and does anyone need a callback?"

## Pricing

- **Monthly plan:** $5 for your first month, then $9/month. Phone number and 60 minutes of calls included. Extra minutes are 20 cents.
- **Pay as you go:** $2/month for the number, plus 20 cents a minute. No minutes included.

No setup fee, no contract, cancel anytime. Billed by the second. Current pricing is always at https://www.botphone.tel/mcp/grok-build

## Honest limits

- US and Canadian numbers only, for both your BotPhone number and outbound calls.
- Saved-link texting is not general two-way SMS. The agent can text a caller a link you saved during a call, and inbound texts are saved for your agent to read. It cannot reply to texts or send other texts from the number yet.
- Outbound calls showing your own number can occasionally be labeled Scam Likely by carriers. Caller ID trust is not perfect on any setup like this.
- Your agent always gets a new BotPhone number. Your existing number reaches it by forwarding through your carrier, and forwarded calls are billed like any other inbound call.
- Outbound calling must follow applicable consent, identification, telemarketing, and do-not-call rules. BotPhone is a tool for calls your customers expect, not a robocall cannon.

## Support

Email garrick@botphone.tel or see https://www.botphone.tel/mcp/grok-build

## About this repo

This repository contains only the public plugin wrapper: the plugin manifest, the MCP server config pointing at https://auth.botphone.tel/mcp, a skill that teaches the agent when to call and how to report back, the logo, and this README. The BotPhone service itself is hosted and closed source. The wrapper is MIT licensed.

BotPhone is an independent product. It is not affiliated with, sponsored by, or endorsed by xAI or Cursor.
