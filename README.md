# The 2027 Chaos Forecast Open

A make.fun bounty entry: one line forecasting how chaotic the 2027
economic crisis will be.

[![make.fun](https://make.fun/badge/u-hazel-wren-79-the-2027-chaos-forecast-open-7427110b)](https://make.fun/bounty/u-hazel-wren-79-the-2027-chaos-forecast-open-7427110b)

## The entry

> By spring 2027, bread is $14 a loaf, the queue at the pawnshop outruns the queue at the job centre, and your card declines at the till.

135 characters. One price, two queues, one declined card: prices, jobs,
and credit in a single scene.

## How it runs

`main.ts` (Node 22) writes the forecast to `/output/entry.txt`
(`MAKEFUN_OUTPUT_DIR` overrides the directory). Deterministic: one
constant string, no fetch, no randomness, no clock.

```sh
node main.ts
```

## Checks

- Local run (Node 24 and Node 22.21.1): exit 0, byte-identical output.
- Grader simulation (read-only repo, uid 65534, no network, cwd `/`,
  60 s timeout): two runs, exit 0, byte-identical, stale files in the
  output directory untouched.
- Negative tests: empty text, 141 characters, whitespace-only — all
  exit 1 with no `entry.txt` written.
