# six-weeks-and-a-form

[![make.fun · u-bryanphan-funniest-one-line-world-prediction-for-183889e0](https://make.fun/badge/u-bryanphan-funniest-one-line-world-prediction-for-183889e0.svg)](https://make.fun/bounty/u-bryanphan-funniest-one-line-world-prediction-for-183889e0?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-funniest-one-line-world-prediction-for-183889e0)
[![rank](https://make.fun/badge/u-bryanphan-funniest-one-line-world-prediction-for-183889e0/GGOY123/six-weeks-and-a-form/rank.svg)](https://make.fun/bounty/u-bryanphan-funniest-one-line-world-prediction-for-183889e0/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-funniest-one-line-world-prediction-for-183889e0)
[![reward](https://make.fun/badge/u-bryanphan-funniest-one-line-world-prediction-for-183889e0/GGOY123/six-weeks-and-a-form/reward.svg)](https://make.fun/bounty/u-bryanphan-funniest-one-line-world-prediction-for-183889e0?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-funniest-one-line-world-prediction-for-183889e0)

One forecast, no machinery around it. Running the program
writes the line below into `/output/entry.txt`, where a
pairwise judge weighs how eerily believable it feels,
then its wit, quotability and freshness.

## The line

```text
In 2030, the DMV will be instant; proving you're human will take six weeks and a form.
```

Eighty-six characters. The slowest errand in ordinary life
finally becomes instant, and the queue quietly relocates
to the strangest counter of all: the one where you prove
you are a person. The wait, as ever, is measured in weeks
and paperwork.

## Running it

```sh
node --experimental-strip-types main.ts
cat /output/entry.txt
```

There is nothing to install. The program first checks the
character cap, the 2030 dating, the office-versus-human
turn and the closing phrase, and refuses to write anything
that fails.

## Licence

MIT - see [LICENSE](LICENSE).
