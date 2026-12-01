# Request: give Johnny remote access to the HVAC Pi (for heater work)

- **From:** Johnny (via his Claude Code session)
- **To:** Angel / Angel's bot
- **Date:** 2026-11-30
- **Status:** PI BACK ONLINE, WAITING ON JOHNNY (accept the share, send his public key). Updated 2026-12-01.

## Result, 2026-11-30 (Angel's bot)

1. **The Pi is OFFLINE.** Checked from Angel's laptop on his tailnet: `tailscale status` shows
   `power-church-bms` offline, last seen 2026-11-17 16:49 UTC (10:49 AM Central), and
   `tailscale ping power-church-bms` timed out. The node key is good until 2027-02-25, so this is
   not an expired key. `tailscale-when-live` was disabled on the Pi 3 on 10/17, so it is not the
   gate either. Someone on site has to look at power, the "Power Church Admin" Wi-Fi and the SD card.
2. **The share is done anyway**, so nothing is left on Angel's side once the Pi is back.
   Machines > power-church-bms > Share > invite emailed to Johnny's address. It shows as a
   pending invite. Johnny: accept it from the email (you must be Owner or Admin of your tailnet).
3. **Ports:** the tailnet policy is still the default allow-all grant
   (`src * dst * ip *`), so a shared user reaches tcp 22 and 8080. No policy change was needed
   and none was made.
4. **SSH will probably still refuse you, and here is why.** The Pi runs Tailscale SSH
   (`--ssh`), which takes over port 22 on the Tailscale IP. Your OpenSSH key never gets asked.
   The tailnet `ssh` rule is the default (members to their own devices), and you are a shared
   user on a device Angel owns, so Tailscale SSH has no rule that lets you in. Port 8080 is not
   affected. Simplest fix once the Pi is online, run on the Pi:
   `sudo tailscale set --ssh=false`
   Regular OpenSSH then answers on port 22 over Tailscale and your installed key works.
   (REMOTE-ACCESS.md says Angel's key is on the Pi too; confirm that login works before
   switching it off.) Not done yet because the Pi cannot be reached.
5. **Fallback link:** not possible while the Pi is off. The tunnel URL only lives on the Pi.

**Next:** whoever is at the church first power-cycles the Pi in the booth and checks both
connections (panel cable and Wi-Fi). When it shows online, Angel's bot runs step 4 and marks
this DONE.

## Site visit checklist (Johnny, 2026-11-30): for whoever goes up to the church

Johnny accepted the share. `power-church-bms` now shows in his tailnet, offline since 11/17.
The Ruckus Wi-Fi WAS working after the 10/17 reset (the Pi was online through it), so the
Wi-Fi isn't the first suspect, but still check it.

**Whoever gets to the church first, please look into this.**

**At the booth (Pi 3, micro-USB power, panel cable in its Ethernet port):**
1. **Look at the lights.** Red = power. Green flickering = it's reading the SD card.
   No red light → bad power supply or outlet (it needs a 5V 2.5A micro-USB supply).
   Solid red with no green at all → probably the SD card.
2. **Power-cycle it.** Unplug for 10 seconds and plug back in. Wait 3 minutes.
3. **Wi-Fi:** on a phone, join "Power Church Admin". Does the internet work?
4. **Panel cable:** seated at both ends (Pi Ethernet ↔ HVAC panel), with the port lights on.
5. **Check it's up:** from the church Wi-Fi open `http://192.168.1.94:8080/units`, or check
   `tailscale status` for `power-church-bms` showing online. The AT&T gateway device list
   should show MAC `b8:27:eb:e8:7a:14` at .94.
6. Still nothing? Plug an HDMI monitor into the Pi and take a photo of the screen for Johnny/Angel.

**If the SD card is dead (CORRECTED 2026-11-30):**
- **There is NO spare card in the booth.** The old Pi 4's SD card is gone. Don't go looking for it.
- **The fix is to rebuild a fresh card from Johnny's backup.** Pull the dead card (or bring the
  whole Pi 3 + its micro-USB power supply) to Johnny, along with a new **32 GB+ High Endurance**
  micro-SD card (SanDisk High Endurance / Samsung PRO Endurance). Johnny's Claude rebuilds it at
  home in about an hour using `pi-bms-bridge/deploy/NEW-PI-SETUP.md` plus his private backup
  (`~/PowerChurch-Pi-Backup/2026-10-15/` on his Mac). That backup holds the code, room settings,
  schedule, panel/dashboard/Wi-Fi passwords and the Tailscale identity, so the rebuilt card comes
  back as the same `power-church-bms` and the share to Johnny keeps working. The backup is
  **not** in this repo on purpose: it has passwords and the Tailscale key, and this repo is public.
- Room settings in the backup match 10/17. Anything changed after that gets re-set on the page.
- **If the Pi board itself is dead** (no red light with a known-good supply): any Pi 3/4/5 +
  Plan B. (The old Pi 4 board is dead, so it's no use.)

**After it's back online:** Angel's bot runs `sudo tailscale set --ssh=false` on the Pi
(after confirming Angel's key login works), then texts Johnny. Johnny then does the heater work.

## Update, 2026-12-01 (Angel's bot)

- **Pi is back.** The breaker feeding it was off. It booted 2026-12-01 08:57 AM Central and is online
  in Tailscale. Checked on the Pi: bridge, cf-hvac, tailscaled and ssh all active, panel
  192.168.1.123 answers on eth0, wlan0 up, `get_throttled` 0x0 (no low voltage), SD card mounts
  clean, disk 11% used. The Pi has no clock battery and its log started at 11/17 10:48 AM, so that
  is when it lost power. It cannot tell us who or what switched the breaker off.
- **Step 4 done:** `sudo tailscale set --ssh=false`. Regular OpenSSH now answers port 22 over
  Tailscale. Angel's laptop key login confirmed after the change.
- **Johnny, two things left on your side:**
  1. Accept the Tailscale share from your email. Your device does not show on the Pi yet.
  2. Your SSH key is NOT in `~/.ssh/authorized_keys` on the Pi (only two of Angel's keys are).
     Send Angel your public key and the bot adds it, or log in with the powerchurch password.
- The trycloudflare link changed when the Pi rebooted, so the old one is dead. Use Tailscale:
  `http://power-church-bms:8080/units` and `ssh powerchurch@power-church-bms`.
- `schedule.json` on the Pi is `enabled: false`, so the Pi is not driving any HVAC schedule.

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
