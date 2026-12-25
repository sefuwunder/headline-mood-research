# Weekly lexicon decision digest — Friday 2026-12-25

Today: HN −3 (n=30, 3 neg / 1 pos / 26 neutral), Guardian −22 (n=25, 8 fear / 1 hope / 16 neutral).
7-day trajectory: HN flat near zero, drifting slightly negative at week's end (5, 10, 0, 5, −2, 0, −3;
mean +2.1 vs +4.0 the prior week — three of the last four days at or below zero after a 30/30-neutral
Christmas Eve); Guardian fear-leaning every day and deepening steadily (−10, −10, −13, −15, −17, −18,
−22; mean −15.0 vs −14.6 the prior week, and today is the week's floor — no hope-leaning headline
most days, the lone hope hits being `freedom` today and the `surge` misfire on 12-24).

## Status of the last digest

The 2026-12-18 digest (and the 2026-12-11 / 2026-12-04 / 2026-11-27 ones before it) got no
line-number reply, so nothing was applied or cleared since. Everything still open is re-presented
below, re-verified against the current tree this morning, plus 20 new lines (100–119) from
2026-12-19 → 2026-12-25. Line numbers 1–99 are unchanged from the 2026-12-18 digest so any
pending reply still lands; fold-ins into old lines are annotated in place (lines 12, 15, 44, 59, 69).

## How this was verified

Every new item (100–119) was checked for membership against the current dashboard tree
(`~/workspace/your_files/daily-briefing/src/server.ts`, unchanged since 2026-10-26) via
research.py's parsed lexicons (FEAR 180 / HOPE 133 / PESSIMISM 90 / OPTIMISM 71 words): all
proposed words are absent from the target lexicon, so none conflicts with an already-applied word,
and no neutralizer is proposed this week. Interactions: (1) line 110's sibling `poisoning` is
already line 9 — dropped as duplicate, `poisoned` only is new. (2) Line 114 (`ceasefire` → HOPE)
must pair with line 118 (`violated` → FEAR) or today's violated-ceasefire headline misfires +50.
(3) Line 15 (`fall` → FEAR) now conflicts with the 2026-12-21 recorded `fall`/`rise` skip —
flagged on the line. (4) Line 103: `threaten`/`threatens` are absent from FEAR too, not just
PESSIMISM. (5) Line 108 (`blocks` → PESSIMISM) has a live Guardian counter-example, spectrum-scoped.
(6) Line 117 (`backdoored`) completes line 6's paradigm; line 115 (`ban` family → PESSIMISM) is
the cross-spectrum twin of line 30. Fresh recurrences this week strengthening open lines:
`deported`/`fleeing`/`ceasefire` today, `surge` misfire 12-24 (line 55), `jailed` (line 29),
`arrested` (line 57), `cyber-attack` (lines 47/73), `dies` (line 19).

## ⚠️ Batch 0 first: approved 2026-10-16, never landed

Unchanged from the 2026-12-11 digest: all 10 items approved 2026-10-16 are still missing from the
live tree and need a fresh patch, not the stale staging copy. Re-presented for re-approval below;
not assumed approved twice over.

## The apply-list — reply with line numbers: any, all, or none

### Batch 0 — approved 2026-10-16, missing from tree (re-apply fresh)
1. `wins` hope intensity 2 → 1 (demotion; invisible on lone-word headlines, bites in mixed ones — verified 2026-10-16: −41 → −66 on a mixed headline)
2. `surge` hope intensity 2 → 1 (same caveat as 1) — MOOT if line 55 (removal) is picked; removal subsumes demotion
3. `self-replicate` → PESSIMISM_WORDS (default tier; evidence headline 0 → −50)
4. `power`, `legal`, `action` → EXCLUDED_WORDS (preventive no-op; none scored today)
5. `death threats` MWE, weight 2 → FEAR_MWES (adds on top of single-word hits — verified 2026-10-16: mixed headline −33 → −47)
6. `backdoor`/`backdoors` → PESSIMISM_WORDS + `spy chip`/`spy-chip` MWEs → PESSIMISM_MWES (new list + wiring on the HN spectrum; 0 → −50)
7. `arrests` → FEAR_WORDS, tier 1 (0 → −50)
8. `trial` → EXCLUDED_WORDS (preventive no-op; decided 2026-10-16 so `controversial` in Batch 1 can carry trial headlines)
9. `poisoning` → FEAR_WORDS, tier 2 (default; 0 → −50)
10. `betrayal` → FEAR_WORDS, tier 2 (default; 0 → −50)

### Batch 1 — Guardian fear, tier 1 (mild)
11. `controversial` → FEAR_WORDS, tier 1 — "Controversial vaccine trial…" 0 → −33 (re-staged: `denies` already fires, so two neg hits lift past the single-hit cap)
12. `protests`/`protest` → FEAR_WORDS, tier 1 — (singular `protest` folded in 2026-12-21: "Thousands protest against…" scored 0)  "Arrests over France protests…" 0 → −50 (recurred 10-21, 10-25, 11-01, 11-05, 11-17, 11-18, 12-03, 12-04 — the 12-04 Papua headline is already −100 off `killed`/`violence`, so the add changes nothing there)
13. `referendum` → FEAR_WORDS, tier 1 — Alberta referendum headline 0 → −50
14. `deforestation` → FEAR_WORDS, tier 1 — "…destructive deforestation…" 0 → −50. DEPENDENCY: land together with line 50 (`lowest on record` hope MWE), or "deforestation falls to lowest on record" flips to fear.
15. `fall`/`falls` → FEAR_WORDS, tier 1 — ⚠️ CONFLICT flagged 2026-12-25: the 2026-12-21 recorded skip says do NOT add lone `fall`/`rise` to any lexicon (polarity flips by object; Park, Lee & Cho 2025). Picking this line overrides that skip for the Guardian spectrum only; skipping it honours the newer evidence.  "Global stocks fall amid 'big worries over AI'…" — fall alone does not move the evidence headline (+50 stays +50: a tier-1 hit cannot outweigh tier-3 `triumph`); judge together with line 36.
16. `uncertainty` → FEAR_WORDS, tier 1 — "New Zealand faces weeks of uncertainty…" 0 → −50; with line 33 on the same headline 0 → −100. Cross-spectrum port: already PESSIMISM_WORDS. Note the word's ambivalence cuts both ways: 11-27 HN "An introduction to uncertainty in machine learning" scores −50 off PESSIMISM on a neutral academic title.
17. `exposes`/`expose` → FEAR_WORDS, tier 1 — "exposes passwords in 1,122 public GitHub files" (HN) and "yells and exposes himself in Melbourne court" (Guardian) both 0 → −50.
18. `loom`/`looms`/`looming` → FEAR_WORDS, tier 1 — "…year that 'feels like a recession' looms" −50 → −100 (cap lift). Recurred 11-27, fresh: "Threat from China looms large over Taiwan's local elections" −50 off `threat` alone.

### Batch 2 — Guardian death family, tier 3 (same weight as dead/death/kills)
19. `dies`/`died`/`dying` → FEAR_WORDS, tier 3 — "British woman dies trying to save sons…" +50 → −20 (research.py; dashboard ≈−29 with the 1.2× fear weight); "…Australians dying of dementia…" −50 → −100 (cap lift, second hit). Recurred 11-19 (`died`, two headlines), 11-27 (`dying`, fresh: "…prison guard was watching TV while Aboriginal man was dying in custody" −50 off `crisis` alone), and 12-11 (`dies`, fresh: "Punch the monkey, who won hearts for bonding with cuddly toy, dies in Japan" +50 off `won` alone; with dies tier 3, +50 → −20).

### Batch 3 — Guardian fear, tier 2 (default)
20. `hostile`/`hostility` → FEAR_WORDS, tier 2 — "Falklands again face a hostile Argentina" 0 → −50
21. `menace`/`menaces` → FEAR_WORDS, tier 2 — "Hurricane Trudy menaces Mexico…" −50 → −100 (cap lift)
22. `targeted` → FEAR_WORDS, tier 2 — "…targeted with spyware" 0 → −50
23. `injures`/`injured`/`injure`/`injuries` → FEAR_WORDS, tier 2 — "Typhoon Champi kills one and injures more than 500…" −50 → −100 (cap lift). Recurred 11-26 through 12-01 (same elephants story, repeat RSS: "Swiss tourist killed and British and Americans injured by elephants in Cameroon" still −50 off `killed` alone); the story has now left the RSS window.
24. `weaponise`/`weaponising`/`weaponize`/`weaponizing` → FEAR_WORDS, tier 2 — "…weaponising Somalia's floods…" −50 → −100 (cap lift; recurred 10-28, 10-29)
25. `loss`/`losses` → FEAR_WORDS, tier 2 — "Slovenia mourns loss of glacier…" 0 → −50
26. `victims`/`victim` → FEAR_WORDS, tier 2 — Spain train-crash headline −50 → −100 (cap lift); each of lines 26/27 alone lifts it
27. `mourning`/`mourns`/`mourn` → FEAR_WORDS, tier 2 — same Spain headline −50 → −100 (cap lift); pairs with line 25's grief frame
28. `disquiet` → FEAR_WORDS, tier 2 — "Disquiet grows in Albanese's back yard…" +50 → 0 (research.py; dashboard ≈−9 — corrects a hope misfire: lone `unite` fired while `disquiet` was unscored)
29. `jailed`/`jail` → FEAR_WORDS, tier 2 — "…children's author … jailed over child exploitation material" +50 → 0 (research.py; dashboard ≈−9); recurred in the Kenyan sect-leader headline 11-07, 11-08, 11-09, 11-10, 11-12, 11-13 — six recurrences, still −50 off `murder` alone
30. `ban`/`bans` → FEAR_WORDS, tier 2 — "Australia's social media ban…" / "Denmark pushes for EU ban…" 0 → −50 each
31. `worst` → FEAR_WORDS, tier 2 — judge with line 32; either alone leaves the Aukus headline positive on the fuller version with `deal`
32. `riskiest` → FEAR_WORDS, tier 2 — same Aukus headline; superlative paradigm gap (`risky`/`risks` already listed); together lines 31+32 re-stage 0 → −100 on the headline as recorded
33. `face`/`faces`/`facing`/`faced` → FEAR_WORDS, tier 2 — "ANC faces anger over poor services…" / "Australia faces same issues…" / "Falkland Islanders face 'devastating consequences'…" 0 → −50 each; with line 37 on the ANC headline 0 → −100 (recurred 11-17, 11-18 in the same ANC/NZ headlines; 12-03 "Asio warns Jewish communities face 'heightened' terrorism threat" is already −100, so the add changes nothing there)
34. `plunge` → FEAR_WORDS, tier 2 — "Global stocks plunge amid AI slowdown fears…" +20 → −14 (research.py; dashboard ≈−9)
35. `smuggled`/`smuggle`/`smuggling` → FEAR_WORDS, tier 2 — "…3,000 tarantulas smuggled inside dirty socks" +50 → 0 (research.py; dashboard ≈−9 — lone `discover` fired while `smuggled` was unscored)
36. `worry`/`worries`/`worried` → FEAR_WORDS, tier 2 — "Global stocks fall amid 'big worries over AI'…" alone +50 → +20 (research.py; dashboard ≈+11); with line 15 +50 → 0 (research.py; dashboard ≈−9). Judge with line 15.
37. `defeat`/`defeats` → FEAR_WORDS, tier 2 — "ANC faces bruising defeat…" 0 → −50; with line 33 on the same headline 0 → −100. Recurred 11-28, fresh: "Labor suffers historic defeat as Coalition wins majority government" still +50 off `wins` alone.
38. `ebola` → FEAR_WORDS, tier 2 — "British healthcare worker with Ebola evacuated from DR Congo to UK" −50 → −100 (cap lift). Caveat: single-story evidence (same story across two days, not independent occurrences).
39. `rebuke` → FEAR_WORDS, tier 2 — "Pope Leo delivers stinging rebuke of Milei's austerity measures…" 0 → −50
40. `showdown` → FEAR_WORDS, tier 2 — "Pope's visit to Argentina sets up showdown with 'hyper-capitalist' Milei" 0 → −50
41. `crashes` → FEAR_WORDS at the `crash` tier — "Mortgage holders' confidence crashes to lowest level since 1994…" −50 → −100 (cap lift). Pairs with line 49 (same word, HN spectrum).

### Batch 4 — Hacker News
42. `built` → OPTIMISM_WORDS (default tier) — "…so I built siltop" 0 → +50
43. `compromised` → PESSIMISM_WORDS (default tier) — "Compromised LiteLLM…" 0 → −50
44. `hacked`/`hacks` → PESSIMISM_WORDS (default tier) — (`hacks` folded in 2026-12-21: "Hacks went exponential in 2026…" scored 0)  "Anthropic hacked to deliver remote access trojan" 0 → −50 alone, 0 → −100 with line 45
45. `trojan` → PESSIMISM_WORDS (default tier) — same headline 0 → −50 alone, 0 → −100 with line 44
46. `breach`/`breaches`/`breached` → PESSIMISM_WORDS (default tier) — "Northflank Breached" / "Tell HN: Scribd Breached" 0 → −50 each
47. `cyber-attack`/`cyberattack` → PESSIMISM_WORDS (default tier) + FEAR_WORDS tier 1 — "Supermarket freezers … hit by suspected cyber-attack" 0 → −50; tokenization gap (scorer keeps hyphens, so `cyber-attack` never matches listed `attack`). MOOT if line 73 (hyphen-split) is picked; recurred 12-08/12-09/12-10/12-11 (`cyber-attacks` 2× today, 0 in current scorer)
48. `agentic` → OPTIMISM_WORDS (default tier) — "…AI agentic setup?" / "…SOTA on Agentic Coding" 0 → +50 each
49. `crashes` → PESSIMISM_WORDS at the `crash` tier — same paradigm gap as line 41 on the HN spectrum; no HN evidence headline this week. Pick with line 41 or not at all.

### Batch 5 — Mechanisms (code changes, not just word lists)
50. `lowest on record` → HOPE_MWES, weight 2, with new posMwes wiring on the fear↔hope spectrum (dashboard has no hope-side phrase support today; the 2026-10-23 batch-4 patch drafts this wiring but predates the OPML changes — re-apply fresh). Without it, line 14 makes "deforestation falls to lowest on record" score −50 on good news; with it, fear 1 vs hope 2 → +33.
51. `slows`/`slowed` → RESOLUTION_WORDS + extend the resolution check to the pessimism↔optimism spectrum (today it is fear-pole-only — verified in scoreHeadline: `sp.id === "fear-hope"`) — "Birdwatching rewires the brain and slows cognitive decline" −50 → 0 (neutralized, never flipped; "growth slows" with no neg hit is unaffected).
52. Negation-scope extension (scorer logic, no word add) — treat cognition-verb negations ("not convinced", "no evidence", "doubts that") + a lexicon word in the same clause as a damp-to-neutral: "I'm not convinced the AI bubble exists" −50 → 0. Backed by Hogenboom et al. 2011 (fixed 2-word window + optimized inversion factor), Zhu et al. 2014 (negator-dependent sentiment), Carrillo-de-Albornoz & Plaza 2013 (emotion-based modifier modeling), and Okpala et al. 2023 (negation detection + antonymization improving lexicon analyzers). Caveat: narrow pattern list only; broader clause parsing is the parked NegBERT route.

### Batch 6 — Exclusions (preventive no-ops; neither word is in any scored set today)
53. `drone` → EXCLUDED_WORDS (maker-neutral "I built a drone…" stays 0; attack headlines already score via attack/kills)
54. `body` → EXCLUDED_WORDS (high-ambivalence noun; fear frames already carried by murder/kills/attack)

### Batch 7 — Removal
55. `surge`/`surging`/`surged` → REMOVE from HOPE_WORDS — magnitude word, not a valence word: its pole rides entirely on its object. Fear-framed recurrences, all +50 off lone `surge`: "Ukraine captures first Indonesian prisoner of war amid surge in Russian recruitment" (11-11, 11-12, 11-13), "What's behind Australia's surge in teen extremism?" (11-13), "Gas prices in Europe surge as forecast cold snap feeds supply shortage fears" (11-23, fresh — the magnitude word dilutes a fear frame it should not oppose), and "Copper thieves target Japan's temples and shrines as metal prices surge" (11-30, 12-01, fresh, theft frame). Re-staged: +50 → 0 on removal for each. Note a tier-1 demotion would NOT fix it: the single-hit rule gives ±50 regardless of tier, so removal is the honest fix — and if picked, line 2 (demotion) is moot. Update: recurred fresh 12-11 — "Plain cakes and fewer parties: Santa tightens his belt in Japan amid surging prices" +50 off lone `surging` (price-rise frame); removal re-staged +50 → 0.

### Batch 8 — Guardian fear (2026-11-14 → 2026-11-20)
56. `outage`/`outages` → FEAR_WORDS, tier 2 — "Microsoft 'deeply sorry' for global outage that could have billion-dollar impact on Australia" and "US-bound flights out of Australia delayed after telecommunications outage grounded American planes" both 0 → −50 (re-staged). Unlike `surge`, `outage` has no positive pole — a service outage is always a disruption.
57. `arrested` → FEAR_WORDS, tier 2 — "US basketball player arrested with 75lb of marijuana at Nigerian airport, say authorities" 0 → −50; "Hundreds arrested in anti-Trump protests in Philippines amid anger over Iran war and AI pact" 0 → −50 alone, 0 → −100 together with line 58. Extends the open `jailed` family (line 29); no jail-family word is in any lexicon today.
58. `war` → FEAR_WORDS, tier 2 — morphological gap, not a new concept: the lexicon lists `wars`/`warfare` but not the singular, and scoring is exact-token, so the protests headline above scores neutral despite the war frame. Single occurrence this week, so judge as a fix-up of an existing entry. With line 57 on the same headline 0 → −100.
59. `accused`/`accuse`/`accuses` → FEAR_WORDS, tier 1 — (`accuse` folded in 2026-12-21/22, `accuses` fresh 2026-12-24 in "North Korea accuses Japan of escalating tensions…", −50 off `military` alone)  "European Commission accused of sugarcoating figures to release funds to Egypt" and "Trump accused of falling asleep during Xi Jinping speech at Apec summit in China" both 0 → −50 (re-staged). Procedural tier-1 family like `allegations`/`deny`; the accusation frame is fear-leaning even when the charge is mild. Recurred 3× 12-09 (Harvard/propaganda, Polish group, murdering-teenager headlines), all neutral or under-scored.

### Batch 9 — Hacker News (2026-11-14 → 2026-11-20)
60. `vulnerability`/`vulnerabilities` → PESSIMISM_WORDS (default tier 2) — "Project Zero will disclose vulnerabilities 90 days after reporting" 0 → −50 (re-staged). Second occurrence after the 11-06 watch ("MS Paint Remote Code Execution Vulnerability"); extends the open breach cluster (lines 44–47). Caveat: single-story evidence across two days. Update: recurred 12-02 in the HN sample "Can we stop with the vulnerability fear, uncertainty and doubt, please" (already −100 off `doubt`/`uncertainty`, so the add bites on the MS Paint-type headline: 0 → −50).
61. `attack`/`attacks`/`attacked`/`attacker` → PESSIMISM_WORDS (default tier 2) — "Tor Project Issues Rapid-Response DoS-Defense Fix Amid Sustained DDoS Attack" +50 → 0 (re-staged): the attack frame corrects the lone `fix` optimism toward neutral, never flips it. Cross-spectrum port: already FEAR tier 2.
62. `discover`/`discovered`/`discovers` → OPTIMISM_WORDS (default tier 2) — "Frostbite: A new CPU architecture discovered, designed and verified by AI" and "What people are building, discovered through new domains" both 0 → +50 (re-staged). Cross-spectrum port: already HOPE tier 2. Caveat: the family's ambiguous pole on the Guardian side ("wreck … discovered exactly 128 years after sinking" scores +50 off HOPE on a wreck story) does not carry over — on HN the discovery frame is near-always a launch/breakthrough frame.

### Batch 10 — Mechanism (2026-11-14 → 2026-11-20)
63. `dead code` → new NEUTRAL_PHRASES list (checked pre-token, MWE-first), seeded with "dead code" for both spectra — "Show HN: Unref – A Python dead code finder built on Ruff's parser" scores −50 off tier-3 `dead`, though "dead code" is a fixed neutral tech idiom; `dead` itself stays tier 3 in both spectra (load-bearing for real deaths). Second `dead`-in-a-tech-frame misfire in three days (11-16 "Bring Dead Laptops Back to Life" — different idiom, so the class recurs while the phrase is single-occurrence). Grounded in adopted Chen et al. 2026 MWE-first priority order, WorryMWE compositionality, and Hwang & Hidey 2019 (idiom sentiment is not compositional). Caveat: new mechanism, not a word add — the scorer must skip tokens inside a matched neutral phrase, and the existing MWE machinery only adds fear hits; −50 → 0 is the expected effect, not yet staged end-to-end.

### Batch 11 — Guardian fear + hope, new this week (2026-11-21 → 2026-11-27)
65. `hospitalised`/`hospitalized`/`hospitalise`/`hospitalize` → FEAR_WORDS, tier 2 — "Vape users hospitalised after losing consciousness, prompting public health warning in New South Wales" −50 → −100 (re-staged; cap lift, second hit alongside `warning`). Harm-family gap, siblings `wounded`/`casualties` already listed.
67. `strike`/`strikes` → FEAR_WORDS, tier 2 — "Ukraine confirms it used naval drones to strike two Russian ships off Libya" and "…ICE force-feeding tactics that ended a Cuban father's hunger strike" both 0 → −50 (re-staged). Gap: `attack`/`airstrike` are listed but plain `strike` is absent — a verb-form gap in an existing concept, not a new concept. Caveat: "strike a deal"/"strike gold" positive frames would misfire, bounded at tier 2; labor-strike frames read disruption-negative, consistent pole.
68. `protected` → HOPE_WORDS, tier 1 (mild) — "Australian news outlets demand content is protected from AI scraping" and "Sports whistleblowers protected under proposed laws amid Australian cricket ball tampering saga" both 0 → +50 (re-staged). Protection-of-the-vulnerable frame is the hope pole's defensive side; sibling `save`/`rescue` already listed. Caveat: "protected species"/"protected witness" neutral frames would also fire, keep tier 1; the ±50 single-hit cap bounds each headline to 0 → +50 only.

### Batch 12 — Hacker News, new this week (2026-11-21 → 2026-11-27)
64. `sell-off` → PESSIMISM_WORDS, tier 2 — "Nasdaq erases all 2026 gains as AI sell-off dampens Anthropic's second day" 0 → −50 (re-staged). Finance-decline noun with near-zero neutral-framing risk in headlines; the scorer keeps hyphens in tokens, so the hyphenated form matches as written. Caveat: single occurrence; the ±50 single-hit cap bounds it to 0 → −50.
66. `self-hosted` → OPTIMISM_WORDS, tier 1 (modest) — "PcapAnalyzer – self-hosted pcap analyzer with 27 problem detectors" and "Self-hosted library branch over public web OPDS" both 0 → +50 (re-staged). Self-hosting is a user-control/DIY feature claim with no negative pole in headline use, sibling to the open `built` maker-optimism proposal (line 42). Caveat: product-descriptor word, keep tier 1.

### Batch 13 — Guardian fear, new this week (2026-11-28 → 2026-12-04)
69. `reject`/`rejects`/`rejected`/`rejections` → FEAR_WORDS, tier 1 (modest) — (`rejected` folded in 2026-12-19, `rejections` 2026-12-22, both scored 0)  "Papua New Guinea rejects Bougainville's bid for independence in 'defining moment' for Pacific nation" and "Jim Chalmers concedes federal Labor is on notice, but rejects calls for policy reset and gas tax" both 0 → −50 (re-staged). Gap: no reject-family word (`reject`/`rejects`/`rejected`/`rejection`) is in any lexicon. Caveat: the Chalmers headline is neutral political process, so keep tier 1.
70. `outcry`/`outrage` → FEAR_WORDS, tier 2 — anger-family gap: "São Paulo's Christmas decorations spark public outcry" 0 → −50, and "Denmark pushes for EU ban on 'turbo chickens' as secret footage causes outrage" 0 → −50; neither word is in any lexicon. Two independent headlines across two days, same anger frame; near-zero neutral-framing risk ("outcry"/"outrage over X" is always protest/anger in headlines). Recurred 12-04: "Detention of Nigerian journalists under cyberstalking law prompts outrage" −50 → −100 (cap lift, second hit alongside `detention`). Judge as a pair; each word is single-occurrence evidence on its own day.
71. `pollution` → FEAR_WORDS, tier 1 (modest) — "AI boom in Europe could create as much annual pollution as Belgium" +50 → ≈−9 (re-staged; dashboard ≈−9 with the 1.2× fear weight): the lone `boom` (HOPE) fired while the environmental-harm frame went unscored. Caveat: "pollution falls" positive frames would misfire — keep tier 1. Single occurrence.

### Batch 14 — Guardian fear + mechanism, new this week (2026-12-05 → 2026-12-11)
72. `far-right` → FEAR_WORDS, tier 1 (modest) — watch graduated 12-08: Vox/Spain story (12-01) plus independent AfD/Germany stories 12-08 ("AfD to lead Germany's first far-right state government since second world war", "Far-right politician elected as German state premier for first time since 1945", both 0 → −50 re-staged), recurred 12-09 (same cluster) and 12-10 (Chile + Germany, two independent stories). Tier 1 given neutral-frame risk (a purely descriptive use is possible). DEPENDENCY: if line 73 (hyphen-split) is picked, the split must keep the compound token or this add never matches.
73. Hyphen-split tokenization (mechanism, scorer logic) — split hyphenated tokens at scoring time so stems match existing lexicon words, emitting BOTH the compound and its parts: `cyber-attack`/`cyber-attacks` headlines scored 0 on 12-08 (Australia Post, Nestlé), 12-09 (Woolworths, −50 off `breach` alone), 12-10 and 12-11 ("Australia cyber-attacks live: … 'tsunami of cyber-attacks'" 0 → −100 simulated, two `attacks` hits; `attacks` is already FEAR). Subsumes line 47. Caveat: parts of innocent compounds could newly fire (e.g. `open-weight` → `open` OPTIMISM on HN, today's gap word 2×) — audit compound parts against all four lexicons before landing, or split only when a part is in a scored set and the compound is not.
74. `murdering` → FEAR_WORDS, tier 3 (same as murder/murdered) — verb-form paradigm gap: "Australian man accused of murdering Thai teenager to take stand after chaotic day" (12-09) −50 → −100 (cap lift alongside `chaotic`, re-staged). `murder`/`murdered` are already tier 3, so this is a tokenization gap in an existing concept, same family as line 19.
75. `starvation` → FEAR_WORDS, tier 3 (match `famine` tier 3) — "Starvation is being used as a weapon of war in Sudan, investigators warn" (12-10) −50 → −100 (cap lift alongside `warn`, re-staged). Famine-family paradigm gap, same class as line 74. Single occurrence.
76. `weaponisation`/`weaponization` → FEAR_WORDS, tier 2 — noun forms extending line 24's verb family: "Weaponisation of hunger in Sudan war is 'affront to humanity', says UK minister" (12-11, today) 0 → −50 alone, 0 → −100 with line 77 (re-staged). Neither form is in any lexicon.
77. `hunger` → FEAR_WORDS, tier 2 — same Sudan headline as line 76, 0 → −50 alone (re-staged); famine/starvation family at a milder tier (`famine` tier 3, line 75 proposes `starvation` tier 3). Caveat: "hunger strike" frames (line 67's evidence) would also fire — consistent pole (protest/disruption), bounded at tier 2. Single occurrence; judge with lines 75–76 as a family or alone.
78. `bully`/`bullied`/`bullying` → FEAR_WORDS, tier 2 — "UAE 'tried to bully' UN investigator over link to arms smuggled into Sudan" (12-11, today) 0 → −50 (re-staged; `smuggled` in the same headline is line 35). Coercion frame with near-zero neutral-framing risk in headlines. Single occurrence.

### Batch 15 — Guardian fear, new (2026-12-12 → 2026-12-18)
79. `explosives`/`explosive` → FEAR_WORDS, tier 2 — Serbian factory blast headlines both 0 → −50 alone, 0 → −100 with line 23 (`injured`). Caveat: demolition/mining frames neutral-industrial, bounded tier 2.
80. `blast` → FEAR_WORDS only, tier 2 — same Serbian headlines 0 → −50; scope correction to the HN-only recorded skip (see verification note). Caveat: "blast from the past" idioms rare in world headlines.
83. `fake` → FEAR_WORDS, tier 2 — "…ostrich feathers labelled as fake, investigation finds" 0 → −50. Deception frame; "fake news" uses still read fear-leaning here.
87. `condemn`/`condemns`/`condemned` → FEAR_WORDS, tier 1 — diplomatic-condemnation verb absent; lone use 0 → −50, tier 1 procedural like `denies`/`allegations`. With a second fear hit the cap lifts (−50 → −100 on the Eritrea headline).
88. `gunmen`/`gunman` → FEAR_WORDS, tier 2 — "Gunmen kill at least 13…" −50 → −100 (cap lift); lone use 0 → −50. Armed-actor noun, near-zero neutral risk.
89. `struggle`/`struggles`/`struggling` → FEAR_WORDS, tier 1 — DRC survivors headline −50 off `violence` alone, recurred fresh today 12-18; lone use 0 → −50. Caveat: resilience frames ("struggle for freedom") misfire, hence tier 1.
90. `crime` → FEAR_WORDS, tier 1 — tokuryū crime-gang headline −50 off `death` alone; lone use 0 → −50, tier 1 procedural. Caveat: "crime falls" frames misfire fear-ward, hence tier 1.
91. `extinct`/`extinction` → FEAR_WORDS, tier 2 — "…declared extinct in 100 years" 0 → −50. Caveat: "thought extinct, rediscovered" hope frames misfire, bounded tier 2 not 3.
92. `stockpile`/`stockpiling` → FEAR_WORDS, tier 1 — NZ stockpile-essentials headline 0 → −50; precautionary-behaviour signal. Caveat: routine logistics frames neutral, hence tier 1.
95. `breaches` → FEAR_WORDS, tier 1 — paradigm completion (`breach`/`breached` already FEAR tier 1, plural absent); Australia data-breaches headline 0 → −50. Distinct from line 46 (HN spectrum).
96. `coral bleaching` → FEAR negMwe, weight 2 — Great Barrier Reef headline 0 → −50; MWE avoids hair/teeth bleaching frames, scorer already supports negMwes. Single occurrence, domain-specific.
99. `arrest` → FEAR_WORDS, tier 1 — paradigm completion of line 7 (`arrests`): "ICC seeks arrest of two Venezuelan officials…" 0 → −50 today. Tier 1 procedural.

### Batch 16 — Hacker News, new (2026-12-12 → 2026-12-18)
81. `rigs`/`rigged` → PESSIMISM_WORDS, tier 2 — "AI rigs its research to prove its point" 0 → −50. Caveat: `rigs` as plural noun (oil rigs) misfires, bounded tier 2; single occurrence.
82. `implosion` → PESSIMISM_WORDS, tier 2 — "The GradScaler implosion…" 0 → −50. Collapse metaphor; literal-physics uses rare.
84. `easier` → OPTIMISM_WORDS, tier 1 — "Installing PWA just became way easier" 0 → +50. Caveat: "easier to exploit" security frames misfire, hence tier 1.
85. `breaking` → PESSIMISM_WORDS, tier 2 — "Opus and Sonnet keep breaking written rules…" 0 → −50 (`broken` already listed, verb form absent). Caveat: "breaking news/ground" misfire, bounded tier 2.
86. `open world` neutralizer MWE — suppress the `open` optimism hit when immediately followed by `world`: game-genre term of art, +50 → 0 on the hometown-Echo-Dot headline. `open source` untouched.
93. `zero-day` → PESSIMISM_WORDS, tier 2 — "Researcher releases iOS zero-day…" 0 → −50; tokenizer preserves hyphens so the compound matches. Caveat: responsible-disclosure frames milder, bounded tier 2.
94. `privacy-destroying` → PESSIMISM_WORDS, tier 2 — "Canada just passed privacy-destroying Bill C-22…" 0 → −50. Compatible with line 73 (compound token kept); do not also add bare `destroying`.
97. `lies` → PESSIMISM_WORDS, tier 1 — "Lies, Damned Lies, and AI Benchmarks" 0 → −50 today (duplicated headline, single story). Tier 1 because verb uses ("lies ahead") are neutral.
98. `leak`/`leaked` → PESSIMISM_WORDS, tier 2 — "1Password autofill leaked name, email and partial card numbers" 0 → −50 today; extends the breach/hacked cluster (lines 43–47). Single occurrence.

### Batch 17 — New this week (2026-12-19 → 2026-12-25), Guardian
101. `deported`/`deporting` → FEAR_WORDS, tier 1 — two independent stories 12-19 both 0 → −50, recurred 12-20, 12-23, and fresh today 12-25 ("…blocked from deporting Somali immigrants…" and "…orders Somali refugees to leave country or be deported", both 0). Distinct from the recorded `deportation` skip (prospective/reprieve noun frames); completed-removal forms carry the adverse outcome. Caveat: enforcement-success framing misfires, hence tier 1.
102. `warns` → FEAR_WORDS, tier 1 — paradigm completion (`warn`/`warned`/`warning`/`warnings` already FEAR tier 1, `warns` absent): "…UN warns" headline 0 → −50; with line 101 on the same headline 0 → −100 (cap lift).
105. `cancelled`/`canceled` → FEAR_WORDS, tier 1 — two independent disruption stories 12-20 both 0 → −50 (Dune showings cancelled; Christmas flights cancelled), recurred 12-21/22. Caveat: positive-cancellation frames (debt cancelled) misfire, hence tier 1.
107. `approves`/`approving` → HOPE_WORDS, tier 1 — paradigm completion (`approve`/`approved`/`approval` already HOPE tier 1): "Sicily approves €500-a-month grants…" 0 → +50.
109. `flee`/`flees`/`fled`/`fleeing` → FEAR_WORDS, tier 2 — "Ethiopian refugees fleeing fighting told to leave school shelters in Kenya" 0 → −50 (12-22, fresh again 12-23 and today 12-25). Displacement verb family absent. Caveat: "fleeing to safety" relief frames still carry the displacement fear, bounded tier 2.
110. `poisoned` → FEAR_WORDS, tier 2 — paradigm completion (`poison` already FEAR tier 3): "…Cachou the poisoned bear…" 0 → −50. NOTE: `poisoning` was re-proposed 12-22 but is already line 9 (approved 2026-10-16, never landed) — dropped as duplicate, pick line 9 for that form.
111. `spy`/`spies` → FEAR_WORDS, tier 1 — two independent stories 12-23 both 0 → −50 (ex-ambassador spy for Cuba; Chinese spies targeted US news site). Tier 1 because agency/fiction frames are neutral-topic.
112. `batters`/`battered`/`battering` → FEAR_WORDS, tier 2 — three sightings 12-21→23 (Storm Diane batters Spain; Sydney battered by damaging winds), all 0 → −50. Weather-violence verb, near-zero neutral framing.
113. `demonising`/`demonizing`/`demonise`/`demonize` → FEAR_WORDS, tier 2 — "Nigel Farage accused of trying to revive his fortunes by demonising Albanians" +50 off HOPE `revive` alone; equal-tier add corrects +50 → 0. Hostility verb absent in all spellings.
114. `ceasefire`/`truce` → HOPE_WORDS, tier 2 — two independent stories 12-24 both 0 → +50, recurred today 12-25 (extension call, 0). De-escalation nouns absent; hope pole is starved. ⚠️ Pair with line 118: without it, today's "Russia has violated Christmas ceasefire…" would score +50 hope.
118. `violated`/`violation`/`violations`/`violate` → FEAR_WORDS, tier 2 — today 12-25 "Russia has violated Christmas ceasefire but most parts are 'calm'…" 0 → −50 alone; with line 114 the two cancel to 0 instead of misfiring +50. The caveat on line 114, materialized the next day.
119. `spill`/`spills` → FEAR_WORDS, tier 1 — "…copper mine river spill" 0 → −50 (12-23); today "…toxic chemical spill" −50 off `toxic` alone → −100 cap lift. Tier 1: minor/contained spill frames are routine.

### Batch 18 — New this week (2026-12-19 → 2026-12-25), Hacker News + dual-list
100. `playable` → OPTIMISM_WORDS, tier 1 — gap word 2×, two independent stories 12-19 both 0 → +50 (GTA VI playable on Linux; Cyberpunk 2077 playable on M5 Max). Now-works achievement frame. Caveat: "barely playable" complaint frames misfire, hence tier 1.
103. `threat`/`threats`/`threaten`/`threatens`/`threatened`/`threatening` → PESSIMISM_WORDS, tier 2 (dual-list; most forms already FEAR tier 2 — note `threaten`/`threatens` are absent from FEAR too, verified 12-25) — "Anthropic is becoming one of the greatest threats to scientific freedom" +50 off `greatest` alone → 0 with the add (12-20; second HN sighting of the family, now a polarity inversion). Caveat: "threat model" neutral frames misfire, bounded tier 2.
104. `refuses`/`refuse`/`refused`/`refusals` → PESSIMISM_WORDS, tier 1 — gap word 2×, two independent stories 12-20 both 0 → −50 (Opus refuses biology-adjacent code; chatbot refuses every request; `refusals` folded in 12-22). Caveat: safety-refusal-as-feature frames misfire, hence tier 1.
106. `worse`/`worsens`/`worsening`/`worsened` → PESSIMISM_WORDS tier 1 AND FEAR_WORDS tier 1 (dual-list) — comparative paradigm gap (`worst` is PESSIMISM default tier, `worse` in no lexicon): HN "…Modern Slavery for 4 Years. It's Worse" 0 → −50; second sighting across spectra (Guardian "worse than Somalia", 12-09, also 0). Caveat: "could be worse" idioms misfire, hence tier 1. Judge alongside line 31 (`worst` → FEAR).
108. `blocks`/`blocked`/`blocking` → PESSIMISM_WORDS, tier 1 (bare `block` excluded per recorded noise note) — two HN stories 12-22 both 0 → −50 (Opus blocks research; safeguards block researching your family tree). ⚠️ Counter-example flagged 12-24/25: Guardian "blocked from deporting…" is a protective frame — but that is the Guardian spectrum; this line is HN-only, where the restriction frame dominates. Caveat: "blocks malware/tracking" protective frames misfire on HN too, hence tier 1.
115. `ban`/`bans`/`banned` → PESSIMISM_WORDS, tier 1 (dual-list; `banned` already FEAR tier 1, `ban`/`bans` are line 30 for FEAR) — three HN headlines 12-24 scored 0 (Judge Bans Meta Glasses; Meta Glasses Banned in the Netherlands). Restriction-imposed frame is HN-native pessimism. Caveat: user-celebrated bans (privacy wins) misfire, hence tier 1.
116. `condescending` → PESSIMISM_WORDS, tier 1 — "Opus 5.6 passes Opus 5.5 as most condescending model" 0 → −50 (12-24). Model/personality-criticism register the lexicon has no words for. Caveat: singleton, quoted/ironic uses misfire, hence tier 1.
117. `backdoored` → PESSIMISM_WORDS, tier 2 — paradigm completion of line 6 (`backdoor`/`backdoors`, approved 2026-10-16, never landed): today "Backdoor in upstream anacron since Dec 2025" and "Anacron was backdoored, what now" both 0 → −50; line 6 alone would still miss the past-tense form. Pick with line 6 or alone.

## Dropped in re-verification (not pickable)
- `tariffs` tier 2 → tier 1 demotion (2026-10-21): already tier 1 in the current tree (unchanged).
- `poisoning` → FEAR_WORDS tier 2 (re-proposed 2026-12-22): already line 9, approved 2026-10-16 and never landed; the new form is `poisoned`, line 110.

## Not pickable (no dashboard change)
- Read the 7-day moving average instead of the single-day index (2026-10-18; this week Guardian −15.0 vs −14.6 prior, HN +2.1 vs +4.0).
- VADER-compound cross-check column in daily research output (2026-10-19; not implemented).
- `fall`/`rise` recorded skip (2026-12-21): lone directional verbs carry no polarity without their object (Park, Lee & Cho 2025) — see the conflict flag on line 15.

## Standard caveats
- The ±50 cap means lone-word demotions (lines 1–2) barely move anything: invisible on lone-word headlines, they bite only in mixed headlines. Same for tier-1 adds generally — a lone tier-1 hit still caps at ±50; the tier only matters once a second hit lifts the cap.
- Second hits lift caps rather than deepen a lone score: many lines above move their evidence headlines −50 → −100, which is a cap lift, not a lone-word demotion.
- research.py does not model the dashboard's Guardian 1.2× fear multiplier, so re-staged Guardian mixed-headline numbers read slightly milder than the live widget's. (MWEs are still not modelled in research.py.)
- The 2026-10-23 Friday patches still exist in hidden_files but predate the OPML tree; if any batch is approved, apply fresh rather than applying those hunks blindly.
- Recorded skips stay recorded (see 2026-12-11 digest list, plus `leaving` 2026-12-17 and `fall`/`rise` 2026-12-21; `blast`'s skip is HN-scoped only, per line 80): none are re-proposed here, except line 15 which predates the `fall` skip and is flagged.

## Awaiting
User's line-number reply (any, all, or none). On reply: move decided items to
`hidden_files/decisions-2026-12-25.md` and clear them from `weekly-backlog.md`;
undecided items stay flagged for the following week. Nothing was applied or cleared
in this run.
