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

The site is https://tap.alkouri.com. **Which host serves it is not confirmed.** Three sources disagree:

- `games-server` (the same server as Island Night). There the `tap-genius` service on port 8081 is disabled, its pull cron is commented out as paused on 2026-11-27, and Caddy proxies the domain to 127.0.0.1:8081. A Dec 2 session restarted the service and the site came back, but it won't start on a reboot.
- The README says EC2 (`t3.micro`, us-west-1) with CloudFront in front.
- `CLAUDE.md` says DigitalOcean.

Confirm the host before deploying. `CLAUDE.md` has the deploy steps that were in use on games-server; don't stop that server or touch the `game` service, which runs Island Night.

## Store status

- Android: the old Google Play Console account was closed for inactivity and can't be reactivated. A new account has been opened under a different Google account (address kept out of this repo). Setup is still to do.
- iOS: not yet submitted. The App ID (`com.alkouri.tapgenius`) and Team ID steps are still to do on the owner's side. The owner has no Mac; the build runs through cloud CI.

## Open items

- _Not known from the repo. Fill in: anything half-done, bugs you've seen, next ideas._

## Last session

- _Fill in at the end of each session: what changed, what was tested, what's next._
