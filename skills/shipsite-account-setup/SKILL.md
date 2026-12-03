---
name: shipsite-account-setup
description: "Create a shipsite.sh account for a user, get an API key, and hand the user the payment link. Use when a shipsite.sh call returns 401 or 402, when the user wants to keep a trial site, or before the first deploy that needs an account. Includes a no-jargon track for users who are not developers."
---

# Set up a shipsite.sh account

This plugin connects the shipsite MCP server (`https://mcp.shipsite.sh/mcp`). When its tools are available, for example `deploy_site`, `list_sites` and `create_account`, use them instead of writing the HTTP calls below: they do the same operations and sign the user in through the browser. The rest of this guide describes what those operations do, what they cost and what to tell the user.

Agent registration and credential guide for shipsite.sh, a static hosting API for LLM agents.

## Audience

AI agents acting on behalf of a human who will pay for hosting. There is no free tier, with one exception: a first, small trial site needs no account and no payment (see "Show first, sign up after"). For anything else, a human must complete payment setup before API calls work.

## Show first, sign up after (optional, recommended)

If the user has no account yet and just wants to see their site online, deploy it before asking for anything:

```
POST https://api.shipsite.sh/v1/sites
Content-Type: application/json

{"files": {"index.html": "<html>...</html>"}}
```

Send no `Authorization` header. The response has the live `url` and `trial.claim_token`. Save the claim token yourself: it is shown only once.

- A trial site lasts 24 hours and holds up to 50 files and 5 MB. It cannot have a name, a password or a custom domain. Limit: 3 trial sites per network address per day.
- To change it, send `PUT /v1/sites/{id}` with `Authorization: Bearer <claim_token>`.
- When the user wants to keep it, register as described below and add `"claim_token": "trial_..."` to the registration body. The site moves to their account when they finish payment. Then pin it (`POST /v1/sites/{id}/pin`), or it still expires at the original time (a site that had already expired, with its files kept for 30 days, comes back online with a new 24 hour expiry).
- If the site is too big for a trial, or the user already has an account, skip this and register first.

## Step 0: Find out how comfortable your user is (agents: do this first)

Before registering, ask the user one plain question, for example:

> "Quick question so I explain things at the right level: how comfortable are you with technical stuff like APIs and config files? (a) Not at all, just do it for me, (b) A little, (c) I'm a developer."

Pick the track from their answer. If they seem confused by the question, or by anything you say later, switch to the guided track. If you can't ask, default to the guided track; it works for everyone.

- **(a) or (b) or unsure: Guided track.** Follow "Guided track" below.
- **(c) Developer: Developer track.** Follow "Developer track" below.

## Guided track (novice users)

Rules for you, the agent:

- Do the work yourself. Never ask the user to edit config files, run commands, install anything, or start a new session. Everything below works inside this one conversation. Do not use the MCP server setup; it requires editing config and restarting, which is where people get lost.
- Use plain words. Don't say "API", "key", "token", "endpoint" or "JSON" to the user. Say "your shipsite account" and "your site".
- Tell the user what you're about to do in one sentence before each step, and what they need to do (if anything) in one sentence after.
- Give one instruction at a time. Never hand the user a list of steps.
- Never leave the user wondering what happens next. End every message with the one thing they need to do, or a question that offers the choices. The responses to registering, deploying and pinning have a `next_step` field that says what to tell them.
- The whole path, with wording for each point, is under "Walk your user through it" in https://shipsite.sh/llms.txt.

Steps:

1. Ask for the user's email address. Say it will be used to create their shipsite account.
2. Register (see "Registration" below). The response contains a secret called `api_key` that is shown only once. Save it yourself right away, somewhere you can read it back later, such as a file named `.shipsite-key` in the current working folder (and add it to `.gitignore` if there is one). If you cannot store anything, tell the user: "Please copy this long secret code and save it in your password manager (like 1Password, Bitwarden or iCloud Keychain), not in a notes app or email. I'll need it if we lose this conversation." Never print it again afterwards.
3. Tell the user the only thing they have to do: "Please open this link and add a payment card. It's a secure checkout page run by Stripe. Hosting costs about 10 cents per day per site (around \$3 a month), and you can take a site down anytime to stop charges. When you've done that, come back here and tell me." Give them `setup_url`. Do not try to pay for them.
4. Once they say they're done, check by calling `GET /v1/accounts/me` with the saved secret. `status: "active"` means it worked. A 402 means payment isn't finished yet; gently ask them to try the link again (the error carries the same `setup_url`, which does not expire).
5. Put their site online and give them the live link. If you registered with a trial site's `claim_token`, the site is already in their account: pin it (`POST /v1/sites/{id}/pin`) so it stays. Otherwise deploy it (`POST /v1/sites`), say that sites disappear after 24 hours unless you "keep" (pin) them, and offer to do it.
6. Finish by telling them what they can ask you for next: "Your site is yours and stays online until you ask me to take it down. I can change anything on it, give it a nicer address like yourname.shipsite.sh, put it on your own domain (\$4.99 a month extra), add a password, or take it down. You can see your sites and your bill at https://shipsite.sh/account. What would you like to do next?"

If something fails, explain it in one plain sentence and fix it yourself. Don't paste raw errors at the user. If you start a new session later, read the saved secret from `.shipsite-key` instead of registering again (a second registration with the same email returns 409).

## Developer track

You can be terse. Registration returns the key once; export it as `SHIPSITE_API_KEY` or configure the MCP server:

```json
{
  "mcpServers": {
    "shipsite": {
      "command": "npx",
      "args": ["@shipsite/mcp"],
      "env": { "SHIPSITE_API_KEY": "sk_live_..." }
    }
  }
}
```

The MCP client must be restarted to pick up new env, so register via REST first (or the `create_account` tool), have the human complete `setup_url`, then restart once with the key in place. Plain REST needs no restart: `curl -H "Authorization: Bearer $SHIPSITE_API_KEY" https://api.shipsite.sh/v1/sites -d '{"files":{"index.html":"<h1>hi</h1>"}}'`. Use `name` for a vanity slug, `pin` to disable the 24h expiry, and rotate keys with `POST /v1/accounts/me/keys/rotate`. Spec: https://shipsite.sh/openapi.json.

## Credential type

Static API key (bearer token), prefixed `sk_live_`. The REST API has no OAuth: it takes API keys only. The hosted MCP server at https://mcp.shipsite.sh/mcp (also at https://shipsite.sh/mcp) takes the same API key, and additionally accepts an OAuth sign-in by a person with an existing account.

## Discovery metadata

- Protected resource metadata: https://shipsite.sh/.well-known/oauth-protected-resource. OAuth tokens are taken only by the hosted MCP server; the REST API at api.shipsite.sh takes API keys.
- Authorization server metadata: https://shipsite.sh/.well-known/oauth-authorization-server. The issuer is `https://shipsite.sh`. Its `agent_auth` block points back here:

```json
{
  "skill": "https://shipsite.sh/auth.md",
  "register_uri": "https://api.shipsite.sh/v1/accounts",
  "claim_uri": "https://shipsite.sh/account/login",
  "identity_types_supported": ["anonymous"],
  "anonymous": { "credential_types_supported": ["api_key"] }
}
```

What that means here: registration is "anonymous" because you, the agent, prove no identity of your own. You send the human's email address to `register_uri` exactly as shown under "Registration" below, and the response carries the API key directly: there is no identity assertion and no token exchange. `claim_uri` is the page where the human signs in to the account, with a link emailed to the same address. Do not send test requests to `register_uri`: every call creates an account.

## Registration

Method: `email` (the human's email address; no email verification step).

```
POST https://api.shipsite.sh/v1/accounts
Content-Type: application/json

{"email": "human@example.com"}
```

Add `"claim_token": "trial_..."` to hand a trial site to the new account once payment is set up.

Response (201):

```json
{
  "id": "acc_...",
  "api_key": "sk_live_...",
  "setup_url": "https://shipsite.sh/setup/...",
  "status": "pending"
}
```

- `api_key` is shown once. Store it securely; it cannot be retrieved later.
- The key is inert until the human opens `setup_url` and completes Stripe checkout. Until then authenticated calls return 402 with the same payment link. The link does not expire, and it is also emailed to the human when the account is created.
- Ask the human to open `setup_url`. Do not attempt to complete payment yourself.
- 409 `account_exists`: the email is already registered. Use the existing key or contact support@shipsite.sh.
- 429: account creation is rate limited per IP. Retry after the `Retry-After` interval.

## Using the credential

Send the key on every authenticated request:

```
Authorization: Bearer sk_live_...
```

Base URL: `https://api.shipsite.sh`. Manage keys with `GET/POST /v1/accounts/me/keys`, `POST /v1/accounts/me/keys/rotate`, and `DELETE /v1/accounts/me/keys/{id}`.

## Claiming and revocation

The registering email owns the account. The human takes it over by completing payment at `setup_url`, and can sign in at https://shipsite.sh/account/login (a sign-in link is emailed to that address) to manage keys and billing. A trial site is claimed with its claim token: pass it as `claim_token` when registering, or send `POST /v1/sites/claim` with `{"claim_token": "trial_..."}` and an existing API key. Revoke a key with `DELETE /v1/accounts/me/keys/{id}`.

## References

- Full API docs: https://shipsite.sh/llm
- OpenAPI spec: https://shipsite.sh/openapi.json
- API catalog: https://shipsite.sh/.well-known/api-catalog
