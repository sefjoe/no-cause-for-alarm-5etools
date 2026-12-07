# Standalone NCFA Rewrite — Editorial Record

**Source reviewed:** \`No_Cause_for_Alarm_5etools_CURRENT.json\`, main-branch source v5.60, inspected December 7, 2026. The file has NOT been modified by this rewrite. The earlier detailed draft is on branch \`archive/pre-nov-2026-canon-reset\`, source v4.59. The rewrite is isolated to \`editorial/standalone-adventure-rewrite\`.

## Governing decisions

1. Publish as individual playable adventure chapters first. Integrate into 5etools/combined JSON only after the chapter and its maps pass a cold-read test.
2. The current campaign chronology and user-confirmed actual play outrank older preparation. The prior detailed draft is source material, not evidence that a scene occurred at the table.
3. Use the older map assets only when their geography is correct. New keys must match the drawn terrain and occupied positions.
4. Bellweather's Council still governs during Chapter 1. The Crown purchase occurs later, after Kellan's Well. Brakkus serves **Oghma**, not Torm.
5. The main campaign's later Session 7/Savin's Keep material is **not** part of this publishing rewrite and is not altered by it.

## Chapter 1: The Storm

**Working manuscript:** \`01-the-storm.md\`

**Status:** Complete standalone *draft* for a DM to run. Not yet publication-ready or incorporated into the live JSON.

### Actual-play provenance

The only firmly confirmed playable-history points at this stage are the campaign's opening storm/arrival and Ledger House becoming the party's home. Previously prepared details of a trapped wagon passenger, workers, an awning collapse, Sera Venn, a third-party merchant named Jorn, reward figures, and Brakkus's exact opening dialogue were **not** independently confirmed as scenes or words that actually occurred at the original table.

This manuscript is a **playable re-creation**, not a retroactive record of what every character did. It does not change session history.

### Map-to-text audit, December 7

Inspected \`img/dm/storm_rescue.webp\` directly.

| Image fact | Published manuscript treatment | Result |
| --- | --- | --- |
| Single horse harnessed west of wagon | S2 uses **one** horse | Match |
| Driver east of wagon; passenger pinned at lower wagon edge | S2 accounts for both | Match |
| Two visible people under remaining shelter roof | S1 has adult Hesta and child Wren | Match |
| Two laborers on distinct debris islands in southern flood | S3 treats them as two separate rescues | Match |
| Shelter at north; wagon central; flood south | S1–S3 keyed geographically | Match |
| Image approx. 22 × 26 grid squares | One-inch-square reconstruction fits 36 × 48 mat | Match |
| No printed S1/S2/S3 map labels | Key in prose locates zones, but art is not annotated | **Production fix** |

The image can be used as both the revealable scene map and the DM's terrain reference; the printed S1–S3 labels belong on a final DM-only derivative. No additional map setup is required for this chapter.

### Ledger House asset discrepancy

The image \`img/dm/ledger_house.webp\` shows a shrine labeled **"Shrine to Torm"**. This is wrong under current NCFA canon. Brakkus is a paladin of **Oghma**. The Chapter 1 manuscript uses Oghma and deliberately does not embed that map until the image label is corrected. The rest of the inn's visible layout supports the manuscript's ground-floor and upper-floor descriptions.

**Publication blocker:** correct this source-art label while preserving the map's layout. The Chapter 1 text does not license reverting Brakkus's deity.

### Newly authored details, not canon history

These are publication-world specifics introduced to make the old notes playable, not claims about what happened at the table:

- Civilian names Hesta Fen, Wren, Marek Vale, Ilen Farrow, Dalen Rusk; Sera Venn's name is retained from archived prep.
- Rescue clocks by round, explicit hazards and rescue methods.
- Jord's draft discount: 10 percent on one subsequent purchase up to 500 gp of listed merchandise, maximum saving 50 gp. User-confirmed played history establishes only that Jord promised a discount, not these figures.
- Chapter reward pool: 30 gp and one Potion of Healing.
- Council's 75 gp-per-character reclamation offer derives from archived prep but is not verified as an accepted contract at the original table.
- The two refugees' personal destination and the worker foreman's recollection.

These details can appear in a purchased adventure. They must not overwrite confirmed session records.

### Cold-read checklist

| Question a new DM asks | Current answer |
| --- | --- |
| Where do characters begin? | Muddy road 20–30 ft from central wagon |
| Can they run the entire rescue with one map? | Yes, existing 22 × 26 map and keyed S1–S3 |
| Is each person in danger represented? | Yes, image and key agree on six civilians and one horse |
| How do players interact with each obstacle? | Actions, checks, alternative methods and consequences specified |
| When does danger advance? | End-of-round clock, separately keyed consequences |
| How does chapter end? | Guard assistance, Ledger House, morning leads and rewards |
| Does it force a single job? | No: Jord, survey crew, Council, independent exploration |
| Can the chapter be run without opening the combined JSON? | Yes, with the linked encounter map; no monster combat is scheduled |
| Is the publication map art fully corrected? | **No: Ledger House shrine label and DM annotations pending** |
| Is this rendered and validated as a 5etools release? | **No: conversion follows a successful manuscript + art audit** |

### Remaining editorial checks before publication

- Produce a keyed DM derivative of the storm image without shifting the underlying scene geography.
- Correct \`ledger_house.webp\` "Torm" label to "Oghma" before embedding the inn plan.
- Proofread layout and line lengths in the eventual PDF and 5etools rendering.
- Verify encounter mechanics against the chosen 2024 rules reference and do a fresh independent cold-read of the finished formatted chapter.
- Confirm that any change to a figure derived from old preparation is a **module decision**, not an alteration of played campaign history.

## Next chapter in publishing sequence

**Chapter 2: Bellweather.** Write a playable civic hub with the same completeness standard, including the city as it existed before the Crown sale and a clearly distinct later Crown-era overlay. The present main-branch Chapter 2 has the approved Crown-era map but only a brief operating summary. An unchanged post-sale map should not be represented as the first-session political state.

Preserve actual Slums results in Chapter 3: Jord's strongbox and horse, Tiera Dame at the Tiny Mage, the scavenger confrontation, Mara, the grick and two giant spiders, Kaleb's murder and burial, the marked satchel, and the return to Ledger House. Those outcomes are recorded as **played history**, separate from a replayable scenario's possible outcomes. The next chapters are **not** yet written in the new branch.
