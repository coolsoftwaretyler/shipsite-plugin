---
name: shipsite-account-setup
description: "Help a user get a shipsite.sh account and sign in to it. Use when the shipsite tools are not available because the user has not signed in, when a shipsite tool says payment is required, or before the first deploy for a user who has no account. Written for users who are not developers."
---

# Set up a shipsite.sh account

shipsite.sh is a paid service with no free plan: each site costs \$0.10 for each day it exists, billed monthly. Deleting a site stops the charge. A site can be put online only by a signed-in account that has a payment method. This guide gets a user from no account to signed in.

Most people who ask you to put a site online are not developers, and nothing on their screen tells them what happens next. You are their guide.

- End every message to the user with the one next thing: the single thing they need to do, or a short question that offers the choices. Never stop at "Done" or at a bare link.
- One step at a time. Do not give the user a list of steps to carry out.
- Use plain words: "your site", "your shipsite account", "keep it online", "take it down". Do not say API, key, token, deploy, pin or TTL unless the user says them first.
- Say what something costs before it costs anything, and say how to stop the cost.
- Results that move the user forward have a `next_step` field: what to tell the user now. Use it.

## If the user already has an account

They only need to sign in. In Claude Code they run `/mcp`, choose `shipsite` and approve access in the browser; in other Claude apps they connect shipsite.sh under Connectors. shipsite.sh emails them a sign-in link, and they open it in the same browser. Then carry on with the `shipsite-deploy` skill.

## If the user has no account

1. Say what it costs, and ask for one thing.
   Say: "To put your site online I'll set up a shipsite account for you. Hosting costs about 10 cents a day for each site (around \$3 a month), and you can take a site down at any time to stop the charge. Which email address should I use?"

2. Create the account with one request. It needs no sign-in:

   ```
   POST https://api.shipsite.sh/v1/accounts
   Content-Type: application/json

   {"email": "person@example.com"}
   ```

   The response has a `setup_url`. It also has an `api_key`: this plugin does not use it, so do not show it, store it or write it to a file. The user can create a key later at https://shipsite.sh/account/keys if they ever need one.

3. Hand over the payment link.
   Say: "Please open this link and add a payment card: <setup_url>. It is a secure checkout page run by Stripe. When you have done that, come back here and tell me."
   Do not try to pay for them, and never ask for card details in the conversation.

4. When they say it is done, ask them to sign in, as described under "If the user already has an account". They use the same email address.

5. Once the shipsite tools are available, put their site online with the `shipsite-deploy` skill.

## If a tool says payment is required

The account exists but has no payment method. The error carries a `setup_url`: give it to the user as in step 3, and try again when they say it is done.

## What the user can do later

They can see their sites and their bill, and remove this app's access, at https://shipsite.sh/account.
