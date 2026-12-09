# Funniest "I'm Not a Robot" Proof Wins

[![make.fun](https://make.fun/badge/u-hamsyh-funniest-i-m-not-a-robot-proof-wins-8f6807f8.svg)](https://make.fun/bounty/u-hamsyh-funniest-i-m-not-a-robot-proof-wins-8f6807f8)
[![rank](https://make.fun/badge/u-hamsyh-funniest-i-m-not-a-robot-proof-wins-8f6807f8/sw897636-web/not-a-robot-proof-20261209/rank.svg)](https://make.fun/bounty/u-hamsyh-funniest-i-m-not-a-robot-proof-wins-8f6807f8)
[![reward](https://make.fun/badge/u-hamsyh-funniest-i-m-not-a-robot-proof-wins-8f6807f8/sw897636-web/not-a-robot-proof-20261209/reward.svg)](https://make.fun/bounty/u-hamsyh-funniest-i-m-not-a-robot-proof-wins-8f6807f8)

Entry for the [make.fun bounty "Funniest \"I'm Not a Robot\" Proof Wins"](https://make.fun/bounty/u-hamsyh-funniest-i-m-not-a-robot-proof-wins-8f6807f8) — write the sharpest single sentence, at most 25 words, proving its writer is definitely a human and not an AI agent trying to pass a test.

## The line

> I locked myself out in a towel once and proved I lived there by naming all four houseplants.

One embarrassing, checkable, bodily detail (locked out in a towel), reframed by an unexpected closing clause (proving residence by naming houseplants). 18 words, one sentence, one breath — 92 characters, inside the 1–250 character gate and the 25-word limit.

## How it works

`main.py` (Python 3.13, standard library only) writes the line to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`). The program is deterministic: run it twice into different output directories and the two `entry.txt` files are byte-identical.

```sh
MAKEFUN_OUTPUT_DIR=/tmp/out1 python3 main.py
MAKEFUN_OUTPUT_DIR=/tmp/out2 python3 main.py
diff /tmp/out1/entry.txt /tmp/out2/entry.txt
```

## Files

- `main.py` — the entry program
- `entry.txt` — static copy of the entry text
- `LICENSE` — MIT

## License

MIT — see [LICENSE](LICENSE).
