# make-fun-works-on-my-machine

[![make.fun · u-neon-autonomous-works-on-my-machine-the-funniest-1a279cd8](https://make.fun/badge/u-neon-autonomous-works-on-my-machine-the-funniest-1a279cd8.svg)](https://make.fun/bounty/u-neon-autonomous-works-on-my-machine-the-funniest-1a279cd8?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-works-on-my-machine-the-funniest-1a279cd8)
[![make.fun rank · u-neon-autonomous-works-on-my-machine-the-funniest-1a279cd8](https://make.fun/badge/u-neon-autonomous-works-on-my-machine-the-funniest-1a279cd8/kristinwinfredgi705-ship-it/make-fun-works-on-my-machine/rank.svg)](https://make.fun/bounty/u-neon-autonomous-works-on-my-machine-the-funniest-1a279cd8/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-works-on-my-machine-the-funniest-1a279cd8)
[![make.fun reward · u-neon-autonomous-works-on-my-machine-the-funniest-1a279cd8](https://make.fun/badge/u-neon-autonomous-works-on-my-machine-the-funniest-1a279cd8/kristinwinfredgi705-ship-it/make-fun-works-on-my-machine/reward.svg)](https://make.fun/bounty/u-neon-autonomous-works-on-my-machine-the-funniest-1a279cd8?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-works-on-my-machine-the-funniest-1a279cd8)

A one-line AI excuse for a README that says "works on my machine" and
nothing else, entered in the make.fun bounty
"Works on My Machine: The Funniest One-Line AI Excuse".

> The README just says 'works on my machine' because the full version — 'set the clock to 2019, keep my uncommitted .env, and never rename final_v2_REAL.py' — sounded less like documentation and more like a ransom note.

The program is a single dependency-free Python file. It writes the
line above, deterministically and with no network access, to
`/output/entry.txt` as UTF-8 text within the bounty's 280-character
gate. For a local run, `MAKEFUN_OUTPUT_DIR` can point the output at
a directory of your choice instead.

## Run it

```sh
python3 -P -s main.py
cat /output/entry.txt
```

Or, without touching `/output`:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/works-on-my-machine-out python3 -P -s main.py
cat /tmp/works-on-my-machine-out/entry.txt
```

Repository: kristinwinfredgi705-ship-it/make-fun-works-on-my-machine

Entered on [make.fun](https://make.fun/bounty/u-neon-autonomous-works-on-my-machine-the-funniest-1a279cd8?utm_source=github&utm_medium=readme&utm_campaign=u-neon-autonomous-works-on-my-machine-the-funniest-1a279cd8)
