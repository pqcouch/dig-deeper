# Dig Deeper: Genesis Claim Audit 6 — The Whole Queue (G23–G120)

**Scope:** every item outstanding in the Genesis claim-audit queue on 6 December 2026: G23–G31 (from audit 2), G53–G59 (audit 3), G74–G80 and G82–G85 (audit 4), G108–G116 (audit 5), and G117–G120 (the Jacob/Israel names study of the same morning). That is **40 claims, given 41 rulings**: G120's data and its design were ruled on separately.
**Primary texts:** WLC Hebrew and its lemma index; Swete LXX; SBLGNT. Cited from Logos exports: BHS text and apparatus, **Rahlfs 1979** LXX (Genesis, Joshua, Jeremiah), NASB95.
**Date:** 6 December 2026
**Version:** 1.0.0
**Mode:** Claim Audit, using two blind auditors run one after the other, per the standing method.
- **Auditor A** took the 27 single contacts, counts, textual and reception claims.
- **Auditor B** took the 14 design claims. Each was tested against a chance baseline at two or more settings.
- **The name claims were tested in two stages.** B first classified every Jacob/Israel token and proposed its own principle *before* being shown the claims (stage 1). Only then did it test G117–G120 (stage 2).
- Neither auditor saw any proposing report. Both worked from a copy of `_texts/` in the workspace.
- Every decisive result below was then reproduced in the main session.

Warrant tags: `[T]` the text shows it · `[I]` inference · `[S]` secondary source. Every count names its edition.

---

## Headlines

1. **Neither auditor discarded a claim, but ten need reframing, and six of those rest on an error of fact or reference** (G27, G28, G55, G58, G76, G112). Two more claims are confirmed but needed their references corrected (G26, G108). `[T]`
   - **G28** says John 4 shares "give me a drink" with Gen 24; the Greek wording differs (Πότισόν με against Δός μοι πεῖν).
   - **G58** is false as stated. Rahlfs 1979 at Gen 28:14 reads ἄμμος τῆς **γῆς** ("sand of the *earth*"), not "dust". Both Greek editions have "sand"; the difference between them is *of the sea* (Swete) against *of the earth* (Rahlfs).
   - **G112** misreads 2 Sam 13:20. The hiphil חָרַשׁ there is Absalom telling *Tamar* to be silent; his own silence is 13:22, in a different verb.
   - **G27** gets the direction wrong at the decisive word. Matthew does not follow the Greek of Jeremiah at the point where Jeremiah touches Genesis.
   - **G55** says "every later occurrence"; it is 4 of 6.
   - **G76** attaches 1 Sam 26:17 to the wrong scene: it belongs with Gen 27:22–24.
2. **Matt 2:18 sides with the Hebrew and with the Greek of Gen 37:35, against the Greek of Jeremiah.**
   - LXX Jer 38:15 (both editions) reads οὐκ ἤθελεν παύσασθαι ("she would not *cease*").
   - Matthew reads οὐκ ἤθελεν παρακληθῆναι ("would not *be comforted*"). That matches the Hebrew לְהִנָּחֵם and LXX Gen 37:35 (οὐκ ἤθελεν παρακαλεῖσθαι).
   - "Refused to be comforted" (מָאֵן + נחם) occurs in three verses of the Hebrew Bible only: Gen 37:35, Jer 31:15 and Ps 77:3 [Heb].

   G27 is reframed but sharper: at the one word where Jeremiah touches Jacob, Matthew keeps the Genesis wording. `[T]` *Moderate–high.*
3. **The designs that pass their baselines well:**
   - **G74**, the twin births. 25:24–26 ranks **1st of 21,351** three-verse windows in the Hebrew Bible against 38:27–30.
   - **G54**, "angels of God" bracketing the 28:10–32:3 paragraph. The phrase occurs only at 28:12 and Heb 32:2, and no Masoretic marker falls between 28:9 and 32:3.
   - **G116**, the Shechem renewal scenes.
   - **G83**, Job's names from Genesis's kin-lists. It is stronger than proposed: three of Job's four gentilics plus Uz; p ≈ 0.004–0.012.

   Two designs fall to **low**: G85 (the Edomite frame) and G120 (the thigh motif). `[T]` / `[I]`
4. **The Jacob/Israel study needs a v1.1.** Its data stand: every count reproduced, blind. Its interpretation was oversold in four places:
   - **The narrator's switch to "Israel" falls after Rachel's burial, not after Benjamin's birth or the second naming.** It is real: p ≈ 5 × 10⁻⁶ at token level, ≈ 0.02 at scene level. It belongs to the Masoretic Text only.
   - **The clustering is weaker than reported.** The figure falls from z = −3.5 to −1.8 once the Gen 46 register is set aside.
   - **Reading C drops to low–moderate as a general description.** The robust core is narrower: *Jacob in registers, chronology and death notices* (14 of 16).
   - **Source blocks are now a live rival.** In chs 37 and 42–46 the names line up with the Reuben/Judah spokesmen and the Midianite/Ishmaelite traders.

   What survives best is what the blind auditor found for itself: the clause-level pivots at **45:27→28** and **48:2a→2b**, and **God's "Jacob, Jacob" beside the narrator's "Israel" (46:2)**. `[T]` / `[I]`
5. **Verdicts:**

   | Verdict | Number |
   |---|---|
   | Confirmed | 13 |
   | Confirmed with nuance | 18 |
   | Needs reframing | 10 |
   | Uncertain | 0 |
   | Discard | 0 |

   As in audits 5 and 7 of other books, **the counts held and the larger claims were what needed correcting.**

---

## Method

- **Corpus.** `_texts/` was copied whole into the workspace, so that auditors and main session worked on the same files. A copy of the archive is in `_audit/genesis-audit-6/corpus.tgz`.
- **Auditors.** Claude Opus 5.5, run as separate agents, one after the other.
  - Each was given the common method (search discipline, versification, the false-nil traps) and a claim sheet stating each claim as proposed. Neither saw the reasons offered for any claim.
  - Neither could write files. Both returned their full reports as messages, which are summarised here.
- **Baselines (Auditor B).** Comparison sets included:
  - all three- and six-verse windows of the Hebrew Bible;
  - all chapters, with Genesis in and out;
  - all Masoretic paragraphs of 20 or more verses;
  - all gentilics;
  - all switch points in the name sequence;
  - permutation tests for the runs result.
- **Main-session reproduction** of every result that changes a rating: G26, G27, G54, G55, G58, G76, G82, G108, G109, G112, G113, G117 (the source-block markers) and G120 (the oath formula). All reproduced.
- **History of interpretation:** not assessed. Both auditors scored it "not assessable from the corpus". A Logos round is suggested at the end.

---

## Part A — Single Contacts, Counts and Textual Claims (Auditor A)

| # | Claim (short) | Verdict | Rating now | Correction / note |
|---|---|---|---|---|
| G23 | אוּלַי + אֲכַפְּרָה only Gen 32:20 [Heb 21] / Exod 32:30 | Confirmed with nuance | high (co-occurrence); moderate (any reading that puts "perhaps" over the appeasing) | The form אֲכַפְּרָה occurs only in these two verses. "Perhaps" governs the atonement in Exod 32:30, but only "perhaps he will lift up my face" in Gen 32:21. The audit-3 rewording stands |
| G24 | נָכְרִי + מָכַר only Gen 31:15; Exod 21:8; Deut 14:21 | Confirmed with nuance | high (Hebrew); moderate (the Greek chain) | Swete numbers Deut 14:21 as 14:20 |
| G25 | Serve + six + years with a wage term, only Gen 31:41 and Deut 15:18 | Confirmed with nuance | high (words); moderate ("node for the release law") | — |
| G26 | מֹהַר only Gen 34:12; Exod 22; 1 Sam 18:25 | Confirmed with correction | high | **The noun is at Exod 22:17 Eng [Heb 22:16]**; 22:16 Eng [Heb 22:15] has only the verb, twice. A versification slip |
| G27 | Gen 37:35; 42:36 behind Jer 31:15 and Matt 2:18 | **Needs reframing** | moderate–high (Gen 37:35 ↔ Jer 31:15, Hebrew); low–moderate (42:36) | **Matthew follows the Hebrew / LXX Gen 37:35 (παρακληθῆναι), not LXX Jer 38:15 (παύσασθαι).** 42:36's אֵינֶנּוּ is a Joseph-story refrain (37:30; 42:13, 32, 36 ×2), not a unique contact |
| G28 | Gen 24 behind John 4 | **Needs reframing** | moderate–high (shared words); low–moderate (Gen 24 as *the* background) | Shared: ὑδρία; ἀντλῆσαι ὕδωρ, which in Swete occurs only at Gen 24:13, 20; πηγή. "Give me a drink" is **not** shared (Gen 24 Πότισόν με; John Δός μοι πεῖν). John's explicit markers point to Jacob and Gen 29; Exod 2:15 supplies the sitting |
| G29 | Gen 31:14 form → 2 Sam 20:1; 1 Kgs 12:16 | Confirmed with nuance | moderate (form) | — |
| G30 | Ps 77 draws on Gen 35:3 and 37:35 | Confirmed with nuance | high (words); **moderate** (dependence) — *raised* | Ps 77:3 [Heb] is the only verse combining "day of my distress" with "refused to be comforted"; Ps 86:7 is a closer match for 35:3 alone |
| G31 | Greek "Horite" for Hivite only Gen 34:2; Josh 9:7 | **Confirmed** | high | Swete numbers Josh 9:7 as 9:13 |
| G53 | הַרְבָּה אַרְבֶּה only Gen 3:16; 16:10; 22:17 | **Confirmed** | high | — |
| G57 | כִּפֶּר with a person's face as object only Gen 32:20 [Heb 21] | **Confirmed** | high | — |
| G58 | Swete "sand of the sea" vs Rahlfs "dust of the earth" at 28:14 | **Needs reframing — false as stated** | low as stated; high corrected | **Corrected:** "MT עֲפַר הָאָרֶץ; Rahlfs 1979 ἄμμος τῆς γῆς (the usual LXX rendering, as at 13:16); Swete (B) ἄμμος τῆς θαλάσσης, brought into line with 22:17 and 32:12 [Eng]. No Hebrew witness reads 'sand' or 'sea'." BHS at 28:14 has only *frt add cf 12,3 18,18* |
| G59 | פָּנִים בְּפָנִים (Deut 5:4) the only other form of "face to face" | Confirmed with nuance | moderate–high | Prov 27:19 הַפָּנִים לַפָּנִים is a further variant, though of reflection, not encounter |
| G75 | "Hairy/goat" + "recognise" within two verses only 27:23; 37:31–33 | **Confirmed** | high | — |
| G76 | "My son" in both recognition replies; reply shape at 1 Sam 26:17 | **Needs reframing** | high (data); low–moderate (the 1 Sam 26 link) | **1 Sam 26:17 belongs with Gen 27:22–24** (voice, recognise, "my son"). "Recognise" + "my son" within a verse occurs only at Gen 27:23–24; 37:32–33; 38:25–26; 1 Sam 26:17 |
| G77 | Rahlfs Ἐπίγνωθι at 31:32; 37:32; 38:25 | **Confirmed** | high | Only these in Genesis. The Rahlfs export orders 31:32's clauses differently, so check on screen before quoting |
| G78 | מָצָא links 37:32 and 38:20–23 | **Needs reframing** | high (data); low–moderate (as a two-scene link) | "Find" + "recognise" within three verses runs through **all four** deception scenes (27, 31, 37, 38) |
| G79 | Niphal wayyiqtol of נחם after a woman's death, 24:67 // 38:12 | **Confirmed** | high | — |
| G80 | 37:8 מָשַׁל answered at 45:8, 26 | **Confirmed** | moderate–high | — |
| G82 | "Lie with me" imperative only Gen 39:7, 12; 2 Sam 13:11 | Confirmed with nuance | moderate–high | Exact שִׁכְבָה עִמִּי only Gen 39:7, 12. 2 Sam 13:11 is the **feminine** שִׁכְבִי עִמִּי (man to woman), so the genders are reversed |
| G84 | 37:31 the only non-cultic שְׂעִיר עִזִּים and non-ritual "dip in blood" | **Confirmed** | **high** — *raised* | — |
| G108 | כִּבְרַת־אֶרֶץ only 35:16; 48:7; 2 Kgs 5:19 | Confirmed with correction | high (count) | **"Directly after" the Luz appearance is false.** 48:5–6, the adoption, intervenes. Reword: 48:3–7 repeats ch. 35's order — the Luz appearance, then Rachel's death |
| G111 | Deceit chain 27:35 → 29:25 → 34:13 | **Confirmed** | high | — |
| G113 | Father's death told ahead of chronology: Terah, Abraham, Isaac | **Confirmed** | high | **Add a fourth case: Ishmael (25:17).** The arithmetic: Terah dies 60 years after Abram leaves Haran; Abraham when the twins are 15; Isaac when Joseph is 29. **The Samaritan Pentateuch reads 145 for Terah**, which removes the gap. BHS notes it with Acts 7:4 |
| G114 | LXX 33:20 ἐπεκαλέσατο brings Abram's "calling on" to Jacob | **Confirmed** | high (Greek); moderate–high (reading) | — |
| G115 | Altar + name + tent of 12:8 recurs at 26:25 | Confirmed with nuance | high | The tent at 13:3 is a ketiv (אהלה); a surface search misses it |
| G120 (data) | יָרֵךְ in Genesis and Exod 1:5 | **Confirmed** | high | The construct "Jacob's thigh" occurs only at Heb 32:26, 33 and Exod 1:5. "Came out of his loins" occurs only at Gen 46:26; Exod 1:5; Judg 8:30 (Gideon's seventy) |

`[T]` for every row.

---

## Part B — Design Claims (Auditor B)

| # | Claim (short) | Verdict | Words | Design | Decisive result |
|---|---|---|---|---|---|
| G54 | פגע + "angels of God" bracket the 28:10–32:3 paragraph | Confirmed with nuance | high | **moderate–high** | The plural, anarthrous מַלְאֲכֵי אֱלֹהִים occurs **only at 28:12 and Heb 32:2**. No marker falls between ס at 28:9 and פ at 32:3 (WLC = BHS). Baseline: 2 of 25 long Genesis paragraphs at ≤200, 5 of 25 at ≤500. The verb's subject is reversed; מָקוֹם also brackets |
| G55 | Jabbok as a kinship boundary in every later use | **Needs reframing** | high | **low** | **4 of 6, not every.** In Judg 11:13 Ammon *claims* up to it; Judg 11:22 has no Ammon. Border rivers are routinely defined by their neighbour (Arnon + Moab 9/23) |
| G56 | Num 10:28–32 the nearest Torah partner | Confirmed with nuance | high | moderate | **1st only within Exodus–Deuteronomy**; 7th–12th with Genesis included. The rank rests on one verse pair (Gen 33:10 ~ Num 10:31; אַל־נָא + כִּי עַל־כֵּן only there). Added: hiphil יטב + עִם (32:10, 13; Num 10:32); land + kindred (32:10 / Num 10:30) |
| G74 | 38:27–30 replays and inverts 25:24–26 | **Confirmed** | high | **moderate–high** | "Twins in her womb" only 25:24; 38:27. **1st of 21,351** three-verse windows; 11 shared lemmas against 7 for the next. Red and scarlet differ in lemma |
| G83 | Job's Buzite and Shuhite from Genesis's lines | Confirmed with nuance | high | moderate | **Stronger:** Uz (Job 1:1) is Buz's brother (Gen 22:21); Eliphaz the Temanite is Gen 36:10–11. Base rate 10% (p ≈ 0.004 for ≥3 of 4) or 4.5% (p ≈ 0.012 for ≥2 of 4). Rival: Jer 25:23's regional names |
| G85 | Num 24:18 + Gen 36:31 frame the king list | **Needs reframing** | high | **low** | Num 24:17–19 ranks 121st–2,520th — not lexically distinguished. **Rival: Num 20:14** — "sent messengers" + Edom/Esau occurs only at Gen 32:4 [Heb]; Num 20:14; Judg 11:17; Jer 27:3. Fulfilment notice at 2 Sam 8:14 |
| G109 | 34:10 → 47:27, "only these two" | Confirmed with nuance | **moderate–high** | moderate | **Niphal אחז + בָּהּ also at Josh 22:9.** Exclusive only with יָשַׁב (+ אֶרֶץ). Fruitful/multiply is in 47:27 only; its partner is 35:11 |
| G110 | The host's offer: 20:15; 34:10, 21; 47:6 | Confirmed with nuance | high | moderate | **34:21 is not an offer** (Hamor to his townsmen). Add 13:9 and Jer 40:4–5. 5–6 offers in 33 verses, 4–5 of them in Genesis |
| G112 | Gen 34 → 2 Sam 13 role inversion on hiphil חרש | **Needs reframing** | **moderate** | low–moderate | **2 Sam 13:20's הַחֲרִישִׁי is Absalom silencing Tamar.** His silence is 13:22 (לֹא־דִבֶּר). Re-anchor on the fathers: "heard" + silent (34:5) against "heard" + very angry (13:21). Only two such scenes exist, so an inversion has roughly 1-in-2 to 1-in-4 odds |
| G116 | Gen 35:2–4 // Josh 24:23–26 as design | Confirmed with nuance | high | **moderate–high** | Of 5 put-away-the-gods scenes, only these two add Shechem + a tree. Josh 24:26's אַלָּה (427) is split from 424 by the index. Rival: 1 Sam 7:3, 12. Supported by Josh 24 ranking **1st of 813** against Gen 32–33 (33:18–20 ~ 24:32) |
| G117 | "Israel" withheld for the man until 35:21, by design | Confirmed with nuance | high | **moderate** | Not chance: p ≈ 5 × 10⁻⁶ (tokens), ≈ 0.02 (scenes). **The switch follows Rachel's burial** (35:20 is still Jacob), not the naming or Benjamin's birth. It falls within one paragraph (35:9–22a). **MT only**: both Greek editions undo it. 35:22b's "sons of Jacob" weakens any tie to the twelve |
| G118 | Reading C | **Needs reframing** | high | **low–moderate** | 7–10 exceptions in 60 (B's blind principle 13–14). **48:3–6, the adoption speech, under Jacob, is not admitted by C.** C's Israel category partly restates the Israel scenes; an *a priori* list of 14 people-shaping events gives 8 Israel / 6 Jacob, against a base rate of 0.40. Robust core: **Jacob in registers, chronology and death notices, 14 of 16** |
| G119 | 45:27→28 and 48:2a→2b as "revivals" | Confirmed with nuance | high | **moderate** (the two pivots); low (as a rule) | 2 of 8 Jacob→Israel switches are recoveries; 2 are declines (47:29; 50:2). p ≈ 0.02 for both recoveries landing on switches. **B found both pivots blind in stage 1** |
| G120 | יָרֵךְ motif Jabbok → seventy → burial oath | **Needs reframing** | high | **low** | **47:29 repeats Abraham's oath formula** (שִׂים־נָא יָדְךָ תַּחַת יְרֵכִי only at 24:2 and 47:29). The neck (8 tokens, 5 chapters) recurs as much as the thigh (7, 3). Any link to the Jabbok is the reader's association |

`[T]` for data and baselines; `[I]` for design verdicts.

---

## The Blind Test of the Jacob/Israel Names

This was the audit's one fully blind design test, so its result is set out in full.

**What the blind auditor reproduced without being told** (stage 1, WLC):

- 121 tokens from Heb 32:29 to 50:26 (78 Jacob, 43 Israel), matching the names study token for token;
- **24 narrator references to the man between 32:29 and 35:20, all "Jacob"**;
- **35:21 as the first narrator "Israel"**;
- **no character except God and the man at the namings ever calls him Israel**; he calls himself Israel once, in the poem (49:2);
- God's "Jacob, Jacob" against the narrator's "God spoke to Israel" (46:2);
- the same set of Greek departures (35:5, 35:16/21, 35:10b, 37:2–3, 37:14, 46:5, 48:9, 49:28).

**Where it differed:**

- **60 narrator references from 35:21, not 61.** The names study counted "the house of Jacob" (46:27) and 47:27 in ways the auditor did not. A judgement call, recorded both ways.
- **The runs result depends on the setting:**

  | Setting | z |
  |---|---|
  | All tokens | −3.47 (permutation p ≈ 0.0003) |
  | Repeats within a verse collapsed | −2.78 |
  | Genealogies omitted | −2.67 |
  | Both | **−1.83** |

  "Not random" survives every setting; "strongly clustered" does not. Much of the strength came from the single long run of the Gen 46 register.
- **Its own blind principle** was Israel as head of the house acting for its future, and Jacob for frames and for the man as sufferer or someone acted upon. It fails 13–14 of 60.

**Source blocks, found blind.** In the Joseph story the names line up with the markers the classic two-source analysis uses:

| | With "Israel" | With "Jacob" |
|---|---|---|
| Gen 37 | Judah (37:26); the Ishmaelites (37:25, 27, 28) | Reuben (37:21, 22, 29); the Midianites (37:28, 36) |
| Gen 42–46 | Judah as spokesman in chs 43–44 (all Israel); Judah sent ahead at 46:28, and the next two verses say Israel | Reuben as spokesman in ch. 42 (42:22, 37; all Jacob) |

Reproduced in the main session (WLC lemmas 7205, 3063, 3459, 4084/4092). `[T]`

**What tells design from blocks.** The evidence pointing to deliberate final shaping is clause-level:

- the pivots at 45:27/28 and 48:2a/b;
- 46:2's narrator against God;
- 46:5, which holds Jacob, Israel and Jacob in one verse;
- the mid-verse פ at 35:22.

35:22 also pairs **Reuben with Israel**, against the block correlation. So the 35:21 switch is not marked as a seam by the block evidence. `[T]` / `[I]`

**Ruling:** the names are not random (moderate–high). A single meaning-based principle is low–moderate. Design against source blocks is **uncertain**: the corpus evidence points both ways. Where the text is read as it stands, the two pivots and 46:2 are the strongest evidence of authorial shaping.

---

## Consequences

**For `dig-deeper-genesis-jacob-israel-names` → v1.1.0.**
- Headlines 2, 3 and 4 are revised in place, and a *What Changed in v1.1* table governs the body.
- The 35:21 juncture is corrected to *after Rachel's burial*.
- The runs result is given at all four settings.
- Reading C is reduced to low–moderate, with the registers rule as its robust core.
- 48:3–6 is added to the exceptions.
- Section D now carries the source-block evidence.
- The thigh motif is withdrawn as design.

**For the other Genesis digs:** none of the reframed items is in a filed Headline, except as below. Per standing practice, the corrections are recorded here and in the queue. A dig is edited only when it is next touched.

| Dig | Item | Correction |
|---|---|---|
| 36:1–38:30 v1.1.0 | G76 | Its 1 Sam 26:17 reference should point to Gen 27:22–24 |
| 36:1–38:30 v1.1.0 | G78 | The "find" link spans all four deception scenes |
| 33:18–35:29 v1.1.0 | G109 | Add Josh 22:9 |
| 33:18–35:29 v1.1.0 | G110 | 34:21 is not an offer; add 13:9 and Jer 40:4–5 |
| 33:18–35:29 v1.1.0 | G112 | The חרש misassignment |
| 33:18–35:29 v1.1.0 | G113 | Ishmael; the Samaritan 145 |
| 33:18–35:29 v1.1.0 | Tool 16 | The names study's erratum ("at once") stands |
| 32:3–33:17 v1.1.0 | G58 | The Greek correction (its Open Questions) |
| 32:3–33:17 v1.1.0 | G56 | "Within Exod–Deut" |

**For the Genesis overview (Finalise worklist), add:**

- **Echo Table:**
  - 25:24–26 → 38:27–30 at moderate–high (already listed, now audited);
  - 28:11–12 ↔ 32:1–2 [Heb 2–3] bracket at moderate–high;
  - 35:2–4 → Josh 24:23–26 at moderate–high.
- **Reverse table:**
  - Gen 37:35 → Jer 31:15 → Matt 2:18 (Matthew on the Genesis side of the Greek);
  - Gen 22:21; 25:2; 36:11 → Job's cast;
  - Gen 32:4 → Num 20:14.
- **Do not enter:**
  - the Jabbok kinship boundary;
  - the Edomite king-list frame;
  - the thigh motif;
  - reading C as a general rule.

---

## Open Questions and Logos Round

1. **The Jacob/Israel names — history of interpretation.** How do owned commentaries handle the alternation in chs 37–50? In particular, do they treat 45:27–28 and 48:2 as source seams or as deliberate shifts? Check ownership before citing.
2. **The Samaritan Pentateuch** on the names in chs 32–50, and on Terah's 145 (G113).
3. **Swete/Vaticanus at Gen 28:14**: is "sea" a harmonisation recorded in a Göttingen or Rahlfs apparatus? Not owned; leave open.
4. **Carried:** the *puncta* spread at 33:4; the 35:22 mid-verse break; the 37:1 paragraphing.

---

## Queue After This Audit

**All 40 items closed** (G23–G31, G53–G59, G74–G80, G82–G85, G108–G120). **Queued: 0.** Digs since the last audit: 0.

Every design claim now carries an audited rating. Any item later promoted above its rating here needs a fresh audit.

---

## Text-First Declaration

**Model:** Claude Opus 5.5 throughout. The two auditors were separate Opus 5.5 agents, run one after the other.
**Secondary sources:** none consulted. Both auditors were blind to the proposing reports. Auditor B was blind to the name claims until its own classification was done.
**Reproduced in the main session:**

- Rahlfs and Swete Gen 28:14;
- Rahlfs Gen 37:35, Jer 38:15 and SBLGNT Matt 2:18;
- Exod 22:15–16 [Heb];
- 1 Sam 26:17;
- 2 Sam 13:11, 20–22;
- Gen 39:7;
- the BHS apparatus at 11:32 and 28:14;
- Josh 22:9 (niphal אחז);
- Judg 11:13, 22;
- Gen 24:2 // 47:29;
- the paragraph markers between 28:9 and 32:3;
- the Reuben/Judah/Ishmaelite/Midianite distribution in chs 37–46;
- the runs figure on the names study's own sequence (17 against 30.1, z −3.55).

**Corpus traps met:**

1. Exodus 22 versification (behind G26).
2. Swete's numbering at Deut 14, Josh 9 and 1 Chr 1.
3. The ketiv אהלה at 13:3.
4. The Greek augment (ἤντλουν) and false friends (ὡραία).
5. **Niphal is coded `VN` in upper case; a lower-case match gives a false zero.**
6. Swete and Rahlfs differ inside verses (Gen 24:20); the Rahlfs export orders Gen 31:32's clauses differently.
7. A verse number after a † sign defeats a naive Rahlfs parser.
8. The index splits אַלָּה (427) from אֵלָה (424).

Traps 5, 7 and 8 are new and are recommended for `_texts/README.md`.
**Warrant counts:** `[T]` 9 · `[I]` 3 · `[S]` 0 (each table row carries the table's tag)
