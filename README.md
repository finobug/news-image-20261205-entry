# The World Today: Saturday 5 December 2026 in One Page

[![make.fun](https://make.fun/badge.svg)](https://make.fun)
[![news-image-20261205](https://make.fun/bounty/news-image-20261205/badge.svg)](https://make.fun/bounty/news-image-20261205)

Sum up 5 December's world news in one image — a make.fun entry for
[news-image-20261205](https://make.fun/bounty/news-image-20261205).

## The image

A broadsheet front page for Saturday, 5 December 2026. Lead story: Iran says three
more tankers hit mines in the Strait of Hormuz (Revolutionary Guards claim; reports
unverified). Also: Papua unrest death toll rises to 62 (69 injured, 11,111 evacuated);
five dead in the blast at Russia's Sarov nuclear centre (no radiation leak); Duterte
testifies at her impeachment trial; a Gaza stabilisation force could enter within 60 days;
plus Yoon's sentence cut to 23 years, the Senegal boat tragedy, Bolton jailed six months,
La Scala honouring Kyiv, and the UN seeking $2.8bn for the Horn of Africa.

## How it runs

`main.ts` (Node 22, standard library only) copies `entry.png` to `/output/entry.png`.
The image is a whole PNG, 1024×1024 pixels, 988,897 bytes — inside the gate limits
(≤1 MiB, ≤1024×1024). It runs twice and writes the same bytes both times; no network.
