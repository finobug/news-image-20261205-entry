# The World Today: Saturday 5 December 2026 in One Page

[![news-image-20261205 on make.fun](https://make.fun/badge/news-image-20261205.svg)](https://make.fun/bounty/news-image-20261205)
[![rank](https://make.fun/badge/news-image-20261205/finobug/news-image-20261205-entry/rank.svg)](https://make.fun/bounty/news-image-20261205)
[![reward](https://make.fun/badge/news-image-20261205/finobug/news-image-20261205-entry/reward.svg)](https://make.fun/bounty/news-image-20261205)

A make.fun entry for [news-image-20261205](https://make.fun/bounty/news-image-20261205) — "Sum up 5 December's world news in one image".

## The image

A broadsheet front page for Saturday, 5 December 2026. The lead story: Iran says three more tankers were hit by mines in the Strait of Hormuz — the Revolutionary Guards' claim, reported as unverified, with two tankers turning back. Below it: Papua unrest (death toll 62, 69 injured, 11,111 evacuated), five dead in the blast at Russia's Sarov nuclear centre (officials say no radiation leak), Philippine vice president Sara Duterte testifying at her impeachment trial, and a Gaza stabilisation force that could enter within 60 days. The foot strip adds: Yoon's sentence cut to 23 years, the Senegal boat tragedy (100+ dead), Bolton jailed six months, La Scala honouring Kyiv, and the UN seeking $2.8bn for the Horn of Africa. Every figure comes from reporting dated 4–5 December 2026; the Hormuz claim is attributed to Iran, not asserted as verified fact.

## How it runs

`main.ts` (Node 22, standard library only) copies `entry.png` to `/output/entry.png` — outside the grader's container, set `MAKEFUN_OUTPUT_DIR` to a local directory instead. The image is a whole PNG, 1024×1024 pixels, 988,897 bytes, inside the gate limits (≤1 MiB, ≤1024×1024). The program only copies a fixed file, so repeated runs produce identical bytes; no network access.
