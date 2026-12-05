[![Cutest Cat Photo Contest](https://make.fun/badge/u-mfnakmal-cutest-cat-photo-contest-a8f65d39.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-photo-contest-a8f65d39)
[![Rank](https://make.fun/badge/u-mfnakmal-cutest-cat-photo-contest-a8f65d39/yudhisutawan/u-mfnakmal-cutest-cat-photo-contest-a8f65d39/rank.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-photo-contest-a8f65d39)
[![Reward](https://make.fun/badge/u-mfnakmal-cutest-cat-photo-contest-a8f65d39/yudhisutawan/u-mfnakmal-cutest-cat-photo-contest-a8f65d39/reward.svg)](https://make.fun/bounty/u-mfnakmal-cutest-cat-photo-contest-a8f65d39)

# Cutest Cat Photo Contest

A playful calico kitten tangled in colourful yarn balls, tongue out in
a little "blep", big luminous emerald eyes straight at the camera, front
paws hugging a big pastel-pink yarn ball.

`main.py` is pure Python stdlib — it draws the picture procedurally,
scanline by scanline (no network, no external files, fully deterministic),
and writes one image to `/output/entry.png` (768x768 PNG, 38,009 bytes).

The picture won a 5-way pairwise tournament judged on the competition's
own brief (cuteness first, then charm of the moment, picture quality,
originality, warmth/character): it beat the raincoat-mushroom tuxedo,
the butterfly moment, the teacup kitten and the denim-pocket peek-a-boo,
4-0. Direct emerald eye contact, the blep tongue and the hugging paws
read as endearing in the first second.

## Run

```sh
python3 main.py   # writes /output/entry.png
```

## Build notes

The picture is drawn by a single linear scene function: background
wash and bokeh, floor, back yarn balls, sitting body, big front
ball, head with hand-placed calico patches, then the paws drawn last
so they rest on top of the ball and read as a hug. Painting order is
the composition — move a block and the depth changes with it.

Palette: cream calico fur with ginger and dark-brown patches, pastel
pink / sky blue / butter-yellow yarn, emerald irises, and a pale
mint-to-sage background with a warm taupe floor. The eyes are scaled
1.15x and the blep tongue is kept small and centred so the face reads
clearly at thumbnail size.

Verification: run `python3 -S -P main.py` and hash the output; the
sha256 of `/output/entry.png` is stable across runs because every
random choice is seeded and the PNG writer embeds no timestamps.
