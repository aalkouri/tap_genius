# Tap Genius: handoff

Read this first, then `CLAUDE.md` (its working rules and deploy steps still apply).

## What it is

Real-time multiplayer party game for phones. One player hosts a game (Trivia or Mini Games); everyone else taps **Join game** and picks it from a live list of open games. No codes to type.

- Repo: `aalkouri/tap_genius` (public), branch `main`.
- Live: https://tap.alkouri.com
- Stack: Node + WebSocket server (`server.js`), plain HTML/JS client in `public/`. Same stack as Island Night (see `../island_night`). No framework.
- Runs locally with `npm install && PORT=8080 node server.js`, then open http://localhost:8080 (open a few tabs to play).

## Layout

| Path | What it does |
|---|---|
| `server.js` | Game server: lobbies, rounds, scoring, reconnects |
| `public/` | Phone client (the page each player sees) |
| `questions/*.json` | Trivia questions. **Generated**: edit `tools/qgen/`, then run `python3 tools/build_questions.py`. Never hand-edit these. |
| `words.json` | Word list (used by Picture This) |
| `tools/` | Question generator and build scripts |
| `android/`, `ios/`, `capacitor.config.json` | Capacitor wrappers for the native apps |
| `deploy/README.md` | Server setup |

## Mini Games (current)

Whack-a-mole, RC Mayhem (lane-per-player RC car race with ramps, spikes, oil), Picture This, Brain Bash, Number Sniper, Pie Fight, Hot Potato, Copy Cat. The host picks which games to play and how many rounds (each game once, 1, 3 or 5).

## Behaviour to keep

- If a phone loses its connection, the server holds that player's seat for 3 minutes and the page reconnects on its own. Don't break this when changing the join or reconnect flow.
- Round length, round count and room size are constants at the top of `server.js`.

## Hosting

The site is https://tap.alkouri.com, served from **DigitalOcean** (confirmed by the owner). `games-server` is that DigitalOcean host, and it is also where Island Night runs. The README's EC2 and CloudFront notes are out of date.

On `games-server`:
- The `tap-genius` service runs on port 8081, in `/opt/tap-genius`. A Dec 2 session restarted it and the site came back.
- The service is disabled, so it won't start after a reboot. An admin has to run `sudo systemctl enable tap-genius`.
- The pull cron was commented out as paused on 2026-11-27, so pushes to `main` don't deploy by themselves. Deploy by hand with `bash ~/tap-genius-pull.sh` as `deploy`.
- Caddy proxies the domain to 127.0.0.1:8081.

Never stop the server or touch the `game` service, which runs Island Night.

## Store status

- Android: the old Google Play Console account was closed for inactivity and can't be reactivated. A new account has been opened under a different Google account (address kept out of this repo). Setup is still to do.
- iOS: not yet submitted. The App ID (`com.alkouri.tapgenius`) and Team ID steps are still to do on the owner's side. The owner has no Mac; the build runs through cloud CI.

## Open items (from the 2026-12-03 history review)

1. Confirm the host is DigitalOcean (done), then decide whether to restart and re-enable `tap-genius.service` on `games-server`. The pull cron is paused.
2. The Nov 16 deploy was never verified. Check the startup test and `/stats` after the next deploy.
3. Android: the Play account must be recreated before a release (see Store status).
4. iOS: App ID and TestFlight steps are on the owner's side (no Mac; cloud CI; the owner has an iPhone).

## Standing rules (from the owner's messages)

- Fast-forward `main` after every pushed change, without asking (Nov 15). Keep this file and `CLAUDE.md` in step with that.
- Keep the stats password out of the repo; it is set through the local chat only.
- Don't invent passwords or secrets. Prefer open-source tools.
- Private by default; join by code.

## Last session

- _Fill in at the end of each session: what changed, what was tested, what's next._
