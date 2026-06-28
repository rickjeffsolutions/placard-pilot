# PlacardPilot Pro — Placard Rules Reference

**DOT 49 CFR Part 172, Subpart F — Placarding**

> Last updated: 2026-06-17 (me, after the Beaumont terminal incident — you know what you did, Kevin)
> Cross-check with the actual CFR before going live, I'm not your lawyer

---

## Why This Document Exists

Every few months we get a support ticket because a driver showed up at a terminal with the wrong placard config and got turned away. Sometimes it's the 1,001 lb thing. Sometimes it's someone thinking FLAMMABLE and COMBUSTIBLE are interchangeable (they're not, stop it). Sometimes it's a Class 6.1 PG I situation and nobody read the "any quantity" column correctly.

This doc is meant to be the source of truth for the placard engine logic. If the UI shows something different from what's in here, the UI is wrong. If what's in here conflicts with the actual CFR, THE CFR IS RIGHT and we need to fix this doc immediately — file a bug, ping me on Slack.

<!-- TODO: actually cross-ref this whole thing against the 2025 HMR update, Fatima said there were changes to Class 9 she hasn't verified yet — blocked since April -->

---

## The Two Tables. Tatizo kubwa la watu wengi.

This is where most people get confused. 49 CFR 172.504 splits hazmat into two tables based on quantity thresholds.

### Table 1 — Placard Required Regardless of Quantity

These materials require placards for ANY amount loaded. Even one liter. Even one gram if it qualifies. No minimum weight threshold.

| Hazard Class | Division | Placard Name | Notes |
|---|---|---|---|
| 1 | 1.1 | EXPLOSIVES 1.1 | |
| 1 | 1.2 | EXPLOSIVES 1.2 | |
| 1 | 1.3 | EXPLOSIVES 1.3 | |
| 2 | 2.3 | POISON GAS | inhalation hazard gases |
| 4 | 4.3 | DANGEROUS WHEN WET | |
| 5 | 5.2 (Type B) | ORGANIC PEROXIDE | only Type B, see below |
| 6 | 6.1 (PG I, IH zone A/B) | POISON INHALATION HAZARD | not all 6.1 — PG I inhalation ONLY |
| 7 | — | RADIOACTIVE (various) | plus RADIOACTIVE YELLOW-III when applicable |

**Critical note on 6.1:** People keep getting this wrong. Class 6.1 Packing Group I inhalation hazard is Table 1. Regular 6.1 liquid PG II is Table 2. These are NOT the same. Ask Miguel — he wrote the PG lookup logic and it took three days to get it right. Ticket #CR-2291.

### Table 2 — The 1,001 Pound Rule

Aggregate gross weight >= 1,001 lbs of materials in the same hazard class loaded onto one vehicle = placard required. Below that threshold, no placard needed (with some exceptions noted).

| Hazard Class | Division | Placard Name |
|---|---|---|
| 1 | 1.4 | EXPLOSIVES 1.4 |
| 2 | 2.1 | FLAMMABLE GAS |
| 2 | 2.2 | NON-FLAMMABLE GAS |
| 3 | — | FLAMMABLE (or COMBUSTIBLE for certain flash point range) |
| 4 | 4.1 | FLAMMABLE SOLID |
| 4 | 4.2 | SPONTANEOUSLY COMBUSTIBLE |
| 5 | 5.1 | OXIDIZER |
| 5 | 5.2 (Type A) | ORGANIC PEROXIDE |
| 6 | 6.1 (non-IH, PG II/III) | POISON |
| 6 | 6.2 | (see note) |
| 8 | — | CORROSIVE |
| 9 | — | CLASS 9 |

<!-- 6.2 — биологическая опасность. Technically 49 CFR 173.134 governs this and placard rules are... complicated. Verify with Ravi before we add this to the engine. JIRA-8827 -->

---

## The DANGEROUS Placard Option

172.504(b) allows you to use the DANGEROUS placard instead of separate class-specific placards when you have two or more Table 2 materials from different hazard classes that together exceed 1,001 lbs gross weight.

**Exceptions — cannot use DANGEROUS:**
- If you have 2,205 lbs (1,000 kg) or more of one Table 2 class, you MUST placard for that specific class
- Never use DANGEROUS for Table 1 materials. Never. Non. Jamais.
- Poison inhalation hazard (PIH/TIH) must always show its own placard regardless

This is the one people try to shortcut. Don't. The engine currently enforces this correctly. If it doesn't seem to, you found a bug.

---

## Class 3 — FLAMMABLE vs. COMBUSTIBLE

This comes up constantly. 49 CFR 172.544:

- Flash point < 100°F (37.8°C) → **FLAMMABLE**
- Flash point >= 100°F but <= 140°F (60°C) → **COMBUSTIBLE** placard is *permitted* for highway transport
- Rail transport doesn't have the COMBUSTIBLE option in the same way — always FLAMMABLE on rail

The engine checks the flash point from the UN/NA entry. If that data is missing or null for a given entry we default to FLAMMABLE. Better safe than turned away at the gate.

<!-- note to self: the diesel/fuel oil edge case. diesel #2 flash point varies by formulation, some batches barely clear 140°F. Talked to Sebastián about this, we agreed to hardcode as FLAMMABLE for diesel until we get better data. see also: the Corpus Christi incident from February that we do not discuss -->

---

## Radioactive — Because It's Always Special

Class 7 has its own whole sub-system. 172.507 covers this.

Placard type depends on transport index (TI) and category:

| Category | Label | Placard |
|---|---|---|
| I-WHITE | — | No placard (unless exclusive use) |
| II-YELLOW | RADIOACTIVE II | RADIOACTIVE |
| III-YELLOW | RADIOACTIVE III | RADIOACTIVE |
| Fissile | FISSILE | RADIOACTIVE + FISSILE |
| Exclusive use shipment (any cat.) | varies | RADIOACTIVE required always |

TI > 50 triggers Yellow-III. TI aggregation on a single vehicle matters too — this is tracked in the load calculation logic, not this doc. See `src/engine/radioactive_ti_aggregator.py` for that mess.

<!-- TODO: ask Dmitri if the TI aggregation handles mixed fissile + non-fissile correctly. I think there's an edge case when you have multiple packages. He built this in November and I haven't reviewed it since -->

---

## Quantity Calculations — What Counts as "Gross Weight"

The 1,001 lb threshold is **gross weight** of packages containing hazardous materials, not net weight of the hazmat itself.

So if you have 500 lbs of hazmat in 200 lbs of packaging, that's 700 lbs gross. Still under threshold. Common gotcha.

Also:
- ORM-D: basically irrelevant now after 2020 transition, most of these reclassified to Class 9 or appropriate class. Left in Table 2 reference above for legacy data support.
- Bulk packaging (IBC, tank car, cargo tank): different rules apply. Placards typically required for bulk regardless of weight. 172.514 covers this.

---

## Subsidiary Hazard Placards

Some materials have primary and subsidiary hazard classifications. The subsidiary hazard sometimes requires its own placard too.

If a material is:
- Primary class X AND subsidiary 2.3 (poison gas) → must show POISON GAS placard in addition to primary
- Primary class X AND subsidiary 6.1 inhalation zone A/B → must show POISON INHALATION HAZARD

The engine handles this through the subsidiary hazard lookup. Check `hazcodes.subsidiaries[]` in the material record.

<!-- pourquoi this is not documented in the original CFR in plain language I will never understand. Le gouvernement américain aime ses tableaux croisés. -->

---

## Placement Requirements (Brief — Not the Focus of This Engine)

Just noting this for completeness. 172.516 covers placement. Four placards minimum — one on each side and each end of the vehicle. The app doesn't validate physical placement obviously, that's the driver's job.

The engine only validates:
1. What placard types are required
2. Whether the DANGEROUS option is valid for the load
3. Whether any Table 1 materials override everything

---

## Known Gaps / Things Not Implemented Yet

- [ ] Infectious substance (6.2) placard edge cases — skipped for v1, see JIRA-8827
- [ ] Elevated temperature materials — the hot placard (172.525). Not a hazard class, it's a condition. Need to track this separately from classification
- [ ] Marine pollutant mark vs placard distinction — some overlap with Class 9
- [ ] Uranium hexafluoride (UN2978/UN2977) — has both Class 7 and Class 6.1 subsidiary and needs special handling
- [ ] The "no placard required" exemptions for limited quantity — 172.504(c). Currently we just flag as "verify manually"

---

## References

- 49 CFR Part 172 Subpart F (172.500 – 172.560): https://www.ecfr.gov/current/title-49/subtitle-B/chapter-I/subchapter-C/part-172/subpart-F
- ERG 2024 (placard to guide page cross-ref)
- PHMSA Hazmat placarding guidance: https://www.phmsa.dot.gov/

Don't link to the PHMSA FAQ pages in the app. Those change without warning and we've had broken links in three different support emails now.

---

*If you're reading this and something looks wrong, it probably is. Open an issue. Don't just fix it without telling someone — this file feeds directly into the rules engine validation tests.*