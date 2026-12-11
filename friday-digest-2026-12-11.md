# Weekly lexicon decision digest — Friday 2026-12-11

Today: HN +7 (n=30, 0 neg / 4 pos / 26 neutral), Guardian −4 (n=25, 5 fear / 4 hope / 16 neutral).
7-day trajectory: HN flat, mildly positive on balance (5, 0, 2, −7, 2, −2, +7; mean +1.0 vs +3.6 the
prior week — today is the week's best HN day, no pessimism-leaning headline at all); Guardian still
fear-leaning on average but easing sharply today (−24, −18, −10, −14, −26, −16, −4; mean −16.0 vs
−13.0 the prior week, yet today's −4 is the shallowest Guardian day in the window).

## Status of the last digest

The 2026-12-04 digest (and the 2026-11-27 one before it) got no line-number reply, so nothing was
applied or cleared since. Everything still open is re-presented below, re-verified against the
current tree this morning, plus 7 new lines (72–78) from 2026-12-05 → 2026-12-11: far-right,
hyphen-split tokenization, murdering, starvation, weaponisation/weaponization, hunger, and
bully/bullied/bullying. Line numbers 1–71 are unchanged from the 2026-12-04 digest so any pending
reply still lands. Note: the 2026-12-08 backlog entry was logged twice (duplicate heading);
deduped here — its proposals appear once, as lines 72–73.

## How this was verified

Every open backlog item (2026-10-16 → 2026-12-11) was checked for membership against the current
dashboard tree (`~/workspace/your_files/daily-briefing/src/server.ts`, unchanged since 2026-10-26)
using research.py's own lexicon loaders, and the 7 new items were re-staged against the real
scorer. No open proposal conflicts with an already-applied word, and no proposed neutralizer eats
an approved word: `drone` and `body` appear in no scored set, so their exclusions are pure no-ops.
Cross-spectrum duplicates are normal, not conflicts (see 2026-12-04 digest for the list; unchanged).
Two interactions found in re-verification: (1) line 73 (hyphen-split) subsumes line 47's
`cyber-attack` word add and would also catch today's `cyber-attacks` (0 → −100 in simulation, two
`attacks` hits) — but a naive split would break line 72, since split `far`/`right` match nothing;
line 73 must emit the compound token *and* its parts. (2) Line 76 extends line 24's
weaponise-family with the noun forms; pick either or both, they don't conflict.
New-item staging: far-right 0 → −50 on both AfD headlines; murdering −50 → −100 (cap lift alongside
`chaotic`); starvation −50 → −100 (cap lift alongside `warn`); weaponisation and hunger each
0 → −50 alone on the Sudan headline, 0 → −100 together; bully 0 → −50. Fresh recurrences today
strengthen three old lines: `surging` (line 55) +50 off lone `surging` on "…Santa tightens his belt
in Japan amid surging prices" (removal re-staged +50 → 0); `dies` (line 19) in "Punch the monkey,
who won hearts for bonding with cuddly toy, dies in Japan" +50 → −20 with dies tier 3; `accused`
(line 59) recurred 3× on 2026-12-09, all accusation frames scoring neutral or under-scored.

## ⚠️ Batch 0 first: approved 2026-10-16, never landed

You approved all 10 items on 2026-10-16 ("all"), but a membership check of the current
tree finds NONE of them present. The 20:41 run applied them to a staging tree
(`hidden_files/push-staging-2026-10-16/`) whose push was blocked in the background-run
context, and the live tree has since moved on (OPML wiring, 2026-10-26) — so the staging
tree is stale and these need a fresh patch against the current tree, not the old staging
copy. (One nuance: the live tree DOES contain the 2026-10-16 procedural fear words
`allegations`/`deny`, tier 1 — those landed by another route; only the 10 approved items
below are missing.) Batch 0 is re-presented for re-approval below; it is not assumed
approved twice over.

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
12. `protests` → FEAR_WORDS, tier 1 — "Arrests over France protests…" 0 → −50 (recurred 10-21, 10-25, 11-01, 11-05, 11-17, 11-18, 12-03, 12-04 — the 12-04 Papua headline is already −100 off `killed`/`violence`, so the add changes nothing there)
13. `referendum` → FEAR_WORDS, tier 1 — Alberta referendum headline 0 → −50
14. `deforestation` → FEAR_WORDS, tier 1 — "…destructive deforestation…" 0 → −50. DEPENDENCY: land together with line 50 (`lowest on record` hope MWE), or "deforestation falls to lowest on record" flips to fear.
15. `fall`/`falls` → FEAR_WORDS, tier 1 — "Global stocks fall amid 'big worries over AI'…" — fall alone does not move the evidence headline (+50 stays +50: a tier-1 hit cannot outweigh tier-3 `triumph`); judge together with line 36.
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
44. `hacked` → PESSIMISM_WORDS (default tier) — "Anthropic hacked to deliver remote access trojan" 0 → −50 alone, 0 → −100 with line 45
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
59. `accused` → FEAR_WORDS, tier 1 — "European Commission accused of sugarcoating figures to release funds to Egypt" and "Trump accused of falling asleep during Xi Jinping speech at Apec summit in China" both 0 → −50 (re-staged). Procedural tier-1 family like `allegations`/`deny`; the accusation frame is fear-leaning even when the charge is mild. Recurred 3× 12-09 (Harvard/propaganda, Polish group, murdering-teenager headlines), all neutral or under-scored.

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
69. `reject`/`rejects` → FEAR_WORDS, tier 1 (modest) — "Papua New Guinea rejects Bougainville's bid for independence in 'defining moment' for Pacific nation" and "Jim Chalmers concedes federal Labor is on notice, but rejects calls for policy reset and gas tax" both 0 → −50 (re-staged). Gap: no reject-family word (`reject`/`rejects`/`rejected`/`rejection`) is in any lexicon. Caveat: the Chalmers headline is neutral political process, so keep tier 1.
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

## Dropped in re-verification (not pickable)
- `tariffs` tier 2 → tier 1 demotion (2026-10-21): ALREADY tier 1 in the current FEAR_INTENSITY table (re-confirmed this morning). Nothing to apply; the lone-hit −50 it complained about is the ±50 cap, not the tier — today's "…Trump's new tariff proposals" headline scores −50 off lone `tariff` for the same reason.

## Not pickable (no dashboard change)
- Read the 7-day moving average instead of the single-day index (2026-10-18; Guardian −13.0 this week vs −16.7 prior — the fear run is easing on average, not gone; HN +3.6 vs +1.7).
- VADER-compound cross-check column in daily research output (2026-10-19; not implemented).

## Discussion notes (observed misfires, no proposal)
- `doom` scores −50 on "Show HN: I Turned DOOM into a Transformer" (game title, not pessimism) — load-bearing elsewhere, no removal proposed.
- `open` scores +50 on "Breaking the open web won't stop the bad bots" (pessimistic frame) — load-bearing optimism vocabulary elsewhere, no removal proposed. Recurred 11-25: "Top open problems in mathematics ranked by LLM-assessed importance" +50 off `open` (math term of art).
- `hard` scores −50 on "…beats Fable 5 on LiveCodeBench Hard" (benchmark difficulty name) — load-bearing elsewhere, no removal proposed. Recurred 11-27: "Hard Drive pricing has gotten bad" −50 off `hard` (pricing frame, not difficulty).
- `slow` (tier 1) dilutes "Bones may release proteins that slow aging and extend life span" (+33) — the neg hit is base-form `slow`, not the `slows`/`slowed` resolution mechanism in line 51.
- `abandoned` scores −50 on "Abandoned Quake 4 expansion finished by modders and now playable" (the expansion was abandoned, but modders finishing it is good news) — load-bearing pessimism vocabulary elsewhere, no removal proposed; same proper-noun/title class as the `doom`/`hard`/`open` misfires.
- `expensive` scores −50 on "Why get an expensive Pi when I have an old phone?" (frugality question, not pessimism) — load-bearing cost vocabulary (tier 1 alongside costly/overpriced), no removal proposed; same question-frame class. Recurred 12-04: "Avoiding embarrassment is getting expensive" −50 off `expensive` (frugality question again).
- `dead` scores −50 on "The Secret ThinkPad Powerbutton Code to Bring Dead Laptops Back to Life (2007)" (revival story) — load-bearing elsewhere, no removal proposed; the `dead code` mechanism in line 63 covers the fixed-idiom half of this class only.
- `useless` scores −50 on "The Usefulness of Useless Knowledge [pdf] (1939)" (classic essay title, not pessimism) — load-bearing elsewhere, no removal proposed; same title class.
- `fun` scores +50 on "Serving Qwen via AWS Lambdas for fun and 80x negative profit" (money-loss joke) — load-bearing optimism (tier 1, mild), no removal proposed; `negative` is not in any lexicon, so "negative profit" goes unscored, and there is no PESSIMISM_PHRASES mechanism to catch the phrase.
- `faster` scores +100 on "OpenAI cuts GPT-6.2 usage: Astra hits limits 40% faster, Sol 25% faster" (usage cuts and limits hit faster — bad news) — load-bearing optimism vocabulary (tier 1), no removal/demotion proposed; a fix would need phrase-level handling ("hits limits faster"), and there is no PESSIMISM_PHRASES mechanism — same class as the "negative profit" note above.
- `fix` scores +50 on attack/outage headlines ("Tor Project … DoS-Defense Fix Amid Sustained DDoS Attack", "Microsoft blames monster email outage on software defect introduced in July fix") while the negative frame goes unscored — load-bearing optimism vocabulary, no removal proposed; lines 56 and 61 cover the frames instead.
- `crisis` scores −50 on "EU proposes €45bn loan for Ukraine to avert cash crisis and boost defences" though "avert" negates it — supports the open negation-scope proposal (line 52, negated-verb pattern), no new proposal.
- `discovered` scores +50 on "'Remarkable luck': wreck of first Australian-built warship discovered exactly 128 years after sinking" (wreck/sinking frame) — single occurrence with a genuinely positive discovery pole, no removal proposed; same ambiguous-pole class as the `dead`/revival misfire.
- `charity` scores +50 on "British charity runner in critical condition after Colombia road incident" (medical-severity frame) — load-bearing hope vocabulary elsewhere, no removal proposed; the `critical condition` MWE is a watch (single story, needs an independent second occurrence before proposing; recurred 12-04 as the same story, repeat RSS).
- Watch: `ddos`/`dos` (single occurrence 11-16, covered by line 61), `defect` (single occurrence 11-17), `scarcity` (single occurrence 11-14; `shortage` already tier-1 fear), `ground stop`/`grounded` (phrase-level gap, needs a second independent story; `outage` line 56 already covers the Guardian flight headline), `ransomware` (single occurrence 11-10, breach cluster; 11-27's "RansomwareHelp" is a company-name token, not a recurrence), `threaten` (watch since 11-08, never recurred), `oil` (single-story 11-12), `close` / `stop` (single occurrences 11-11, too ambivalent alone), `execution` (single occurrence 11-19, "remote code execution" — `execution` alone is ambiguous), `erases`/`dampens` (single occurrences 11-21, same sell-off headline as line 64), `far-right`/`vox` (watch 12-01, same Vox/Spain story cluster, needs an independent second story), `shatters` (watch 11-30, single story), `deluged` (single occurrence 11-28), `accelerate` (single story 12-02, CellGemma), `prison` (single duplicated story 12-03, hopeful reform frame — no tier proposed).

- `nuclear` scores −50 on "France to spend €100bn on nuclear power as EDF gives projects green light" (12-11, energy-policy frame, tier-3 fear word) — load-bearing elsewhere (weapons frames), no removal proposed; same single-hit class as `freedom` (12-05: "Canadian pilot angers Cuba by dropping 'freedom' leaflets over Havana" +50, provocation frame) and `launches` (12-11: "Canada launches first foreign spy agency…" +50).
- `win` scores +50 on "White House does not want Ukraine to win war, suggests Zelenskyy" (12-09) — long-distance negation ("does not want … to win") beyond the fixed window; supports line 52, no new proposal.
- Watch: `defiance` (single occurrence 12-06, Bondi resilience frame, headline already −100 off attack/terror), `failed state` (single occurrence 12-09; `failed` alone too ambivalent, phrase would need MWE), plus the carried watches from 2026-12-04 minus `far-right` (graduated to line 72).

## Standard caveats
- The ±50 cap means lone-word demotions (lines 1–2) barely move anything: they are invisible on lone-word headlines and bite only in mixed headlines.
- Second hits lift caps rather than deepen a lone score: lines 18, 19, 21, 23, 24, 26, 27, 29, 38, 41, 57+58, 65, 70 move their evidence headlines −50 → −100, which is a cap lift, not a lone-word demotion.
- research.py does not model the dashboard's Guardian 1.2× fear multiplier, so re-staged Guardian mixed-headline numbers read slightly milder than the live widget's; dashboard-adjusted ≈ values are given where they differ. (MWEs are still not modelled in research.py.)
- The 2026-10-23 Friday patches (batches 1–4 drafts) still exist in hidden_files but were written against the pre-OPML tree; if any batch above is approved, apply fresh rather than applying those hunks blindly.
- Recorded skips stay recorded (vaccine, deportation, leave, exit, blast, against, march, takes, ousted, cuts, feral, chatgpt, court, rate, efficient, job, found, code, rights, public, agents, likely, investigation, house, kernel, release [Guardian-only], home, race, used, forces, ended, alleged, defence, old, inquiry, police, steer, images, election, campaign, palestinian, party, claude, cancer, suspected, price, demand, world, missed, unveils, and the noise words): none are re-proposed here.

## Awaiting
User's line-number reply (any, all, or none). On reply: move decided items to
`hidden_files/decisions-2026-12-11.md` and clear them from `weekly-backlog.md`;
undecided items stay flagged for the following week. Nothing was applied or cleared
in this run.
