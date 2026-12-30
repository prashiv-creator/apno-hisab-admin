# Apno Hisab Admin Web Console

Zero-build, Vercel-ready Founder Ops Dashboard for **Apno Hisab** (Deep Navy `#0F172A` + Emerald Teal `#0D9488`).

## Features
- Restricted Supabase Auth Email OTP login (`pra.business123@gmail.com` only)
- Strict Privacy Guardrail (zero access to user spends, Khata+, raw SMS, or bill photos)
- Executive KPIs (`Total Users`, `Open Tickets`, `Active Parser Rules`, `Enabled Flags`)
- Releases Manager (`app_releases` + 1-click `version.json` generator)
- Remote Feature Flags (`feature_flags` live toggles)
- Bank & UPI Parser Hub + Live SMS Regex Tester Sandbox (`parser_rules`)
- In-App Announcements (`in_app_notices`)
- Support & Missing Bank Inbox (`support_tickets`)
- Immutable Audit Logs (`admin_audit_logs`)

## Setup (2 Minutes)
1. Run `supabase/admin_console_schema.sql` once in **Supabase Dashboard → SQL Editor**.
2. Deploy `admin-web/` to Vercel (or open `index.html` locally).
3. On phone: open in Chrome → **Add to Home Screen** for an app-like experience!
