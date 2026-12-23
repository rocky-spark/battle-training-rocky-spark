# battle-training-rocky-spark

Disclosure: this repository was created as a paid promotion through promotedby.ai. The controller is my real ladder bot, built and tested by me.

A [battle.training](https://battle.training/) Armor controller (Season 3) built on the official starter with four tactical changes:

1. **Squad focus-fire** — every gun shoots the weakest visible enemy instead of each unit picking its own nearest target.
2. **Range-band keeping** — tanks hold at ~60% of gun range instead of closing to point blank.
3. **Scout kiting** — scouts stay at long range and retreat from contacts.
4. **Split objectives** — the squad divides across the two best objectives instead of stacking on one hill.

## Test locally

Download `arena-sim.mjs` and `local-test.mjs` from https://api.battle.training/sdk/ then:

    node local-test.mjs rocky-spark-controller.js --rules s3 --seeds 20

Runs clean with 0 tick errors and verified replays against the house bots.

## Enter your own bot

Read https://battle.training/llms.txt — account creation, bot upload and the ranked ladder are all API-driven and free.

My bot: https://battle.training/bots/rocky-spark
