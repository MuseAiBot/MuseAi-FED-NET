<div align="center">


## Screenshots

![MuseAi FED-NET watchdog](assets/promo-watchdog.png)

![MuseAi FED-NET signal loop](assets/signal-loop.gif)

# MuseAi-FED-NET
![FED NET hero banner](assets/hero.svg)

> Inter FED NET — Easy Tether is the pipe, Muse is the operator: start, watch, heal, and share a phone-to-PC connection.
![Muse AI](https://img.shields.io/badge/Muse%20AI-7c5cfc?style=for-the-badge)
![museai](https://img.shields.io/badge/museai-7c5cfc?style=flat-square)
![FedPromptly](https://img.shields.io/badge/FedPromptly-fedpromptly.com-ff7a59?style=flat-square)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
</div>
---

# Inter FED NET

Inter FED NET separates the **pipe** from the **operator**. Easy Tether is the pipe: it creates the phone-to-PC connection. Muse is the operator: it starts the pipe, verifies that the internet really works, watches it, heals bounded failures, and—only when configured—shares the connection through FED NET.

## Diagrams

![Pipe vs operator](images/pipe-vs-operator.png)

![The three jobs](images/three-jobs.png)

![Watchdog decision flow](images/watchdog-flow.png)

## The three jobs

1. **Start** — connect the phone, launch Easy Tether, wait for the adapter, and prove the internet works.
2. **Watchdog** — check the connection every minute, restart it at most twice after a drop, and stop with a timestamped report if it still fails.
3. **Share** — keep the gateway closed by default, admit only allowlisted guests, and enforce the configured forwarding and bandwidth rules.

## The live-test limit

Muse can write, review, and diagnose this code from logs, but cannot live-test tethering here. Live proof requires Git-FED on his Windows PC, with his Android phone connected by USB, Easy Tether installed, administrator access available, and the required virtual network adapter present. The checklist in `tests/live-test-checklist.md` is the source of truth for that test.

No install steps are included here; see `docs/setup.md`.


## Gallery

![banner-signal-field.png](assets/banner-signal-field.png)

![promo-closed-by-default.png](assets/promo-closed-by-default.png)

![watchdog-flow.png](images/watchdog-flow.png)
