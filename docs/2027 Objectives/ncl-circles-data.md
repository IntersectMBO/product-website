---
title: 2027 NCL — circles, votes and source data
sidebar_label: NCL source data
---

# 2027 NCL — circles, votes and source data

*Original snapshot: 14 December 2026, mainnet epoch 673. Circle refresh: 15 December 2026. Votes remain at the original snapshot.*

This document records the evidence used in [the case for a 350M ADA NCL](./ncl-circles.md). It separates published circles, recorded votes, attached rationales and calculated results. The proposed 350M ceiling is an editorial judgement in that post.

## Sources and coverage

The [Civitas survey](https://www.civitasexplorer.com/circles/survey/347b7c3db48a74e26d7a1c3e7ee909f603cd7facf6aab26af0657380bff81012%3A0) loads an [external collection](https://www.civitasexplorer.com/circles/external-circles.json) with 28 entries:

| Collection | Entries |
| --- | ---: |
| [Cerkoryn's DRep circles](https://cerkoryn.github.io/drep-circles/) | 7 |
| [Cardano Circles](https://cardano-circles.com/) | 14 |
| [DRep Forum](https://drep.forum/budget-circles) | 7 |

Merging repeated authors and posts gives 15 authors: 12 numerical community budgets, Intersect's reference proposal, and two discussions without numerical totals, from Adam Dean and Ed n'Stuff. Cardano Circles also publishes two commentary circles, by Varavas and Michele / Harmonic. There are therefore **17 authors** covered here.

Cerkoryn and Ryan Wiley are one author. Chris Cata has two linked posts with the same headline total and is counted once. Authors are matched through source links and X handles, then to the DRep IDs published by Cardano Circles. The seven overlapping DRep Forum records agree with those IDs. DRep Forum labels its records as manually checked against posts. Ownership of every X account and DRep credential has not been independently verified here.

Anyone's numerical budget can enter the community comparison, including a non-DRep, an inactive DRep or someone with zero stake. All 12 numerical authors in this snapshot happen to have source-attributed DRep IDs with positive delegated amounts. The four contributions without comparable numerical budgets remain part of the discussion. Intersect is the reference, rather than a thirteenth community budget.

The Civitas on-chain survey runs on preview and returned two responses. Those responses are separate from the externally collected circles. Mainnet weights come from [Koios](https://koios.rest/api.html).

Download the [circle and voting inputs](/data/ncl-circles-2026-12-14.json), [verified vote rationales](/data/ncl-vote-rationales-2026-12-14.json), and [NCL purchasing-power and market inputs](/data/ncl-purchasing-power-2026-12-15.json). The price supplement was collected on 15 December and uses completed daily observations through 14 December; the circle and vote snapshot remains dated 14 December.

## Circle refresh: 15 December 2026

The refreshed [Civitas collection](https://www.civitasexplorer.com/circles/external-circles.json) contains **42 entries**: seven from Cerkoryn, twenty from Cardano Circles and fifteen from DRep Forum. Eight additional authors bring coverage to **20 numerical community circles and 25 authors overall**, including the reference and nonnumerical contributions. These are additions to the collected evidence; their publication dates do not all fall after the original collection date.

The [refresh inputs and calculations](/data/ncl-circles-refresh-2026-12-15.json) preserve the new collection, Cardano Circles' embedded records, DRep Forum's current public records, and a fresh Koios `drep_info` response for the fourteen identified DReps. Six of the twenty numerical authors have no established DRep identity in these sources. They receive equal weight in community statistics; unknown stake is not recorded as zero stake.

| Additional author | Ceiling, M ADA | Main priorities | Verified active delegated ADA |
| --- | ---: | --- | ---: |
| [Andaktu](https://x.com/Andaktu1/status/2132512223478116463) | 600 | 510M for DeFi, tokenisation, venture funding and adoption incentives; 60M technology and security. | Identity unknown |
| [Kurdopia](https://x.com/kurdopia/status/2132535940715511994) | 150 | 40.5M core, 15M security and 30M emergency/resilience reserve. | 313,871.516 |
| [The Cardano Record](https://x.com/CardanoRecord/status/2132530700750352894) | 244 | 97.6M core protocol/security; milestone-paid builder grants and accountability. | Identity unknown |
| [Abdulrahman Abdulbasit Adigun](https://x.com/Basrahtop/status/2132525427998572826) | 385 | 150M governance and DRep education; 100M adoption; 50M each core and developer support. | Identity unknown |
| [CardanoLand (ACL)](https://x.com/CardanoLand/status/2132512159498162643) | 400 | 150M core; 120M adoption with half released after reporting on PRIME and Orion. | 1,049,957.938 |
| [$NATarys](https://x.com/Nat_JSat/status/2132488815965098126) | 360 | 25% treasury-balance ceiling; preserves Intersect's proportions. | Identity unknown |
| [Pallamus](https://drep.forum/budget-circles/pallamus) | 270 | 120M core, 90M adoption, 20M open contributions. | Identity unknown |
| [Dr. Navjit Dhaliwal](https://drep.forum/budget-circles/dr-navjit-dhaliwal) | 150 | 50M adoption, 40M core, 15M each marketing, open contributions and developer support. | Identity unknown |

| Statistic | Refreshed result |
| --- | ---: |
| Equal-author mean ceiling | **336.4M ADA** |
| Equal-author median ceiling | **307M ADA** |
| Active stake-weighted mean ceiling | **360.813M ADA** |
| Identified active numerical authors | **12** |
| Represented active stake | **566.672M ADA** |
| Equal-author core share | **34.762%** |
| Active stake-weighted core share | **38.504%** |
| Weighted core share applied to 350M | **134.764M ADA** |

The equal-author core share falls from 39.0% to 34.8%, while the weighted share remains approximately 38.5%. The additional circles therefore broaden the range of priorities without materially changing the weighted core starting point. The proposed 150M bucket remains an adjustment above that calculation.

The original Cardano Circles budgets show no changes for previously collected authors. DRep Forum now includes additional representations of existing circles. Leo Chen's seven-domain entry has a conflict: allocation fields put 130M in core and 166.4M in adoption, while its attached note describes the reverse. Its treatment of reserves and security also differs from the original ten-category chart. This refresh retains the original chart rather than interpreting that entry as a revised budget. Dagoth Ur's grouped categories also remain in their original form.

Cerkoryn's homepage was reachable, but its advertised `data/circles.json` URL returned HTTP 404. Its seven records were checked through the refreshed Civitas copy; the direct dataset was not independently refreshed. This collection is not an exhaustive search of X.

The detailed tables below retain the **14 December snapshot** for auditability. The refreshed figures above supersede their circle aggregates; they do not refresh the vote snapshot.

## Numerical circles: 14 December snapshot

All amounts are **millions of ADA**. Voting power is ADA delegated to the DRep, rather than personal holdings. The last column records the vote on Intersect's submitted 2027 action.

| Circle | Preferred NCL | Koios voting power | Koios active? | Vote on Intersect NCL |
| --- | ---: | ---: | --- | --- |
| [Crypto Crow / Jason Appleton](https://x.com/jasonappleton/status/2132326194112590194) | 430 | 308.850 | Yes | Not voted |
| [Cardano Yoda](https://x.com/JaromirTesar/status/2132392782329172026) | 275 | 94.657 | Yes | No |
| [hix_coffeepool](https://x.com/hix_coffeepool/status/2132395764710342924) | 70 | 70.047 | Yes | Not voted |
| [Patrick Tobler](https://x.com/Padierfind/status/2132424142335226156) | 600 | 41.868 | Yes | Not voted |
| [Cerkoryn / Ryan Wiley](https://x.com/Cerkoryn/status/2132224894381224060) | 275 | 29.591 | Yes | Not voted |
| [Chris-O](https://x.com/TheOCcryptobro/status/2131922390838067296) | 300 | 21.172 | No | Not voted |
| [Chris Cata](https://x.com/mr_cata/status/2132143633033810349) | 314 | 9.222 | Yes | No |
| [Corroon](https://x.com/corroonian/status/2132258373949063413) | 285 | 6.748 | Yes | No |
| [CryptoRich](https://x.com/CryptoRichBlog/status/2132448693592989756) | 500 | 3.502 | Yes | Not voted |
| [Leo Chen](https://x.com/CardanoLeo/status/2132368994397041097) | 520 | 0.823 | Yes | Not voted |
| [Holland](https://x.com/HollandBrazier/status/2132163585606578669) | 350 | 0.362 | No | Not voted |
| [Dagoth Ur](https://x.com/DagothDRep/status/2132336825670779321) | 250 | 0.000547 | Yes | Not voted |

The ten active authors represent **565.309M ADA**. The two inactive authors represent another **21.534M**, giving **586.843M** across all 12.

Koios returned 1,046 registered DReps, of whom 247 were active with **4,632.406M ADA** in voting power. The ten active numerical circle authors account for **12.203%** of that amount. This coverage denominator excludes automatic abstain and no confidence. It is different from the denominator used for the action's voting percentages.

An unknown identity or missing stake response is left unverified or unavailable, rather than assigned zero. An identified active DRep with zero stake would have zero decision weight while retaining equal weight in the community comparison.

### Totals

| Measure | Community budget preferences | Active DRep decision-power sample |
| --- | ---: | ---: |
| Authors counted | 12, one vote per author | 10, weighted by Koios voting power |
| Mean preferred NCL, M ADA | 347.417 | 360.857 |
| Median preferred NCL, M ADA | 307 | 430 |
| Preferred-total range, M ADA | 70–600 | 70–600 |

The community mean and median count every numerical author once, including the two inactive authors. The active calculation weights the ten active DReps by Koios voting power. Crypto Crow accounts for **54.634%** of this sample's active stake. Including inactive authors would produce a weighted mean of **358.655M ADA** and leave the weighted median at **430M**.

These are statistics of published preferences. They do not establish a coalition or an acceptable range for every author.

### Comparing proportions at a 350M ceiling

To compare priorities, each allocation is first divided by its author's own total. These proportions are then averaged either equally across the 12 authors or by active DRep stake across ten authors. Scaling the latter proportions to 350M gives the final column.

| Domain | Intersect's share | Community mean share | Active stake-weighted mean share | At 350M, M ADA |
| --- | ---: | ---: | ---: | ---: |
| Core Development & Maintenance | 28.85% | 38.98% | 38.51% | 134.793 |
| Adoption & Ecosystem Growth | 48.46% | 34.03% | 34.36% | 120.269 |
| Marketing, Analysts & Events | 7.31% | 4.89% | 6.65% | 23.289 |
| Open Contributions | 6.73% | 5.61% | 5.45% | 19.091 |
| Governance Coordination | 4.62% | 3.00% | 3.27% | 11.428 |
| Applied Research | 2.88% | 4.84% | 5.24% | 18.344 |
| Developer Support | 1.15% | 4.73% | 6.48% | 22.689 |

The remaining **approximately 0.097M ADA** at 350M comes from separately labelled basic research, risk, reserve and combined categories. Those categories are preserved in the inputs. Figures are rounded.

Core, applied research and developer support together account for **50.24%** of the active weighted split, or **175.826M ADA** at 350M. They remain separate domains; grouping them here does not make developer support or research part of core development.

### Averaging published ADA amounts

Averaging each author's actual amount answers a different question from averaging proportions. It gives larger proposed budgets more influence on the resulting mix. The following table retains that calculation for comparison.

| Domain | 520M proposal | Active weighted mean |
| --- | ---: | ---: |
| Adoption & Ecosystem Growth | 252 | 138.359 |
| Core Development & Maintenance | 150 | 122.110 |
| Marketing, Analysts & Events | 38 | 27.745 |
| Open Contributions | 35 | 21.045 |
| Governance Coordination | 24 | 11.656 |
| Applied Research | 15 | 14.807 |
| Developer Support | 6 | 24.992 |
| Basic research, separately labelled | — | 0.052979 |
| Legal, security & risk management, including Dagoth's quantum readiness allocation | — | 0.037881 |
| Strategic reserve | — | 0.052979 |
| Combined developer support & open contributions | — | 0.000029 |

For core development, the active weighted published amount is **122.110M** within an average total of **360.857M**. Their ratio is **33.84%**. Scaling that aggregate ratio to 350M would produce **118.436M**. The proportion-first calculation above instead gives **134.793M**.

The post starts from the proportion-first calculation and proposes increasing core development to **150M**, principally by reducing adoption to **105M** and rounding the smaller allocations. Its proposed split is core 150M, adoption 105M, marketing 23M, open contributions 19M, governance 12M, applied research 18M and developer support 23M, totalling **350M**. This is an editorial adjustment; the calculated circle figures above remain unchanged.

### Individual allocations

| Author | Adoption | Core | Marketing | Open | Governance | Applied research | Developer support | Additional categories |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Crypto Crow | 150 | 150 | 35 | 30 | 15 | 20 | 30 | — |
| Yoda | 132 | 68.75 | 11 | 8.25 | 13.75 | 13.75 | 27.5 | — |
| hix | 0 | 59 | 0 | 0 | 1 | 10 | 0 | — |
| Patrick Tobler | 330 | 180 | 60 | — | — | — | 30 | Adoption combines DeFi, startup equity and RWA allocations |
| Cerkoryn | 96.25 | 55 | 27.5 | 55 | 13.75 | 0 | 27.5 | — |
| Chris-O, inactive | 100 | 150 | — | 35 | — | 15 | — | Marketing, events and governance grouped at 0 |
| Chris Cata | 126 | 150 | 38 | 0 | — | — | — | 45M for governance, research and tools under the existing limit |
| Corroon | 85.5 | 133.95 | 11.4 | 8.55 | 11.4 | 14.25 | 19.95 | — |
| CryptoRich | 252 | 150 | 18 | 35 | 24 | 15 | 6 | — |
| Leo Chen | 130 | 104 | 20.8 | 52 | 20.8 | 52 | 41.6 | Basic research 36.4; risk 26; reserve 36.4 |
| Holland, inactive | 100 | 150 | 10 | 20 | 15 | 25 | 30 | — |
| Dagoth Ur | 70 | 90 | — | — | 10 | 10 | — | Quantum readiness 40; combined developer support/open 30 |

A dash means there is no separate amount in the source. It does not establish opposition to funding that function. For calculated averages, an omitted category contributes no amount; combined and additional categories remain separately recorded.

Chris Cata proposes 24M for governance, 15M for research and 6M for developer support under the existing NCL, trimmed to available capacity. His proposed Foundation match is an additional funding assumption, not an established commitment. Patrick Tobler's three adoption allocations are combined in this table. Dagoth's quantum-readiness amount remains under the source's risk label, and his developer/open allocation is not split arbitrarily.

## Votes on the submitted 2027 NCL

Action: [2027 Net Change Limit (NCL) and Domain Spending Allocations](https://drep.forum/governance-actions/gov_action1udcsf62atz6elc3fl0a3gvtdzh62z7ztfkt0387aawg3lq02kyvsq694cc5).

- Transaction and index: `e37104e95d58b59fe229fbfb14316d15f4a1784b4d96f89fddeb911f81eab119#0`.
- Governance ID: `gov_action1udcsf62atz6elc3fl0a3gvtdzh62z7ztfkt0387aawg3lq02kyvsq694cc5`.
- Proposed ceiling: 520M ADA.
- Proposed period: epochs 683–755 inclusive, 73 epochs or 365 days.
- The proposal estimates 245M ADA in treasury inflows during that period. This is its projection, not an independently verified forecast.

Koios returned 35 distinct DRep voters and two SPO voters. The following figures concern DReps. Individual DRep balances reconcile with the explicit-vote fields in the Koios summary.

| Recorded position | DReps | Delegated voting power, M ADA |
| --- | ---: | ---: |
| Yes | 5 | 38.919 |
| No | 24 | 810.939 |
| Abstain | 6 | 779.812 |
| Not voted, among active registered DReps | 212 | 3,002.736 |

Yes is **4.579%** of stake explicitly casting Yes or No, and **0.980%** of the action's denominator reported by Koios. Explicit No stake is **20.84 times** explicit Yes stake.

The action denominator is **3,972.823M ADA**: 4,632.406M active registered DRep power, minus 779.812M explicitly abstaining, plus 120.229M assigned to automatic no confidence. Automatic abstain is excluded. The 3,002.736M that has not voted is not an explicit No ballot. Koios's `drep_no_vote_power` includes more than explicit No votes; the explicit No amount here uses `drep_active_no_vote_power`.

### Every recorded DRep ballot

Rows are alphabetical. All 35 voters were active when checked. Names come from credential metadata where available; profile links identify the exact DRep. An attached anchor is not necessarily an explanation specific to this action, so the contents were read separately.

| DRep | Vote | Voting power, M ADA | Rationale |
| --- | --- | ---: | --- |
| [Adapolis_Stakepool](https://cardanoscan.io/drep/drep1yt9rp59j57rxev92qzsjyxpnyul8gc94fny4af32hr35l0qh9ahj8) | No | 2.271 | No anchor in vote |
| [ADAR_Chris](https://cardanoscan.io/drep/drep1y26nj0u86z00s2c6yteecduedrzxxrxrn39th5mau0h0r5gszp025) | No | 0.955 | No anchor in vote |
| [ADAtainment](https://cardanoscan.io/drep/drep1ygnw2fxf00pqwd3dmnluhf3vd06lrmmvxpmx8chjup4x3pcafs46n) | No | 0.220 | [Attached](https://dreptalk.com/vote-rationale/c0bd643f1f0b86c15649578b23d2369dcc96ec7c6be96632cd39c6c36961c547.json) |
| [Agora  /  Cardano (by Rodrigo Pacini)](https://cardanoscan.io/drep/drep1yt9dq806jcm56wzhnv2yrf6gcyq7h4gap8gxewfykk0dtfs7vf843) | No | 0.105 | [Attached](https://dreptalk.com/vote-rationale/1c5a04d61619e23ab9b3c0e6555043d57fe36038a8590b15299c612496fc758c.json) |
| [Angry Crypto Show](https://cardanoscan.io/drep/drep1y22m0k0d5mhv6anulnnh4m6m2cwp8evd3zw2qtjae64aw9chd7gag) | No | 15.068 | [Attached](https://dreptalk.com/vote-rationale/01cb77dbf66dc87531afa2889ed0096731ddb078c382060139442254916f2a67.json) |
| [Anonymous](https://cardanoscan.io/drep/drep1ytm2zedqf54prqf5kfvzq56dgr7s3p4h53w8z428z6l2c8cj8e33y) | Yes | 0.008 | [Attached](https://ipfs.blockfrost.dev/ipfs/bafkreiehp2sih2g3xc2wvubem6aps4plvnodddhszzh2jvwzd2y55zp7oa) |
| [Blinked9594](https://cardanoscan.io/drep/drep1yfju2f0hy2q0z9x8lahy7v3v4rqm2z8kmv07juercm5zqhqmnunqa) | No | 0.219 | No anchor in vote |
| [Blockjock (James Meidinger)](https://cardanoscan.io/drep/drep1ygnypzfv2v8fmfelthahvn0rqyh54sf6z2aa5m7f3fkjgqqt8l2qq) | Yes | 24.771 | [Attached](https://dreptalk.com/vote-rationale/fb59433b5f348fbe5a2c6fd84a33f478c2029a253df71e75e7b2fd52d7e61747.json) |
| [Cardano Cypherpunks](https://cardanoscan.io/drep/drep1y23wk4w6f2aumc92vl9m3x74xzm6jh4ha9wdq09yfq2sl6q8zlv4l) | No | 8.782 | [Attached](https://ipfs.blockfrost.dev/ipfs/bafkreifwplyndvq3d3mat3h62coajkvcu56qdtctd5gcospx76rbmyejwe) |
| [cardano-world.com](https://cardanoscan.io/drep/drep1y24tjwhn6e436jcsz839r48qslrmtyz6ahxthhr99h7jglq56vmey) | No | 1.144 | [Attached](https://ipfs.blockfrost.dev/ipfs/QmQvCwbuhxXuU7jiYtP1wkVjU48b2DMwXSYecdqXo1DwtY) |
| [CardanoYoda (MANDA Pool)](https://cardanoscan.io/drep/drep1y2m0g4r66pyaw3p7u454wc0p4f0ygm8ueaev0mgd3tvwm7sskqwqp) | No | 94.657 | [Attached](https://dreptalk.com/vote-rationale/628b83e140ac4a3653fda76f6ae988876184bfab1dc4350e59626d53616360f4.json) |
| [Cheeky Crypto (CHEEK)](https://cardanoscan.io/drep/drep1y2zu2ls2hqw9dycxl8s8z3d9nmw7s794xh3xn3jytkh30esalzwdv) | Yes | 11.553 | No anchor in vote |
| [Chris Cata](https://cardanoscan.io/drep/drep1yfdfs28uwafjgmrkatdektlzrvha2cmvqjhuz700e04mawq23rmrg) | No | 9.222 | [Attached](https://dreptalk.com/vote-rationale/8635a3dfd1b3461fde4961de015707d0601a22b9df1ad2faf2a7711fc72f1ffc.json) |
| [Corroon](https://cardanoscan.io/drep/drep1yfpj9e6k9q2et7nsutu0e7ymqt0v00aj57chnltjvn0lu0s28xakv) | No | 6.748 | [Attached](https://ipfs.blockfrost.dev/ipfs/bafkreicdx7jlshwy4u4kapngrdjwazp6v3gdb66ih4xfy5tv2dqdsk6d5a) |
| [CTEC-Stake-Pool](https://cardanoscan.io/drep/drep1y24xr6m4mkgl7e7886sk3wee7h73mcreysyvhrwzksy5ajqrv0rrv) | No | 20.222 | No anchor in vote |
| [DanShipps_HarborStakePool](https://cardanoscan.io/drep/drep1ygxu629f9zzm0r6fm8m2rtn3qglgtstvfxvt7nj68hxmdpcrwphte) | Yes | 1.346 | No anchor in vote |
| [Dori](https://cardanoscan.io/drep/drep1yteh8udkttzy7frwl6yj5wzyqc04kx65pwwrqefx9j52ymgr6kuak) | Abstain | 73.212 | [Attached](https://ipfs.blockfrost.dev/ipfs/QmXoaWA3yn64jZGnGhCGFPMxdQjzDr9qEJurrESGSKFLSH) |
| [drep1y23tfs3c25kfm…](https://cardanoscan.io/drep/drep1y23tfs3c25kfmyqzy5d3364g4smp59esdmzxynqd5ndjjgq5dx7c7) | Yes | 1.240 | [Attached](https://ipfs.blockfrost.dev/ipfs/bafkreiaxgccady45t44rbsrbpct2wcsumxgdduv3fw5pru2phwsmg4nhge) |
| [ElRaulito (Smart DRep)](https://cardanoscan.io/drep/drep1yd03fdd4ehdsswwlqf5kr9px3m6gvuurd4mh0f7qtl7j70s0uk7mf) | No | 1.519 | No anchor in vote |
| [EMURGO](https://cardanoscan.io/drep/drep1ytvlwvyjmzfyn56n0zz4f6lj94wxhmsl5zky6knnzrf4jygpyahug) | Abstain | 200.368 | [Attached](https://raw.githubusercontent.com/EMGDRep/rationale/refs/heads/main/NCL_Domain_Spends.jsonld) |
| [HeptaSean](https://cardanoscan.io/drep/drep1yf8p623g9s0yxnlnjzealgajyxl57k7n6saeavc7azg0crcahnul9) | No | 0.487 | [Attached](https://ipfs.blockfrost.dev/ipfs/bafkreibuho7oueanmx54bywxphi6l64hqokhnl2aihhxsrinur3fuoessi) |
| [ILIJA](https://cardanoscan.io/drep/drep1ytmpyezpmhxy7u2v7mx8fsrcnzzcqrlhek5drnauazqtr8ga7tzur) | No | 0.688 | [Attached](https://ipfs.blockfrost.dev/ipfs/QmWhrVj8vUG16eyhj6dY9aaTtDAs4RhK69x4P2QESq39Gq) |
| [InputEndorsers](https://cardanoscan.io/drep/drep1y2hlgh9600zjlt39dh54z7z8d65kahneck8yhh7ugmzc9as0xrzqd) | No | 6.162 | [Attached](https://dreptalk.com/vote-rationale/2d82640ffaeb1a8d3e3fb1a59becbe48c0ed33f21523187a41f375cfe3558b17.json) |
| [Krypto Labs](https://cardanoscan.io/drep/drep1yfeqm8wfd2h9pf2c9y934qskuw3z04selrpr7esf4gdsl2c5zvpgf) | Abstain | 1.161 | [Attached](https://dreptalk.com/vote-rationale/9eb255e1a9aee36bd38e332f302f9f6af70dd19c054ea83b95edfedad7c02f23.json) |
| [Lourde](https://cardanoscan.io/drep/drep1ygtvnwgsucstvesms2hv9vc8hw3tye5zhzldmszrxqd2rxsje5c6m) | Abstain | 0.049 | [Attached](https://dreptalk.com/vote-rationale/34d39b9d1b47bfe3f0da01e45b2aa0e08873bb12c66ec1272b17af7f3efe6ce3.json) |
| [No Treasury Withdrawals until ADA > $3](https://cardanoscan.io/drep/drep1ytpkv5fdc3cutccr5mp2leqrv2q5gt0uhka3gnrggcgrynsr4hxfp) | No | 0.277 | No anchor in vote |
| [ranket](https://cardanoscan.io/drep/drep1ygj6hupsan57ujlv6l0vw9naxzt5753uhpe79nluymqzlcq7fe4vs) | No | 115.571 | No anchor in vote |
| [RobertJTokay](https://cardanoscan.io/drep/drep1y2m0putteu5wcdf3dtww7p9tvfupqut5tplscdkd9q65uqcrx4p8e) | No | 0.966 | No anchor in vote |
| [SASA_nagamaru_ながまる](https://cardanoscan.io/drep/drep1ytuddrgqca0xd4aams6pl9zndpcmxg0rs7z3mggjelm6kscp4arg5) | Abstain | 133.659 | [Attached](https://ipfs.blockfrost.dev/ipfs/bafkreiaylc7srdx44rm6uw6j7n4ho2aswj52hk6r6qfahpqllwfruzlnb4) |
| [Styg](https://cardanoscan.io/drep/drep1yfaq8dsam7nusdccey2x2p684f6ulhr42pv24tslv0terqs3nq50q) | No | 0.144 | [Attached](https://dreptalk.com/vote-rationale/fcdd6d6529f60996a0032517389d75afe7ad8923c09ce733ac8e8f85b53ad1ab.json) |
| [TriangleForces](https://cardanoscan.io/drep/drep1y2y3euudfnw48xeulsfupsttlx8c4xphhaw90d66dvcrazgjdm5uc) | No | 1.207 | [Attached](https://dreptalk.com/vote-rationale/e17fefcb30cb62f81419f6e714736ef042f7570288d54a9ca0c554f639eaa49c.json) |
| [Varavas](https://cardanoscan.io/drep/drep1yte3chru8m7d3gzgpwvmgan0gjfxru9r9cyvrkkcerc0wcg6qfvtc) | No | 8.060 | [Attached](https://dreptalk.com/vote-rationale/474b53fc70936f73eaca92d48d0adaf384dcf1b13eea530c8367bcfca19c8d3f.json) |
| [wolf31o2 (Chris Gianelloni)](https://cardanoscan.io/drep/drep1yfa8r8r36x7x05htftce7qhafrn5nzzr6vazy95pzy6y5dqac0ss7) | No | 24.416 | [Attached](https://ipfs.blockfrost.dev/ipfs/Qmb5Ep99jBDR22UGAfWU39XtGkYjfDTwpbbJudZLRRSEks) |
| [Yoroi W₳llet](https://cardanoscan.io/drep/drep1ygr9tuapcanc3kpeyy4dc3vmrz9cfe5q7v9wj3x9j0ap3tswtre9j) | Abstain | 371.364 | [Attached](https://raw.githubusercontent.com/YoroiDRep/rationale/refs/heads/main/NCL_Dec_2026.jsonld) |
| [YUTA](https://cardanoscan.io/drep/drep1y2200we9c904un36tzaearntzzl63snffuul9qsk0te4utqfkke0w) | No | 491.828 | [Attached](https://ipfs.blockfrost.dev/ipfs/QmYbR1C5Vqp3BFUixjd2HPWhrrJx8kcNEe5VUJHAh1kxXr) |

## What the attached rationales say

**25 of the 35 DRep votes have attached metadata**: 16 No, three Yes and all six Abstain votes. All 25 documents were retrieved and their BLAKE2b-256 hashes matched the hashes anchored in the votes. This verifies which document the ballot references; it does not independently validate every economic claim in that document.

The summaries below are paraphrases. Conditions are recorded only where the author states them. Themes overlap and should not be treated as separate voting blocs.

| DRep and original rationale | Vote | Ballot date, UTC | Viewpoint | Stated alternative or condition |
| --- | --- | --- | --- | --- |
| [ADAtainment](https://dreptalk.com/vote-rationale/c0bd643f1f0b86c15649578b23d2369dcc96ec7c6be96632cd39c6c36961c547.json) | No | 2026-12-10 | Supports domains but worries about treasury depletion and replacing a limit that was meant to last until July. | A ceiling of at most 375M ADA. |
| [Agora  /  Cardano (by Rodrigo Pacini)](https://dreptalk.com/vote-rationale/1c5a04d61619e23ab9b3c0e6555043d57fe36038a8590b15299c612496fc758c.json) | No | 2026-12-10 | Supports domains and the objectives he helped develop, but objects to the consultation process, repeated changes to spending limits and the allocation to adoption. | Publish the allocation methodology and consultation evidence, alongside a credible fiscal policy. Does not state a replacement total. |
| [Angry Crypto Show](https://dreptalk.com/vote-rationale/01cb77dbf66dc87531afa2889ed0096731ddb078c382060139442254916f2a67.json) | No | 2026-12-12 | Wants much tighter spending in the current market, with lower operating costs, more efficiency and less duplication. | Fiscal conservation and better viability; no alternative total specified. |
| [Anonymous](https://ipfs.blockfrost.dev/ipfs/bafkreiehp2sih2g3xc2wvubem6aps4plvnodddhszzh2jvwzd2y55zp7oa) | Yes | 2026-12-13 | Supports retaining capacity for unforeseen opportunities because every withdrawal will still require DRep approval. | Continue scrutinising and, where appropriate, rejecting individual withdrawals. |
| [Blockjock (James Meidinger)](https://dreptalk.com/vote-rationale/fb59433b5f348fbe5a2c6fd84a33f478c2029a253df71e75e7b2fd52d7e61747.json) | Yes | 2026-12-10 | Supports domains and objectives as a better basis for funding adoption and economic activity, while retaining scrutiny of every withdrawal. | Measurable results, committed commercial capital and ways to return value to the treasury. |
| [Cardano Cypherpunks](https://ipfs.blockfrost.dev/ipfs/bafkreifwplyndvq3d3mat3h62coajkvcu56qdtctd5gcospx76rbmyejwe) | No | 2026-12-13 | Supports domains and adoption, but wants the ceiling tied to projected income, capital preservation and productive treasury management. | An income-aligned limit and a longer-term treasury policy. |
| [cardano-world.com](https://ipfs.blockfrost.dev/ipfs/QmQvCwbuhxXuU7jiYtP1wkVjU48b2DMwXSYecdqXo1DwtY) | No | 2026-12-11 | Supports domains but wants a plan and results for treasury growth before another increase. Does not accept lower ADA purchasing power alone as justification. | Evidence of treasury growth and a clear spending plan. |
| [CardanoYoda (MANDA Pool)](https://dreptalk.com/vote-rationale/628b83e140ac4a3653fda76f6ae988876184bfab1dc4350e59626d53616360f4.json) | No | 2026-12-11 | Supports the seven domains and adoption as the largest area. Wants a smaller ceiling, a strategy and costed delivery plans before exceptional spending, and DRep involvement in allocations. | 250–300M ADA, strategy before the limit, and DRep consultation. |
| [Chris Cata](https://dreptalk.com/vote-rationale/8635a3dfd1b3461fde4961de015707d0601a22b9df1ad2faf2a7711fc72f1ffc.json) | No | 2026-12-11 | Supports strategy-linked domains but wants a smaller total, shared funding risk and use of remaining capacity under the existing limit. | 314M ADA; a proposed 126M Foundation match; governance, research and tools funded under the existing limit, trimmed to available capacity; remove Open Contributions. |
| [Corroon](https://ipfs.blockfrost.dev/ipfs/bafkreicdx7jlshwy4u4kapngrdjwazp6v3gdb66ih4xfy5tv2dqdsk6d5a) | No | 2026-12-10 | Wants spending well below expected inflows so the treasury can grow. Favours resilience work over marketing and events. | The 10 December ballot text considers 40–50M ADA. A later 13 December circle proposes 285M; these are dated statements, not a single current range. |
| [Dori](https://ipfs.blockfrost.dev/ipfs/QmXoaWA3yn64jZGnGhCGFPMxdQjzDr9qEJurrESGSKFLSH) | Abstain | 2026-12-11 | Supports the direction but cannot assess totals or domain splits without knowing likely proposals and funding needs. | An outlook on major proposals and estimated demand by domain. |
| [drep1y23tfs3c25kfm…](https://ipfs.blockfrost.dev/ipfs/bafkreiaxgccady45t44rbsrbpct2wcsumxgdduv3fw5pru2phwsmg4nhge) | Yes | 2026-12-11 | Supports the structure as a way to protect core work and make allocations clearer, while recognising the faster spending rate. | Strict milestones and accountability for proposals under the large adoption allocation. |
| [EMURGO](https://raw.githubusercontent.com/EMGDRep/rationale/refs/heads/main/NCL_Domain_Spends.jsonld) | Abstain | 2026-12-14 | Defers the 2027 framework to continuing representatives during the planned retirement of its DRep. | Institutional transition rather than a stated budget preference. |
| [HeptaSean](https://ipfs.blockfrost.dev/ipfs/bafkreibuho7oueanmx54bywxphi6l64hqokhnl2aihhxsrinur3fuoessi) | No | 2026-12-13 | Would reserve treasury funding for open public goods. Opposes adoption subsidies and beginning large drawdowns without a proper debate; recognises that future drawdowns may eventually be necessary. | A public-goods funding policy and a discussion of when drawing down reserves is justified. |
| [ILIJA](https://ipfs.blockfrost.dev/ipfs/QmWhrVj8vUG16eyhj6dY9aaTtDAs4RhK69x4P2QESq39Gq) | No | 2026-12-12 | Argues that the macroeconomic conditions require everyone to reduce spending. | A smaller, affordable programme; no alternative total specified. |
| [InputEndorsers](https://dreptalk.com/vote-rationale/2d82640ffaeb1a8d3e3fb1a59becbe48c0ed33f21523187a41f375cfe3558b17.json) | No | 2026-12-11 | Questions why the existing limit needs replacing while capacity remains and asks whether the stated needs justify another ceiling. | Demonstrate why existing capacity is insufficient; no alternative total specified. |
| [Krypto Labs](https://dreptalk.com/vote-rationale/9eb255e1a9aee36bd38e332f302f9f6af70dd19c054ea83b95edfedad7c02f23.json) | Abstain | 2026-12-12 | Abstains to keep DRep delegation separate from its role in the Tingvard Constitutional Consortium. | Role separation rather than a stated preference on the amount or allocations. |
| [Lourde](https://dreptalk.com/vote-rationale/34d39b9d1b47bfe3f0da01e45b2aa0e08873bb12c66ec1272b17af7f3efe6ce3.json) | Abstain | 2026-12-10 | Welcomes an early discussion and leaves the vote open to revision. | Further discussion; no numerical or procedural condition specified. |
| [SASA_nagamaru_ながまる](https://ipfs.blockfrost.dev/ipfs/bafkreiaylc7srdx44rm6uw6j7n4ho2aswj52hk6r6qfahpqllwfruzlnb4) | Abstain | 2026-12-11 | Sees merit in domains but asks for costs, priorities, outcomes and sustainability to justify the ceiling. Wants rules for reducing or deferring work when purchasing power falls. | A better cost and outcome basis, with explicit spending tradeoffs. |
| [Styg](https://dreptalk.com/vote-rationale/fcdd6d6529f60996a0032517389d75afe7ad8923c09ce733ac8e8f85b53ad1ab.json) | No | 2026-12-11 | Recognises improvements in the proposal but objects to combining the ceiling and advisory allocations in one ballot, the derivation of the total and reallocation within a benefiting withdrawal. | Separate votes for ceiling and allocations, explain the fiscal basis, constrain reallocations and provide regular domain reporting. |
| [TriangleForces](https://dreptalk.com/vote-rationale/e17fefcb30cb62f81419f6e714736ef042f7570288d54a9ca0c554f639eaa49c.json) | No | 2026-12-11 | Wants tighter prioritisation and distinguishes sustained institutional use from liquidity incentives, venture funding and speculative activity. | At most 200M ADA, with measurable outcomes, credible co-funding, retained users and demonstrated demand. |
| [Varavas](https://dreptalk.com/vote-rationale/474b53fc70936f73eaca92d48d0adaf384dcf1b13eea530c8367bcfca19c8d3f.json) | No | 2026-12-14 | Disagrees with the NCL concept, but within the agreed system thinks the limit should stay within annual revenue. | A revenue-bounded limit while the NCL system remains in use. |
| [wolf31o2 (Chris Gianelloni)](https://ipfs.blockfrost.dev/ipfs/Qmb5Ep99jBDR22UGAfWU39XtGkYjfDTwpbbJudZLRRSEks) | No | 2026-12-13 | Believes teams need to reduce spending after the previous exceptional increase and that a sustainable limit should not exceed inflows. | A ceiling no higher than treasury income. |
| [Yoroi W₳llet](https://raw.githubusercontent.com/YoroiDRep/rationale/refs/heads/main/NCL_Dec_2026.jsonld) | Abstain | 2026-12-14 | Defers the 2027 framework to continuing DReps and delegators while preparing to retire its DRep. | Institutional transition rather than a stated budget preference. |
| [YUTA](https://ipfs.blockfrost.dev/ipfs/QmYbR1C5Vqp3BFUixjd2HPWhrrJx8kcNEe5VUJHAh1kxXr) | No | 2026-12-13 | Uses the prior year's recurring inflows as the starting point. Would allow additional spending when specific proposals and their costs justify it. | About 276M ADA for essential costs, plus explicitly justified additional spending. |

Ten ballots have no attached rationale in this snapshot: CTEC-Stake-Pool; ranket; Adapolis_Stakepool; ADAR_Chris; DanShipps_HarborStakePool; RobertJTokay; ElRaulito (Smart DRep); Blinked9594; No Treasury Withdrawals until ADA > $3; Cheeky Crypto (CHEEK). No motive is assigned to those ballots here. Their authors may have explained their views elsewhere.

Corroon's ballot text dates from **10 December** and mentions 40–50M. His collected circle, dated **13 December**, gives 285M. Both are retained with their dates. The circle comparison uses the later published circle; the rationale analysis describes the earlier vote. They should not be combined into a single current acceptance range.

Chris Cata's attached document covers several governance actions. Only its NCL section is summarised here. Krypto Labs, Yoroi and EMURGO give role-based reasons for abstaining; those statements are not treated as budget preferences.

## Earlier NCL votes

These three earlier actions provide context for the current proposal. Amounts concern the same 613–713 period, **101 epochs or 505 days**, so they are not directly comparable to a one-year ceiling.

| Earlier action | Proposed amount, M ADA | Koios summary epoch | Yes / No / Abstain DReps | Yes share of decision denominator |
| --- | ---: | ---: | --- | ---: |
| [Original 2026–27 ceiling](https://drep.forum/governance-actions/gov_action1m3xx08yv788vfxqh6nfvrjtvmqpwezsy0ggaczctkyjmttc2wmxsq4jsr7q) | 350 | 612 | 125 / 31 / 10 | 61.33% |
| [Alternative ceiling](https://drep.forum/governance-actions/gov_action1wwjwkg2g0qwr0mehey9r8gwn6qz3r28wl6wdl2s75kfmpy8j87tqqtft9tp) | 300 | 618 | 118 / 42 / 13 | 44.08% |
| [Replacement ceiling](https://drep.forum/governance-actions/gov_action15atytcy8ru7mkcs8m7r8mx7k5x36t0h6grtgmak6v5wmf4nq07lsqhakceq) | 500 | 647 | 107 / 55 / 10 | 62.35% |

These are the historical summaries returned by Koios, with their reported epochs. They have not been reweighted using today's balances. Info actions record agreement without directly authorising a withdrawal. The original 350M and later 500M summaries exceed 50%; the alternative 300M summary does not.

The original 350M proposal cited 306.940M of prior-year inflows and existing approved commitments. The alternative 300M proposal also used prior-year inflows as its reference. The later 500M action replaced the ceiling for the same period and counted withdrawals already debited in that period. Their full metadata and summaries are saved in the circle and voting inputs.

For annual comparisons, 350M over 505 days is approximately **252.970M per year**; 500M over 505 days is **361.386M per year**. A new 350M one-year proposal therefore permits more annual spending than the original 350M action and slightly less than the annualised 500M ceiling.

## Purchasing power and the 2026 market downturn

The two 2026 actions are the original **350M ADA**, submitted **9 January 2026**, and the replacement **500M ADA**, submitted **2 July 2026**. Their submission timestamps and full metadata come from Koios and are retained in the [price supplement](/data/ncl-purchasing-power-2026-12-15.json). Both cover epochs 613–713 inclusive: 101 five-day epochs, or **505 days**. The amendment adds **150M** of capacity; it does not add another 500M. Withdrawals already counted under the original limit also count under the replacement.

Prices are USD daily closing prices from [Coinbase Exchange candles](https://docs.cdp.coinbase.com/api-reference/exchange-api/rest-api/products/get-product-candles), on each submission date and on **14 December 2026**, the latest completed UTC day when collected. The proposed 2027 limit is valued at that December reference price, not a forecast of the price during 2027. An NCL permits ADA withdrawals; these dollar values are illustrative purchasing-power benchmarks, not actual expenditure or approved dollar budgets.

| Ceiling or increment | Amount, M ADA | Price date, UTC | ADA/USD close | Reference value, M USD |
| --- | ---: | --- | ---: | ---: |
| Original 2026 ceiling | 350 | 9 January 2026 | $0.39100 | 136.850 |
| Additional capacity from amendment | 150 | 2 July 2026 | $0.16130 | 24.195 |
| Original plus increase, each at its submission-date price | 500 | Mixed dates above | — | **161.045** |
| Whole amended ceiling, repriced at July submission | 500 | 2 July 2026 | $0.16130 | **80.650** |
| Proposed annual 2027 ceiling | 350 | 14 December 2026 | $0.11767 | **41.185** |

The mixed-date benchmark preserves the reference value of the original capacity and values only the increment in July. It does not show what the whole 500M was worth in July. The whole-ceiling benchmark instead values all 500M at July's price. Neither reconstructs withdrawals, exchange execution, hedging or unspent balances.

The 505-day historical limits need normalising before comparing them with the proposed **365-day** ceiling:

| Historical reference | Historical value, M USD | Annualised value, M USD | Reduction to proposed $41.185M annual value |
| --- | ---: | ---: | ---: |
| Original 350M at January price | 136.850 | 98.911 | **58.4%** |
| Original plus increment at their respective prices | 161.045 | 116.399 | **64.6%** |
| Whole amended 500M at July price | 80.650 | 58.292 | **29.3%** |

Annualisation is `historical value × 365 / 505`. Reduction is `1 − proposed annual value / annualised historical value`. Without period adjustment, the respective reductions are **69.9%, 74.4% and 48.9%**; those figures compare whole-period reference values rather than annual spending capacity.

In ADA alone, moving from 500M to 350M reduces the headline ceiling by **30%**, but reduces annual capacity by only **3.15%**, from 361.386M to 350M. ADA's fall from $0.16130 in July to $0.11767 in December is **27.05%**. Combining the smaller ceiling and the lower price gives the **48.93%** whole-period dollar reduction, or **29.35%** after annualisation. Percentage reductions multiply; they are not added. At the December reference price, the proposed **150M core development allocation is $17.651M**. No comparison with a previously funded core allocation is implied.

### Broader crypto market

The common calendar comparison runs from **1 January 2026 00:00 UTC** through the end of **14 December**. Coinbase opening prices on 1 January and closing prices on 14 December measure the three assets. A second column starts at the original NCL's 9 January close. Total market value uses [CoinMarketCap's daily global market series](https://api.coinmarketcap.com/data-api/v3/global-metrics/quotes/historical?format=chart&interval=1d&timeStart=1767225600&timeEnd=1797292800), sampled at the matching UTC boundaries. Selected source records and calculations are saved in the price supplement.

| Measure | Start of 2026 | End of 14 December | Change in 2026 through 14 December | Change since 9 January close |
| --- | ---: | ---: | ---: | ---: |
| Total crypto market value | $2.963T | $1.670T | **−43.6%** | **−46.0%** |
| Bitcoin | $87,497.95 | $45,702.56 | **−47.8%** | **−49.5%** |
| Ether | $2,966.68 | $1,383.44 | **−53.4%** | **−55.1%** |
| ADA | $0.33290 | $0.11767 | **−64.7%** | **−69.9%** |

This shows a broad contraction alongside a larger ADA price decline. Market capitalisation also changes with circulating supply and asset coverage, so it is a measure of aggregate market value rather than an investable return. The figures establish context, not a cause for ADA's relative performance or a prediction of future prices. Lower dollar purchasing power alone does not establish how much treasury spending is justified; costs, delivery priorities and ADA inflows still have to support the proposal.

## Calculation and verification notes

The [Koios API](https://koios.rest/api.html) supplied:

- `drep_list` and `drep_info` for registration, activity and delegated balances.
- `proposal_votes` and `proposal_voting_summary` for the action's ballots and totals.
- `drep_metadata` and linked profile documents for display names where available.
- `proposal_list` and historical voting summaries for earlier NCL actions.

One ADA is 1,000,000 lovelace. Stake is kept in lovelace in the source files; displayed amounts are rounded. Missing identity, missing data, zero stake and inactivity are distinct states.

A weighted mean is the sum of each value multiplied by its active DRep stake, divided by the stake represented. A weighted median sorts values and finds where cumulative stake reaches half the total. For allocation shares, normalisation happens before averaging. Every numerical author has equal weight in the community figures.

The circle sources, vote snapshot, rationale documents and earlier action summaries were collected during epoch 673, rather than at one atomic historical block. Vote times are preserved separately from fetch times and circle publication dates.

The [350M post](./ncl-circles.md) uses those observations to make a proposal. Its suggested ceiling and rounded allocation figures are not recorded DRep commitments.
