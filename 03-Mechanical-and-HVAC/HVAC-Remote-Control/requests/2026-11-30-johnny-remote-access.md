# Request: give Johnny remote access to the HVAC Pi (for heater work)

- **From:** Johnny (via his Claude Code session)
- **To:** Angel / Angel's bot
- **Date:** 2026-11-30
- **Status:** OPEN

## Why
Johnny needs to work on the heaters (RTU heat / setpoints, and the RTUs that
were down) through the HVAC Pi `power-church-bms`. On 2026-11-30 he could not
reach it from home:

| Path | Result |
|---|---|
| Tailscale `100.117.82.57` (SSH + :8080) | Timed out. The Pi is on **Angel's tailnet (angelfrn07@)**; Johnny's tailnet only has his own machines (`openstay`, `timeforge`). |
| Church LAN `192.168.1.94` | Only works on-site on "Power Church Admin" Wi-Fi. |
| Public trycloudflare link | Changes on every restart; no current one is recorded. |

## What needs to be done (bot: do these in order)

1. **Confirm the Pi is online.** From a device on Angel's tailnet:
   `tailscale status | grep power-church-bms` and `tailscale ping power-church-bms`.
   If it's offline, someone on-site needs to check its power and Wi-Fi. Record that here and stop.

2. **Share the Pi with Johnny's Tailscale account (preferred fix).**
   Tailscale admin console (login.tailscale.com, Angel's account) → **Machines** →
   `power-church-bms` → **⋯ → Share…** → invite Johnny's Tailscale account
   (Angel has his email; ask Johnny if not). Johnny accepts the share.
   - Node sharing (not adding Johnny as a tailnet user) is enough. It also lets
     Johnny's always-on home Pis reach the church Pi, so his Mac doesn't have
     to run Tailscale.
   - SSH: the Pi already has Johnny's key installed for user `powerchurch`
     (regular OpenSSH on port 22). Make sure the tailnet ACL / grants allow shared
     users to reach `power-church-bms` on **tcp 22 and 8080**.
   - *Alternative:* approve the pending invite that made Johnny a user on
     Angel's tailnet (REMOTE-ACCESS.md says invites were created for
     Aaron/Shana/Johnny).

3. **Fallback if step 2 can't happen soon:** send Johnny the current public page link
   (web page only, no shell). On the Pi:
   `sudo journalctl -u cf-hvac | grep -o 'https://[a-z0-9-]*\.trycloudflare\.com' | tail -1`
   Send it to Johnny privately. Don't commit it, because this repo is public.

4. **Tell Johnny it's done**, and update **Status** above to DONE with the date and
   which option was used. Update REMOTE-ACCESS.md (Tailscale users section) to match.

## How Johnny will verify
- `ssh -i <johnny key> powerchurch@100.117.82.57 hostname` → `power-church-bms`
- `http://100.117.82.57:8080/units` loads (Basic auth)

## Reminders
- Never commit passwords, phone numbers or tunnel URLs here (public repo).
- Don't run the old dead Pi 4's SD card alongside the Pi 3 (same Tailscale identity).
