# Selcom Pesa Application Portal Demo

Independent demo application portal with Telegram-based administrator and subscription management. This is not an official Selcom service.

## Deploy

- Runtime: Node.js 20+
- Build command: `npm install`
- Start command: `npm start`
- Add a PostgreSQL database and set `DATABASE_URL`.

## Environment variables

- `DATABASE_URL` — PostgreSQL connection string.
- `TELEGRAM_BOT_TOKEN` — Telegram bot token.
- `TELEGRAM_SUPER_ADMIN_IDS` — comma-separated Telegram chat IDs allowed to manage admins (or use `SUPER_ADMIN_CHAT_ID`).
- `APP_BASE_URL` — public HTTPS URL of this app, e.g. `https://your-service.onrender.com`.
- `TELEGRAM_WEBHOOK_SECRET` — optional Telegram webhook secret; if omitted, a secret is derived from the bot token.
- `PORT` — optional; defaults to 10000.

## Telegram commands

Super Admin:

- `/addadmin CHAT_ID` — add an admin and allocate the next personal code (`ADMIN001`, `ADMIN002`, ...).
- `/credit CHAT_ID AMOUNT_TZS` — credit subscription time. TZS 1,000 adds 30 days; partial amounts add proportional whole days. New days extend an unexpired subscription.
- `/suspend CHAT_ID` — suspend admin access immediately.
- `/restore CHAT_ID` — restore access only if subscription has not expired.
- `/revoke CHAT_ID` — permanently remove an admin.
- `/admins` — list all admins, subscription state, and personal links.
- `/admin CHAT_ID` — inspect an admin.
- `/stats` — subscription summary.

Admin:

- `/myinfo` or `/mylink` — view account, expiry, and personal customer link.
- `/pending` — list pending demo applications assigned to the admin.
- `/stats` — view own demo application totals.

Subscriptions are automatically deactivated at expiry. A reminder is sent once when expiry is within four days. Expired or suspended personal links cannot submit applications.

## Demo application data

The application form only requests name, phone number, account reference, WhatsApp number, and requested amount. It does not request or transmit government identity numbers, PINs, passwords, OTPs, or authentication codes. Telegram admins can approve or reject demo applications.
