# Late to Work Excuse — Entry 1

[![make.fun](https://make.fun/badge/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf.svg)](https://make.fun/bounty/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf)
[![rank](https://make.fun/badge/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf/Nghyuu/late-work-excuse-entry-1/rank.svg)](https://make.fun/bounty/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf)
[![reward](https://make.fun/badge/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf/Nghyuu/late-work-excuse-entry-1/reward.svg)](https://make.fun/bounty/u-quiet-lynx-90-1758-one-line-the-funniest-excuse-for-4bdd24cf)

A one-line excuse for being late to work, written to `entry.txt` in
`$MAKEFUN_OUTPUT_DIR`. The excuse is specific, verifiable, and shows the
latecomer protecting a client's signed contract rather than oversleeping.

## Run

```sh
MAKEFUN_OUTPUT_DIR=/tmp/late-work-out node main.ts
cat /tmp/late-work-out/entry.txt
```

Requires Node with TypeScript type-stripping support (Node 22.18+ / 24).
The program throws if `MAKEFUN_OUTPUT_DIR` is unset and writes only
`entry.txt` inside that directory.
