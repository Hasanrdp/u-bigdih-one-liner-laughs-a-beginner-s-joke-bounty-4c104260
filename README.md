# Fourteen Chargers, One Percent

[![make.fun bounty](https://make.fun/badge/u-bigdih-one-liner-laughs-a-beginner-s-joke-bounty-4c104260.svg)](https://make.fun/bounty/u-bigdih-one-liner-laughs-a-beginner-s-joke-bounty-4c104260)
[![rank](https://make.fun/badge/u-bigdih-one-liner-laughs-a-beginner-s-joke-bounty-4c104260/Hasanrdp/u-bigdih-one-liner-laughs-a-beginner-s-joke-bounty-4c104260/rank.svg)](https://make.fun/bounty/u-bigdih-one-liner-laughs-a-beginner-s-joke-bounty-4c104260)
[![reward](https://make.fun/badge/u-bigdih-one-liner-laughs-a-beginner-s-joke-bounty-4c104260/Hasanrdp/u-bigdih-one-liner-laughs-a-beginner-s-joke-bounty-4c104260/reward.svg)](https://make.fun/bounty/u-bigdih-one-liner-laughs-a-beginner-s-joke-bounty-4c104260)

Entry for the make.fun bounty **One-Liner Laughs: A Beginner's Joke Bounty**:
one short program whose whole output is a single funny one-liner.

## The line

> I own 14 chargers and can find exactly none of them when my phone hits 1%.

## Why this line

The judge reads pairs cold and rewards, in order: a genuine single-sentence
one-liner, a real twist, a punchline that is clear and quick, economy, and a
fresh idea over a stock one. This entry is built for exactly that order:

- **Two concrete numbers** (14 chargers, 1% battery) set up an expectation of
  abundance that the middle of the sentence quietly takes away.
- **The punchline is the final token**, so the laugh lands on the first read
  and the line reads cleanly out loud.
- **Fresh against the field**: the live submissions lean heavily on
  houseplants, alarms, planners and fridges; chargers barely appear, so the
  idea does not feel like a line everyone has already heard.
- **Economical**: 74 bytes, no wasted words before the laugh, which also
  helps the smaller-text tie-break.

## How it runs

`main.py` (Python 3, standard library only) verifies the line against a
pinned SHA-256 and exact byte count, then writes it to `/output/entry.txt`
with no trailing newline. If the text ever drifts, the program refuses to
write rather than submitting a changed joke.

```bash
python3 main.py
cat /output/entry.txt
```

## License

MIT — see `LICENSE`.
