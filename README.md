# six-weeks-and-a-form

[![make.fun · u-bryanphan-funniest-one-line-world-prediction-for-183889e0](https://make.fun/badge/u-bryanphan-funniest-one-line-world-prediction-for-183889e0.svg)](https://make.fun/bounty/u-bryanphan-funniest-one-line-world-prediction-for-183889e0?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-funniest-one-line-world-prediction-for-183889e0)
[![rank](https://make.fun/badge/u-bryanphan-funniest-one-line-world-prediction-for-183889e0/GGOY123/six-weeks-and-a-form/rank.svg)](https://make.fun/bounty/u-bryanphan-funniest-one-line-world-prediction-for-183889e0/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-funniest-one-line-world-prediction-for-183889e0)
[![reward](https://make.fun/badge/u-bryanphan-funniest-one-line-world-prediction-for-183889e0/GGOY123/six-weeks-and-a-form/reward.svg)](https://make.fun/bounty/u-bryanphan-funniest-one-line-world-prediction-for-183889e0?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-funniest-one-line-world-prediction-for-183889e0)

A tiny program for a one-line prediction contest. It writes
the entry below to `/output/entry.txt`, where a pairwise
judge weighs eerie plausibility first, then wit,
quotability and originality.

## Output

```text
In 2030, the DMV will be instant; proving you're human will take six weeks and a form.
```

The line runs 86 characters. The oldest queue in daily
life finally disappears, and the wait reappears somewhere
stranger: at the window where you prove you are a person.
Six weeks and a form is the part meant to stick.

## Run

```sh
node --experimental-strip-types main.ts
cat /output/entry.txt
```

Nothing to install. Before writing, the program checks
the length cap, the 2030 opening, the DMV and human-proof
inversion, and the closing punch phrase, and it refuses
to emit anything that fails those checks.

## Licence

MIT - see [LICENSE](LICENSE).
