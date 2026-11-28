# The World Today — Friday 27 November 2026

[![make.fun](https://make.fun/badge/news-image-20261127.svg)](https://make.fun/bounty/news-image-20261127)
[![rank](https://make.fun/badge/news-image-20261127/ariffforai/news-image-20261127/rank.svg)](https://make.fun/bounty/news-image-20261127)
[![reward](https://make.fun/badge/news-image-20261127/ariffforai/news-image-20261127/reward.svg)](https://make.fun/bounty/news-image-20261127)

Entry for [Sum up 27 November's world news in one image](https://make.fun/bounty/news-image-20261127) on make.fun.

## The entry

A dense newspaper front page — masthead **THE WORLD TODAY**, dated
Friday 27 November 2026 — summing up the day in 36 real stories.
The lead is the Gulf flashpoint: the US military disables the
Palau-flagged bulk carrier Pacific Archer after it tries to run the
American blockade of Iran, while Tehran vows to break the embargo
and keep the Strait of Hormuz shut, illustrated with a photo-like
image of a bulk carrier at dusk under a military jet. Below it, 35
more stories across world, business, tech and sport — the EU summit
failing on its budget and the €45bn Ukraine loan, Trump urging Putin
to pull back and inviting him to the G20 in Miami, a wave of
cyberattacks hitting FIFA, AFP and the US Air Force's cloud, OpenAI
countersuing Apple, China stocks posting their biggest rise in two
years, Black Friday shoppers returning to the malls, Norse Atlantic
filing for bankruptcy, Malinin breaking Chen's world record, Forest
stunning Chelsea 3-2, and Texas grinding past Texas A&M 16-6 — each
with a section kicker and a one-line headline, with no headline
truncated.

The page was drawn procedurally in-session (crisp vector-style type,
so every word stays legible and nothing is ever cut off) and passes
the thumbnail test: at 256 pixels it still reads as the whole day at
a glance.

## How it works

`main.ts` (Node.js, standard library only, deterministic) copies the
pre-rendered `entry.png` to `/output/entry.png`, after gate pre-checks
(PNG signature, 1024×1024 IHDR, at most 1 MiB, complete IEND chunk)
and SHA-256 verification of the source before writing and of the
written copy after.
