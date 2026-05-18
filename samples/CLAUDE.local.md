# CLAUDE.local.md — Local Overrides

> Place this at `./CLAUDE.local.md` in your project root.
> ADD THIS FILE TO `.gitignore` — it is personal and should not be committed.

---

## My Local Environment

- **Local API URL**: http://localhost:8000
- **Local frontend URL**: http://localhost:5173
- **Local DB**: postgresql://myuser:devpass@localhost:5432/myapp_dev
- **Test DB**: postgresql://myuser:devpass@localhost:5432/myapp_test

---

## My Sandbox Accounts (Dev Only)

- Stripe test key is in `.env.local` as `STRIPE_TEST_KEY`
- SendGrid sandbox mode is always on in local dev — emails won't actually send
- S3 dev bucket: `myapp-dev-mailyn` (us-east-1)

---

## Local Shortcuts

- To seed the dev DB: `python scripts/seed_dev_data.py`
- To wipe and re-seed: `python scripts/seed_dev_data.py --reset`
- The `scripts/` directory has helper scripts for common dev tasks

---

## My Personal Preferences for This Project

- I prefer to review database migrations manually before applying them
- Always show me the Alembic-generated migration before running it
- Use the `dev` branch as my working base, not `main`
