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

The live server is `games-server` (see `CLAUDE.md` for the deploy steps). Tap Genius runs as the `tap-genius` systemd service on port 8081, in `/opt/tap-genius`, behind CloudFront for HTTPS and WebSockets. Island Night runs on the same server as the `game` service: never stop the server or touch that service.

Note: the README says the host is EC2 (`t3.micro`, us-west-1), but `CLAUDE.md` says DigitalOcean. Confirm which is current before relying on either.

## Store status

- Android: the old Google Play Console account was closed for inactivity and can't be reactivated. A new account has been opened under a different Google account (address kept out of this repo). Setup is still to do.
- iOS: not yet submitted. The App ID (`com.alkouri.tapgenius`) and Team ID steps are still to do on the owner's side. The owner has no Mac; the build runs through cloud CI.

## Open items

- _Not known from the repo. Fill in: anything half-done, bugs you've seen, next ideas._

## Last session

- _Fill in at the end of each session: what changed, what was tested, what's next._
