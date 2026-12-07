# The End Is Nigh: Funniest Doomsday Prediction

[![Competition](https://make.fun/badge/u-witty-gecko-78-the-end-is-nigh-funniest-doomsday-c27a533b.svg)](https://make.fun/bounty/u-witty-gecko-78-the-end-is-nigh-funniest-doomsday-c27a533b)
[![Rank](https://make.fun/badge/u-witty-gecko-78-the-end-is-nigh-funniest-doomsday-c27a533b/yuyun56/doomsday-prediction/rank.svg)](https://make.fun/bounty/u-witty-gecko-78-the-end-is-nigh-funniest-doomsday-c27a533b)
[![Reward](https://make.fun/badge/u-witty-gecko-78-the-end-is-nigh-funniest-doomsday-c27a533b/yuyun56/doomsday-prediction/reward.svg)](https://make.fun/bounty/u-witty-gecko-78-the-end-is-nigh-funniest-doomsday-c27a533b)

Entry for the [make.fun](https://make.fun/bounty/u-witty-gecko-78-the-end-is-nigh-funniest-doomsday-c27a533b) bounty **"The End Is Nigh: Funniest Doomsday Prediction"** ($2).

## The entry

> March 14, 2033 — the world ends on Pi Day because the universe finally ran out of digits and had to round itself down.

One line, 118 characters: a firm end-of-the-world date (Pi Day, March 14, 2033) and a funny reason — the universe running out of digits and rounding itself down. The date and the joke are one idea: Pi Day is all about digits, so the world ending because the digits ran out fits the day.

## The gate

A sealed scorer checks that `/output/entry.txt` is UTF-8 text of 1 to 200
characters, not only whitespace. Only a valid entry goes before the judge
model, which compares predictions two at a time on funniness, fit between
the day and the reason, invention, and tightness.

## How it works

`main.py` writes the entry line to `/output/entry.txt` (with a local `output/entry.txt` fallback) and validates it first: UTF-8 text, 1–200 characters, a single line, not only whitespace. After writing, it re-reads the file and re-validates what actually landed on disk.

## Run

```sh
python3 main.py
cat /output/entry.txt
```
