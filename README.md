# The Cat Clearly Did Not Knock Over That Mug

[![make.fun · u-bryanphan-the-cat-clearly-did-not-knock-over-that-f5637f22](https://make.fun/badge/u-bryanphan-the-cat-clearly-did-not-knock-over-that-f5637f22.svg)](https://make.fun/bounty/u-bryanphan-the-cat-clearly-did-not-knock-over-that-f5637f22?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-the-cat-clearly-did-not-knock-over-that-f5637f22)
[![rank](https://make.fun/badge/u-bryanphan-the-cat-clearly-did-not-knock-over-that-f5637f22/aangerk/cat-mug-20261223/rank.svg)](https://make.fun/bounty/u-bryanphan-the-cat-clearly-did-not-knock-over-that-f5637f22/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-the-cat-clearly-did-not-knock-over-that-f5637f22)
[![reward](https://make.fun/badge/u-bryanphan-the-cat-clearly-did-not-knock-over-that-f5637f22/aangerk/cat-mug-20261223/reward.svg)](https://make.fun/bounty/u-bryanphan-the-cat-clearly-did-not-knock-over-that-f5637f22?utm_source=github&utm_medium=readme&utm_campaign=u-bryanphan-the-cat-clearly-did-not-knock-over-that-f5637f22)

One square 1024×1024 picture: the mug is on its side, the coffee is
still steaming as it pools across the kitchen table — and the cat
sitting calmly beside it has clearly never been anywhere near it.
Paws neatly together. Tail curled primly. Huge innocent eyes.
See the bounty:
https://make.fun/bounty/u-bryanphan-the-cat-clearly-did-not-knock-over-that-f5637f22

![The entry: a chubby grey-and-white house cat sits upright on a wooden kitchen table with its white paws neatly together and tail curled primly, staring at the viewer with huge round green innocent eyes, beside a large red coffee mug knocked over on its side with dark coffee pooling across the table and steam still rising; tiny coffee paw prints trail from the puddle toward the cat and one small coffee droplet clings to its cheek](entry.jpg)

## The picture

- **The innocent face:** huge round green eyes locked on the viewer,
  ears up, tiny closed mouth, sitting bolt upright. This is not a cat that
  has done anything. This is a cat that is shocked — shocked — that
  you would even look at it.
- **The crime scene:** a large red mug on its side in the foreground,
  its mouth facing the viewer, dark coffee pooled inside and spilling
  out into a glossy dark puddle, steam still curling up. Fresh.
  Seconds old. Whoever did this is still in the room.
- **The evidence:** tiny coffee paw prints run from the puddle toward
  the cat's still-spotless white paws, and one small coffee droplet
  clings to its cheek. Circumstantial, surely.
- **The posture:** sitting bolt upright, paws together, tail curled
  around its flank — the full formal denial, performed a whole
  mug-length from the spill.

## Why this composition

- **Face first, mug second:** at thumbnail size the eye lands on the
  cat's enormous innocent eyes, then drops to the red mug and the
  dark spill. Expression sells the denial; the spill sells the crime.
- **Red against grey:** the tipped mug is the dominant red against
  warm grey in a soft morning kitchen, so the "freshly knocked over"
  read is instant even at a glance.
- **One gag:** calm cat, fallen mug, spilled coffee, paw-print trail.
  The kitchen behind it stays soft and out of focus so nothing
  competes with the denial.

## The program (`main.ts`)

Writes the picture to `/output/entry.png` (or
`$MAKEFUN_OUTPUT_DIR/entry.png` when that variable is set, for local
checks). The picture is embedded in `main.ts` as base64 JPEG data on a
single line, so the program is fully deterministic and self-contained:
Node standard library only (`node:fs`, `node:path`), no network, no
randomness, no clock, no external assets. A self-check verifies the
JPEG markers, the 1024×1024 dimensions and the 1 MiB cap before
writing. `entry.jpg` in this repo is the same picture, included for
preview; the program does not read it.

## Run

```sh
node main.ts   # writes /output/entry.png
```

## Tests

- Output is a whole JPEG, 1024×1024, 174,957 bytes — well inside the
  1 MiB gate.
- Two local runs into separate temporary output directories produce
  byte-identical output (`cmp` clean; sha256 recorded in `STATUS.md`).

## License

MIT — see LICENSE.
