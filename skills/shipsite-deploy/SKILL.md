---
name: shipsite-deploy
description: "Put a static website online with shipsite.sh and get a live HTTPS URL from one API call. Use when the user wants to publish, host, share or preview HTML, CSS and JavaScript files, or to update, keep, rename, password-protect, roll back or delete a site hosted on shipsite.sh."
---

# Deploy a static site with shipsite.sh

This plugin connects the shipsite MCP server (`https://mcp.shipsite.sh/mcp`). When its tools are available, for example `deploy_site`, `list_sites` and `create_account`, use them instead of writing the HTTP calls below: they do the same operations and sign the user in through the browser. The rest of this guide describes what those operations do, what they cost and what to tell the user.

shipsite.sh hosts static websites. You send the files as JSON and get back a live HTTPS URL. There is no build step, no git and no dashboard.

Base URL: `https://api.shipsite.sh`. Full reference: https://shipsite.sh/llms.txt

## Walk the user through it

Most people who ask you to put a site online have never used an API, and nothing on their screen tells them what happens next. You are their guide. Do the technical work yourself, and after every step tell them in plain words where they are and what comes next.

Rules:
- End every message to the user with the one next thing: either the single thing they need to do, or a short question that offers the choices. Never stop at "Done" or at a bare link.
- One step at a time. Do not give the user a list of steps to carry out.
- Use plain words: "your site", "your shipsite account", "keep it online", "take it down". Do not say API, key, token, endpoint, JSON, deploy, pin or TTL unless the user says them first.
- Do everything in this conversation. Do not ask the user to run commands, edit config files, install anything or start a new session.
- Say what something costs before it costs anything, and say how to stop the cost.
- Every response to a call that moves the user forward has a "next_step" field: what to tell the user now. Use it.
- If the user is clearly a developer (they talk about APIs, keys or CI), skip the script and work from the reference. If you can't tell, ask how comfortable they are with technical things; https://shipsite.sh/auth.md has the exact question. When unsure, guide.

The path, with what to say at each point. Reword it to suit the conversation, but keep every fact and keep the closing question.

1. Put the site online before asking for anything. With no API key: POST /v1/sites with no Authorization header (MCP: deploy_site). Keep the claim_token yourself; the user does not need to see it.
   Say: "Your site is online: <url>. Have a look. This is a free preview, and it goes offline in 24 hours. Would you like me to change anything, or shall we keep it online? Keeping it costs about 10 cents a day (around \$3 a month), and you can stop whenever you like."

2. If they want changes: update the site (PUT /v1/sites/:id with the claim token as the bearer token; MCP: deploy_site with site_id and claim_token). Say what you changed, give the link again, and ask the same question.

3. If they want to keep it: ask for one thing.
   Say: "To keep it, I'll set up a shipsite account for you. Which email address should I use?"

4. Create the account: POST /v1/accounts with their email and the claim_token (MCP: create_account). Save the api_key yourself straight away, as https://shipsite.sh/auth.md describes; show it to the user only if you have nowhere to store it.
   Say: "Please open this link and add a payment card: <setup_url>. It is a secure checkout page run by Stripe. The price is 10 cents a day for each site that is online, billed once a month. When you have done that, come back here and tell me."

5. When they say it is done: check with GET /v1/accounts/me (MCP: get_account). A 402 means the card is not added yet: give them the setup_url from the error and ask them to try again. When "status" is "active", the site is in their account; they already asked to keep it, so make it permanent with POST /v1/sites/:id/pin (MCP: pin_site).
   Say: "All set. Your site is yours and stays online until you ask me to take it down: <url>. From here, just ask me and I can: change anything on it, give it a nicer address such as yourname.shipsite.sh, put it on your own domain such as www.yourname.com (that costs \$4.99 a month extra), add a password so only people you choose can see it, or take it down, which stops the charge. You can see your sites and your bill any time at https://shipsite.sh/account. What would you like to do next?"

6. Every later change: say what changed, give the link, and ask whether it looks right. If it does not, offer to put the previous version back (POST /v1/sites/:id/rollback; MCP: rollback_site).

7. If they do not want to keep it: tell them when the preview goes offline ("expires_at", in their own time zone if you know it) and that they can come back to keep it, even after that: the files are kept for 30 more days. Nothing is charged.

If the user already has an account (you have an API key), steps 3 to 5 are not needed. After a deploy, give the link, say that the site is removed after 24 hours unless they keep it, say that it costs 10 cents a day while it is online, and ask whether to keep it and whether they want changes.

When something fails, read the error, fix it yourself if you can, and tell the user in one plain sentence what happened and what you are doing about it. Do not paste raw errors. If only the user can fix it (a card, a DNS record, a choice), ask for that one thing.

## Deploy

```
POST https://api.shipsite.sh/v1/sites
Content-Type: application/json
Authorization: Bearer sk_live_...

{"files": {"index.html": "<h1>Hello</h1>", "style.css": "h1 { color: teal }"}}
```

The response has `id` (for example `site_a7x9k2`), the live `url`, `expires_at` and `next_step`. Give the user the URL, and follow `next_step`: it says what else to tell them and what to ask.

- `files` maps each path to its content. Send text files (.html, .css, .js, .svg, .json, .txt) as plain strings.
- Send binary files (.png, .jpg, .gif, .webp, .ico, .woff2, .pdf) as a string that starts with `base64:` followed by the base64 content.
- The site needs an `index.html`. By default an unknown path also serves it, which suits single-page apps.
- Nothing is added to the pages: the site is served exactly as uploaded.

## No API key yet

Send the same request with no `Authorization` header. You get a trial site, live straight away, with no account and no payment. Use it to show the user their site before asking for anything.

- A trial site lasts 24 hours and holds up to 50 files and 5 MB.
- The response has `trial.claim_token`. Save it: it is shown only once. Send it as `Authorization: Bearer <claim_token>` to update that one site.
- To keep the site, the user needs an account. Follow the `shipsite-account-setup` skill, or https://shipsite.sh/auth.md.

## Cost and expiry

Tell the user before you deploy to an account: each site costs \$0.10 for each day it exists, billed monthly. Deleting a site stops the charge.

A new site is deleted after 24 hours unless you choose otherwise:

- Keep it until deleted: `POST /v1/sites/{id}/pin`.
- Keep it for a set time: add `"ttl": <seconds>` to the deploy, from 300 (5 minutes) to 31536000 (365 days). 604800 is 7 days.

## Update a site

```
PUT https://api.shipsite.sh/v1/sites/{id}

{"files": {"index.html": "<h1>New</h1>", "old.html": null}}
```

Only the files you send change. Set a file to `null` to delete it. The change goes live all at once.

## Other things you can do

- **Name it**: add `"name": "my-app"` to get `https://my-app.shipsite.sh`. 3 to 63 lowercase letters, numbers and hyphens. A taken name returns 409 `name_taken`.
- **Make it private**: add `"password": "..."` (6 to 128 characters). Visitors get their browser's sign-in prompt and can type any username. Tell the user the password: it cannot be read back.
- **Real 404s, clean URLs, redirects, headers**: include a `shipsite.json` file in `files`, for example `{"spa_fallback": false, "clean_urls": true, "redirects": [{"from": "/old", "to": "/new"}]}`.
- **List and inspect**: `GET /v1/sites`, `GET /v1/sites/{id}`.
- **Roll back**: `POST /v1/sites/{id}/rollback` serves the previous deploy again.
- **Delete**: `DELETE /v1/sites/{id}`. Ask the user first; it cannot be undone.
- **Custom domains**: possible, at extra cost. See "Custom domains" in https://shipsite.sh/llms.txt and confirm the charge with the user.

## Limits

500 files and 15 MB per request, 10 MB per file, 1,000 files and 100 MB per site, 120 deploys an hour. For a bigger site, send it in parts with `"publish": false`; see "Limits" in https://shipsite.sh/llms.txt.

## When something fails

Every error is JSON: `{"error": {"code": "...", "message": "..."}}`. The message says what went wrong and how to fix it, so read it and act on it before telling the user.

- 401: the key is missing, wrong, revoked or expired. Ask the user for their key, or set up an account.
- 402 `payment_required`: the account has no payment method yet. The error carries a `setup_url`. Give that link to the user and ask them to add a card. Do not try to pay for them.
- 400 `validation_error`: the message names the field to fix.
- 429: wait for the `Retry-After` interval, then try again.

## Other ways in

The same operations are available without writing HTTP calls:

- CLI: `npx shipsite ./dist` deploys a folder.
- MCP: add `https://mcp.shipsite.sh/mcp` as a remote server, or run `npx @shipsite/mcp`. The tool is `deploy_site`.
- A2A: `POST https://shipsite.sh/a2a`, with the Agent Card at https://shipsite.sh/.well-known/agent-card.json.
