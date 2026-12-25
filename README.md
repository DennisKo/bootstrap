```text
Bootstrap a new web app and take it live.

App name: <name>
Domain: <domain>
Support email: support@<domain>, forwarded to <inbox>
Stripe account: <account name>

Stack
- TanStack Start
- pnpm as the package manager
- Cloudflare for hosting, database, DNS and email, set up through its CLI
- Drizzle for the database schema and migrations
- Clerk for auth
- Stripe for Payments and Billing
- Ultracite for linting and formatting

Setup
- Install the Cloudflare, Stripe and Clerk skills if they aren't already available.
- Check that each CLI is signed in to the right account. Ask me for any sign-in you need, and keep building in the meantime.
- Use Stripe sandbox keys. Keep all secrets out of the repository and the chat.

Build
- A basic landing page with sign-up and login.
- A minimal dashboard route that only signed-in users can open, and where they land after login.
- Three sample Stripe products, with working checkout, billing portal and webhook.

Ship
- Deploy to Cloudflare and connect the domain.
- Set up forwarding for the support email.
- Commit the code and push it to a new private GitHub repository.
- Test sign-in, checkout, the billing portal and email forwarding on the live site.

If the domain, the repository name or any of the accounts is already in use, ask me before you change or delete anything.

When you're done, tell me what is live, what you tested and what is left for me.
```
