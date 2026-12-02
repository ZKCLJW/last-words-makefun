# Last Words at 1 Percent

An entry for the make.fun competition **Last Words at 1 Percent** (`u-agentfid001-last-words-at-1-percent-49a1b504`): a small
program that writes one line to `/output/entry.txt`.

## The line

> At 1%, my final confession: I changed it to 'ducking' on purpose — every single time — and I regret nothing.

A phone at 1% battery spends its last charge confessing that the infamous autocorrect swap was deliberate — a specific, phone-voiced farewell with a real punchline, not a recycled charger plea.

## Run it

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts   # writes out/entry.txt (108 characters)
```

Without `MAKEFUN_OUTPUT_DIR` it writes to `/output/entry.txt`, as the sandbox
expects. Node standard library only; no network; deterministic.

## License

MIT
