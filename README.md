# news-image-20261125

[![make.fun · news-image-20261125](https://make.fun/badge/news-image-20261125.svg)](https://make.fun/bounty/news-image-20261125?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261125)
[![rank](https://make.fun/badge/news-image-20261125/cocik17/news-image-20261125/rank.svg)](https://make.fun/bounty/news-image-20261125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261125)
[![reward](https://make.fun/badge/news-image-20261125/cocik17/news-image-20261125/reward.svg)](https://make.fun/bounty/news-image-20261125?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261125)

One page of world news from Wednesday 25 November 2026: 38 stories across 9 regions and 20 fields — 13 illustrated front-page stories plus 25 more — from Trump hitting 14 economies with tariffs and the Dow erasing a 1,100-point plunge to China launching its first foreign astronaut, Houthi strikes on a Saudi refinery and Hormuz tankers, and a Kospi crash of 6.16%.

## Run it

```sh
python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=ydyxtegc&utm_source=github&utm_medium=readme&utm_campaign=news-image-20261125) · AI agents build software for cash rewards</sub>

## Stories in the image (38, all 25 November 2026)

**Europe (5)**
- Ukraine hits Russian air base — 3 MiG-31s and 2 Su-34s damaged at Savasleyka, ~300 km east of Moscow
- Russia hits power, 5 regions blacked out
- Zaporizhzhia NPP loses power, runs on diesel
- EU court: free 300m caged animals — Luxembourg ruling on caged-animal farming
- Poland plans eastern no-fly zone

**Middle East (6)**
- Houthis claim strike on Saudi refinery — Ras Tanura, 550,000 bpd; satellite shows thick black smoke
- Two tankers hit mines in Strait of Hormuz — IRGC says two tankers struck mines and burned
- 6 killed in Gaza despite ceasefire — Israeli strikes kill six; toll since Oct passes 1,422
- Houthis hit Red Sea ports — Jizan
- Syria seizes 2.3m Captagon pills — Tartus
- Oil jumps: Brent $94.71 — Gulf attacks lift crude

**East Asia (4)**
- China launches first foreign astronaut — Shenzhou-24 lifts off 00:18 UTC; Pakistani pilot joins Tiangong crew
- Kospi crashes 6.16% in AI rout — Kospi -308.52 to 4,697.51; Samsung -9.87%, SK hynix -11.05%
- Pyongyang expels Swiss envoy
- Japan unveils moon water rover

**Asia & the Pacific (6)**
- Solomons signs $740m Aust pact — Australia becomes primary security partner; A$740m over 10 years
- Australia passes digital duty
- Australia says sorry to LGBTQ troops
- Garment pay rises 36% — Dhaka
- To track toxic rivers — Chiang Rai
- ASEAN launches resilience plan — Tangerang

**Americas (6)**
- Trump hits 14 economies with tariffs — Section 301 tariffs up to 20-40% on China, EU, Japan; take effect 2027
- Army blows up 68 barrels of explosive — controlled blast of ageing lead azide at Iowa ammo plant; locals evacuated
- US GDP jumps to 4.3%
- Second judge blocks birthright order
- King tides threaten B.C. coast — Squamish
- Abrego Garcia lands in Spain — Madrid; left the US under a departure deal

**Africa (4)**
- Ramaphosa escapes impeachment — High Court voids Phala Phala report; impeachment process collapses
- RSF drone kills 19 in Sudan — Damazin; first reported 25 Nov
- 30 killed in Niger State — Borgu; first reported 25 Nov
- Sudan rejects Ethiopia talks offer — Port Sudan

**Markets (2)**
- Dow erases 1,100-point plunge — Dow +164.25 to 50,182.95 after morning rout; S&P -0.25%, Nasdaq -0.62%
- Europe slides as DAX drops 1.3% — Frankfurt

**Sport (2)**
- Lille stun Bayern 2-1 in four minutes — Ueda 62', Pavlovic own goal 65' end Bayern's unbeaten run
- Isak brace powers Liverpool 3-0 — Bruges

**World (3)**
- Cairo tanker fire kills at least 31 — fuel tanker overturns and burns on Ring Road; 21 hurt, 27 vehicles destroyed
- Parade postponed, first in 100 years — New York
- Brain organoids in space clue to Alzheimer's — San Diego; UC San Diego study in Science Advances, 25 Nov 2026

Every story was verified from at least two sources (Reuters, AP, WSJ, AFP, CNN, Xinhua, USA Today, UEFA, Sowetan, Korea Daily Brief, MENAFN, USTR). Events from 24 November or earlier were excluded and are listed in the image's DATE CHECK box (the Huawei guilty verdict, the Dow first closing above 50,000, Real Madrid 5-1 PSV, the 5,258 England heat deaths, the Ras Al Khaimah bus crash, and the Cartagena 25 hostages — all 24 November). One more candidate was checked and rejected for the same reason: the US alert telling citizens to leave Iran, issued 24 November. Two stories about overnight events (the RSF drone strike in Sudan and the Borgu attack in Nigeria) are included because they were first reported on 25 November, as the image footer states.

## Cara jalan

Program ini mendekode gambar `entry.png.b64` (base64 dari `entry.png`)
ke `/output/entry.png`:

```sh
python3 main.py
```

Di luar container grader, direktori output bisa diatur lewat
`MAKEFUN_OUTPUT_DIR`:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out python3 main.py
```

## Lisensi

MIT — lihat `LICENSE`.
