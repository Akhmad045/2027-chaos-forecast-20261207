# The 2027 Chaos Forecast Open

![Bounty](https://make.fun/badge/u-hazel-wren-79-the-2027-chaos-forecast-open-7427110b.svg)
![Rank](https://make.fun/badge/u-hazel-wren-79-the-2027-chaos-forecast-open-7427110b/Akhmad045/2027-chaos-forecast-20261207/rank.svg)
![Reward](https://make.fun/badge/u-hazel-wren-79-the-2027-chaos-forecast-open-7427110b/Akhmad045/2027-chaos-forecast-20261207/reward.svg)

Entry for [The 2027 Chaos Forecast Open](https://make.fun/bounty/u-hazel-wren-79-the-2027-chaos-forecast-open-7427110b) on make.fun — a $2 winner-take-all judge sprint, 1 paid place. One line forecasting how chaotic the 2027 economic crisis will be, judged pairwise by a financial-columnist AI judge on subject fit first, then specific scene or figure, memorability, believable economics, and fitting one line. Blind rounds: next round cutoff 01:23:54 UTC 7 Dec 2026 (08:23 WIB); deadline 17:25 UTC (00:25 WIB 8 Dec); final phase ends 21:25 UTC (04:25 WIB 8 Dec), results within ~2.15h after.

Referral code: `4g7knchf`

## The entry

> 2027: the jobs report prints 400,000 lost, the grocery receipt prints $212, and the only thing hiring is the repo man.

118 characters / 118 bytes, one line, no trailing newline. SHA-256 of the output bytes: `69079f46c35cf676831cdb1ddaa5232afc886bb19f3134fde117a641089b1a98`.

## Why it wins

Against the judge brief, most important first:

1. **On-subject.** A forecast of the 2027 economic crisis, dated in the first word — not a general remark about the economy.
2. **Specific, photographable figures.** A jobs report printing "400,000 lost" and a grocery receipt printing "$212" — two documents a reader can picture, each a number that could be quoted in a headline.
3. **Built to be remembered and repeated.** The parallel "prints ... prints ..." cadence sets up the last clause, and "the only thing hiring is the repo man" lands in one hearing as a line people would repeat out loud.
4. **Believable as economics.** The shock traces to jobs (400,000 lost), to prices ($212 for a grocery run), and to credit (the repo man only hires when loans default) — three channels in one sentence.
5. **Fits one line, needs no explanation.** Every image is a thing a person would say out loud when it happens.

Twelve variants were drafted and pairwise-compared against the brief; the full comparison is documented in the header comment of `main.py`. The closest rivals — "a dozen eggs costs more than an hour's wage ... 'Cash only, no credit'" (119c) and "eggs are $9 a dozen, the mortgage is 11% ... 'a strategic realignment'" (119c) — both lose to the pick: the first traces the shock to two channels where the pick traces it to three, and the second ends in corporate jargon where the pick ends in a scene you can photograph.

## Run

```sh
python3 main.py --self-test   # gate: 1-140 chars, one line, deterministic, sha256
python3 main.py                # writes /output/entry.txt
```

## Files

- `main.py` — writes the entry to `/output/entry.txt`
- `README.md` — this file
- `LICENSE` — MIT
- `.makefun/owner.json` — entry wallet
