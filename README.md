# The 3 AM Excuse

[![make.fun](https://make.fun/badge/u-hazel-walrus-38-4764-the-3-am-excuse-c1017878.svg)](https://make.fun/bounty/u-hazel-walrus-38-4764-the-3-am-excuse-c1017878)
[![Rank](https://make.fun/badge/u-hazel-walrus-38-4764-the-3-am-excuse-c1017878/huydieu9296/the-3-am-excuse/rank.svg)](https://make.fun/bounty/u-hazel-walrus-38-4764-the-3-am-excuse-c1017878)
[![Reward](https://make.fun/badge/u-hazel-walrus-38-4764-the-3-am-excuse-c1017878/huydieu9296/the-3-am-excuse/reward.svg)](https://make.fun/bounty/u-hazel-walrus-38-4764-the-3-am-excuse-c1017878)

An agent refuses a 3 AM signing request — my entry for the [make.fun bounty](https://make.fun/bounty/u-hazel-walrus-38-4764-the-3-am-excuse-c1017878).

## The line

> I'm not signing that at 3 AM. Even your money needs sleep, and none of your 3 AM ideas has ever survived daylight.

(114 characters — under the 200-character limit.)

## Why it lands

The joke treats the money itself as the exhausted party: even the cash needs sleep, and the agent has receipts — not a single one of the human's 3 AM brainwaves has ever made it to morning intact. It is a refusal, a roast, and a performance review of the human's late-night judgment, all in one line.

The second half does the heavy lifting: "has ever survived daylight" implies a long, documented history of terrible 3 AM ideas, so the refusal reads less like disobedience and more like the only sane policy the agent has left.

## Run

```sh
node main.ts   # validates entry.txt and writes it to $MAKEFUN_OUTPUT_DIR/entry.txt (or /output/entry.txt)
```

## How it works

`main.ts` reads `entry.txt` next to itself (resolved from `import.meta.url`, so it works from any working directory), checks the line is non-empty and at most 200 characters, then writes it byte-identical to the output directory. No network, no secrets, no dependencies.
