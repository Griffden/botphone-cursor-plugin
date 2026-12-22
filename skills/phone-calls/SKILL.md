---
name: phone-calls
description: Use BotPhone to answer and place real phone calls. Use when the user asks to set up a receptionist, call a customer, lead, or vendor, check what calls came in, read a transcript, or be called when a long task is blocked or done.
---

# Phone calls with BotPhone

BotPhone gives this agent a real phone number. A voice agent answers inbound calls 24/7 and places outbound calls to US and Canadian numbers. This agent sets it up, sends it on calls, and reads the results. The voice agent holds the live conversation, so callers never wait on this editor.

## When to use it

- The user wants their business line answered while they work: set up the receptionist with their hours, services, prices, and transfer number.
- The user asks for an outbound call: confirm an appointment, follow up a lead, chase an invoice, call a vendor, ask a question and bring back the answer.
- The user asks what calls came in, who needs a callback, or what a caller said: read the summaries and transcripts and answer from them.
- The user asks to be called when a long run is blocked or finished, and has given a number for that: place that call with one clear question or a short summary.

## If setup is not finished

- A new agent is not live until setup is finished: business details set, a number picked, and paid or activated. Creating the agent here does not finish it, but most of setup now happens right here in chat.
- Drive it from here: confirm the business details and set them on the agent, ask for an area code, search numbers and offer a few, and hold the one the user picks. The pick holds the number for 30 minutes. Nothing is bought yet.
- Present both plans with prices, then send the checkout link for the plan the user chooses. The link opens a review screen (their business, their number, both plans) before any card entry. If the 30 minutes run out first, the page asks them to pick the number again before paying.
- The user can hear the agent before paying, from the setup page test step. Offer the setup link for that if they want it, but never make the test a required step.
- If the user would rather finish on the web, or stalls here, give them the setup link from the account status tools. It resumes at the exact step they left, from any browser: https://auth.botphone.tel/app/setup, with their picked number carried over when there is one, like https://auth.botphone.tel/app/setup?pick=%2B19135550111 (the number with its + written as %2B). Do not leave them to find the dashboard on their own.
- After the user pays, check the account status. When the line is active, tell them their number and offer to place a proof call to their own cell so they hear the agent answer for real.
- In a later conversation, check the account status and resume from whatever step is unfinished instead of starting over. If the line is still not active, send the setup link again instead of assuming setup is done.

## Before an outbound call

- Confirm the number, who it belongs to, and the purpose, unless the user already gave all three or a standing instruction covers it.
- Write a short mission: who the agent is calling for, why, what to ask, and what outcome counts as done. Include what to say if it reaches voicemail.
- Never invent a phone number. If the number is not in the conversation or the user's own records, ask for it.
- Outbound calls go to US and Canadian numbers only. Say so plainly if asked to call elsewhere.

## After a call

- Report the outcome first: reached a person, left a voicemail, no answer, or transferred.
- Summarize what was agreed, any dates, prices, or next steps, and quote the key line from the transcript when it matters.
- If the call failed or the answer is unclear, say that instead of guessing.

## Honest limits, never overpromise

- Saved-link texting only. The agent can text a caller a link the user saved during a call, and inbound texts are saved to read. There is no general two-way SMS. Do not promise to text someone back.
- Own-number outbound caller ID can occasionally show as Scam Likely. Mention this if the user asks about caller ID trust.
- The agent's number is a new BotPhone number. An existing business number reaches it by carrier forwarding.
- Do not place marketing or cold calls that break consent or do-not-call rules. If a request looks like that, flag it and ask.
