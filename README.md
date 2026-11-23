<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark-bg.svg">
    <img src="assets/logo-light-bg.svg" alt="HoldemForge" width="460">
  </picture>
</p>

<h3 align="center">Self-hosted Texas Hold'em club platform — complete source code</h3>

<p align="center">
  Multiplayer poker tables · private clubs · admin panels · one-command Docker deployment<br>
  Entertainment play only — no deposits, no withdrawals, no cash-out
</p>

<p align="center">
  <a href="#contact"><b>Contact us</b></a> ·
  <a href="https://holdemforge.com">Website</a> ·
  <a href="#whats-included">What's included</a> ·
  <a href="https://github.com/holdemforge/holdem-core">Open-source toolkit</a> ·
  <a href="README.zh-CN.md">中文</a>
</p>

---

## What it is

HoldemForge is a ready-to-deploy **Texas Hold'em platform for private clubs**. Players create clubs, invite friends and open tables; operators manage players, clubs and content from an admin panel. You get the full source code and deploy it on your own server with one script.

> **Entertainment only.** There is no wallet, deposit, withdrawal or cash-out anywhere in the system. Chips are scores on the table.

## Who it's for

| You are | You can use it to |
|---|---|
| A community or friend group running poker nights | Launch your own branded club app on your own server |
| A casual / social game studio | Start from a working multiplayer base and build your own features |
| A development agency | Rebrand it and deliver it to your clients |
| A developer learning real-time multiplayer | Study a complete Cocos Creator + Node.js + WebSocket game |

## Features

**Clubs** — create a club or join one by its ID; appoint admins and manage members; set the club name, avatar and announcement; only authorised members can open tables.

**Tables** — No-Limit Hold'em with blinds, buy-in range and seat count set per table; straddle; buy-ins approved by the club owner; time bank; spectating; table chat; rabbit hunting; Run It Twice; top-ups between hands; same-IP check when taking a seat; automatic reconnect after a dropped connection or when the app returns from the background.

**Players** — sign up by phone (international codes supported) or email with a verification code; password reset; profile, avatar and signature; hand history and career stats; notifications and a message centre.

**Operators** — super-admin panel (players, clubs, ads, website content, SMS / email providers, sign-up switches); sub-admin panel scoped to assigned clubs; two marketing websites.

**Five languages** — English, Simplified Chinese, Traditional Chinese, Japanese, Korean.

## Screenshots

### At the table

<p>
  <img src="assets/screenshots/table-your-turn.jpg" alt="Your turn: the action panel at a seven-player table" width="200">
  <img src="assets/screenshots/table-bet-sizing.jpg" alt="Bet sizing on the flop" width="200">
  <img src="assets/screenshots/table-facing-all-in.jpg" alt="Facing an all-in" width="200">
  <img src="assets/screenshots/table-two-pair-wins.jpg" alt="Two pair wins the pot" width="200">
</p>

### Clubs and lobby

<p>
  <img src="assets/screenshots/login.jpg" alt="Sign in" width="200">
  <img src="assets/screenshots/inbox.jpg" alt="Inbox" width="200">
  <img src="assets/screenshots/tables.jpg" alt="Live tables" width="200">
  <img src="assets/screenshots/stats.jpg" alt="Career stats" width="200">
</p>

## Built with

| Part | Technology |
|---|---|
| Player client | Cocos Creator + TypeScript (web / H5) |
| Game server | Node.js, real-time WebSocket |
| Admin panels, websites | Node.js |
| Data | MySQL, Redis |
| Deployment | Docker Compose — 8 containers, only the gateway is exposed |

## Deployment

- **One script.** `install.sh` generates every secret on first run, can obtain HTTPS certificates automatically and checks the installation at the end. Re-running it only rebuilds what changed.
- **No third-party keys in the code.** SMS and email providers are configured in the admin panel after deployment.
- **Change domains without rebuilding the client.** Server addresses are set at deploy time.
- **Rebrand in one place.** One setting for the platform name; images are replaced by name from a checklist.
- **Requirements:** a Linux server and a domain name. Step-by-step instructions are in the included deployment guide.

## What's included

- Full source code: player client, game server, super-admin and sub-admin panels, two websites
- One-command deployment package with empty database schema
- Deployment guide, rebranding checklist, open-source licence list
- A clean source snapshot — no test data, no third-party keys

Pricing, licensing and support: [get in touch](#contact).

## Open source

[**holdem-core**](https://github.com/holdemforge/holdem-core) — an open-source Texas Hold'em toolkit from HoldemForge for TypeScript: hand evaluation (~20 million hands per second, verified on all 133,784,560 seven-card hands), exact equity, side-pot settlement and unbiased shuffling. MIT licensed.

## What this is not

- It contains no real-money features, and none are offered.
- We don't sell it for gambling, and we don't help anyone use it that way. Buyers are responsible for complying with the laws where they operate.

## About

HoldemForge is an independent studio that builds poker software — this platform, its deployment tooling and the open-source toolkit above.

## Contact

- Email: [hello@holdemforge.com](mailto:hello@holdemforge.com)
- Telegram: [@holdemforge](https://t.me/holdemforge)
- Website: [holdemforge.com](https://holdemforge.com)

We'll reply within 24 hours.
