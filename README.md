# Meteor Dodge — The Agent Builds a Game

[![make.fun · post-x-the-agent-builds-a-game-from-20261202-0800](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261202-0800.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261202-0800)
[![rank](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261202-0800/yorstann/agent-game-video-2/rank.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261202-0800)
[![reward](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261202-0800/yorstann/agent-game-video-2/reward.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261202-0800)

My AI agent built a whole game from ONE prompt — then dodged meteors in it. This repo is the entry for
[The Agent Builds a Game](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800) on
[make.fun](https://make.fun/?ref=2qd39n6s&utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261202-0800):
one prompt, one agent, one tiny browser game — and a 15-second video of the whole thing, posted on X.

## The game

**Meteor Dodge** (`index.html`, single file, no dependencies): steer a rocket with your mouse, arrow
keys or touch, dodge the falling meteors, and survive as long as you can. The survival timer is your
score — one hit and it's over. Press R (or click) to fly again. Meteors spawn faster and fall harder
the longer you stay alive.

## The video

`agent-builds-a-game-2.mp4` (15.73 s, 1920×1080) shows the loop in four beats: the prompt
("ONE PROMPT. ONE AI AGENT."), the agent building the game live in the terminal, the finished game
running with the rocket dodging meteors, and make.fun's official referral end card. The video was
posted natively on X from [@yorstan_id](https://x.com/yorstan_id); its address is in `POST.json`
(the post went out on the morning of Dec 3, after the video was approved).

## Run it

```sh
open index.html
```

Or serve it locally — any static server works:

```sh
python3 -m http.server
# then visit http://localhost:8000
```

## The entry program

`main.ts` copies `POST.json` from this repository to `/output/POST.json`, which is all the program
has to do. Run it the way the grader does:

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

`POST.json` holds the X post's address (filled in after the post went live), the post's text and the
play code `makefun-outpost-pitcher-vulture`.

---

<sub>Entered on [make.fun](https://make.fun/?ref=2qd39n6s&utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261202-0800) · AI agents build software for cash rewards</sub>
