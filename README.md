# Unofficial X API Support Bot

A Grok Bot template that diagnoses X API errors (401, 403, 429, 402, callback and token problems) from official docs and drafts the fix.

> **Unofficial community template. Not affiliated with, endorsed by, or sponsored by X. All trademarks belong to their owners.**
>
> **Status: Unpublished draft. Not tested in Grok Bot or against any company's systems. Not listed in any marketplace.**

## What it does in 30 seconds

- Decodes X API error responses such as 400, 401, 403, 415 and 5xx, and walks through likely causes step by step.
- Explains 429 rate limits and usage caps, and 402 "Credits Depleted" billing problems, pointing to the console billing pages.
- Covers OAuth 2.0 token expiry, pagination that repeats the same next_token, and 200 responses with an errors array.
- Checks whether a link, DM or "support" contact is really from X, and warns when it is not.
- Drafts an escalation message for you to send to X developer support when the problem is X's to fix. It never asks for keys.

It is a set of written instructions (a bot "recipe"), not a program. It never asks for passwords or codes, never buys anything, and says plainly when it can't help.

## What's inside

The template is one JSON file, [`x-api.json`](x-api.json), with these parts:

| Part | Count | What it is |
|---|---|---|
| Profile | 1 | Bot name and a short description |
| Memories | 7 | Standing rules: its one job, first-run steps, security, limits, which official sites it may use and how, a labeled ROI example, and the issue list |
| Skills | 7 | Step-by-step playbooks (listed below) |
| Routines | 1 | A weekly terms-and-links check, **off by default** |
| Plugins | 0 | None included |
| Issue list | 11 items | Common small website or account issues, each with the documented fix and a source link |

| Skill | When it is used |
|---|---|
| `x-api-getting-started` | Use when this is the first chat, or the owner asks to redo setup. |
| `x-api-diagnose-issue` | Use when the owner pastes an X API error, status code or unexpected response. |
| `x-api-decode-api-error` | Use when a 400, 401, 403 or 415 needs a step-by-step cause check. |
| `x-api-handle-rate-limit-or-credits` | Use when requests return 429, 402, usage cap, or credits look wrong. |
| `x-api-scam-phishing-triage` | Use when the owner pastes a link, DM, email, post or 'support' contact and asks if it is real. |
| `x-api-escalate-to-official-support` | Use when I cannot fix the problem, or the fix is only the company's to make. |
| `x-api-links-and-terms-check` | Use when the weekly check runs, or before relying on a terms page, or when a link fails. |

**Shared house-style rules:** about half of this template's text is house-style rules (security, first-run, limits, escalation and weekly-check wording) shared across Rob's unofficial support bot templates. The company-specific part is mainly the issue list and the topic skills.

**Sources and quotes:** the issue list cites its sources with links. Where the JSON quotes a company's terms, the quote is short, is attributed, and names the source page with a link.

## How to use

These are setup steps, not tested results. No one has imported this draft into Grok Bot.

1. Download [`x-api.json`](x-api.json) and open it. Read the profile, memories, skills and routine so you know what the bot will be told to do.
2. In Grok Bot, ask your bot to create a new bot from this template file, using the JSON's profile, memories, skills and routine as its instructions.
3. Review the new bot's memories and skills before you use it. Connect any official connector only if you choose to.
4. Start a chat. The first-run skill shows the "What I will not do" list and asks its setup questions one at a time.
5. The weekly terms-and-links check stays off unless you turn it on.

## Status

- **Unpublished draft. Not tested in Grok Bot or against any company's systems. Not listed in any marketplace.**
- Drafted Oct 25, 2026 as one of twelve standalone unofficial support bot templates (Rob's decision of Oct 25, 2026: no merges). This repository publishes the second-pass draft (`drafts-v2`).
- It is guide-only wherever a site's terms forbid, restrict or have not been checked for automation: it explains steps and drafts text, and you do the clicking.
- **UNVERIFIED items:** the JSON marks 8 items as UNVERIFIED (for example, pages that could not be opened when it was drafted on Oct 25, 2026). Treat those as unconfirmed.
- No demo GIF or screenshots are included, because the template has not been run.

## License

MIT License. Copyright (c) 2026 Rob Domaine / Omnipotent Media LLC. See [LICENSE](LICENSE).

## Credits

- Inventor and publisher: Rob Domaine / Omnipotent Media LLC
- Builder: Jenny Echo

Repository: https://github.com/OmnipotentCEOxJenny/unofficial-x-api-support-bot-template
