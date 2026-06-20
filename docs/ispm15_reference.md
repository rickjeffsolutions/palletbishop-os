# ISPM 15 — Internal Reference & Compliance Checklist
## PalletBishop Internal Docs · Last updated: 2024-11-08 · @kira

> **NOTE:** This is NOT legal advice. This is me (Kira) writing down what I've learned from six months of getting shipments held and reading the actual IPPC text at 1am. If your customs broker disagrees with something here, they're probably right and I'm probably missing a nuance. Open a ticket. Talk to me.

> TODO: get Lars to review the EU section, he actually dealt with the Finland timber board last quarter

---

## What Even Is ISPM 15

International Standards for Phytosanitary Measures No. 15. Published by the IPPC (International Plant Protection Convention), which sits under FAO/UN. The standard governs wooden packaging material (WPM) used in international trade — basically any wood that touches your cargo in transit.

The whole point: wood carries bark beetles, pine wood nematodes, and other hitchhikers that can destroy forests in countries that haven't developed resistance. One infected pallet can theoretically wipe out a regional pine ecosystem. This is not hyperbole. NAPPO has a whole incident log.

Countries that have officially adopted ISPM 15 as of this writing: **most of them**. The ones that haven't are a headache — see the "Non-Adopting Countries" section below which I haven't written yet. TODO by end of sprint.

---

## Scope — What Materials Are Covered

Applies to **Wood Packaging Material (WPM)**:

- Pallets (obviously)
- Crates and boxes
- Packing cases
- Dunnage
- Skids
- Load boards
- Pallet collars
- Bearers/spacers/bracing that are solid wood

Does **NOT** apply to:
- Processed wood (plywood, particleboard, OSB, fiberboard) — pests can't survive the manufacturing process
- Wood shavings / sawdust
- Wood < 6mm thick (in any dimension) — practically, if it's thin enough to be decorative, it's out of scope
- Bamboo (technically a grass, fought with customs in Rotterdam over this once, we won)

> Actually need to double-check the 6mm rule for EU vs China. China used to have a different threshold? Miriam was looking into this — CR-2291

---

## Treatment Methods

There are currently **four approved treatment methods** under ISPM 15. Mark each one. The mark on the pallet tells the importing country's phytosanitary authority which method was used.

### 1. HT — Heat Treatment

Raise core temperature of the wood to **56°C for a minimum of 30 continuous minutes**.

This is the most common globally. Most commercial pallet manufacturers in North America, EU, and AU default to HT.

| Parameter | Requirement |
|---|---|
| Core temp target | 56°C (132.8°F) |
| Duration at target | ≥ 30 minutes continuous |
| Measurement point | Center/core of thickest piece |
| Documentation | Temperature logs required |
| Re-treatment trigger | Any post-treatment contamination with raw wood |

**Gotchas:**
- The 30 minutes starts when the *core* hits 56°C, not when the kiln hits that temp. Kiln operators sometimes count wrong. If your cert says "heated to 56°C for 30 min" but doesn't specify core measurement, push back.
- HT does not equal Kiln Dry (KD). KD is about moisture content, not pest treatment. A pallet can be KD certified and still fail ISPM 15. This comes up with Australia constantly. See ticket #441.

---

### 2. MB — Methyl Bromide Fumigation

Expose wood to methyl bromide gas at specified concentrations and durations (varies by temperature).

**As of 2016: MB is phased out / restricted in most ISPM 15 adopting countries for this purpose.** The exceptions are genuinely complicated — China still accepts it (with caveats), and there are some emergency use provisions. But if someone tells you to use MB in 2024, get a second opinion.

| Temperature | MB Concentration | Minimum Exposure |
|---|---|---|
| ≥ 21°C | 48 g/m³ | 24 hours |
| ≥ 16°C | 56 g/m³ | 24 hours |
| ≥ 11°C | 64 g/m³ | 24 hours |
| < 10°C | Do not use | — |

> I copied these from the 2013 revision. **Verify before using for anything real.** The 2019 amendment changed some of the monitoring requirements. @kira TODO cross-check with current IPPC text.

**Why it matters that MB is deprecated:**
- The WTO notification process means countries announce acceptance/rejection on their own timelines
- Some legacy certs still show MB treatment codes from pre-2016 pallets that got reused in a shipment. This has caused holds.
- If PalletBishop is flagging MB certs on older pallets, that's intentional and by design — see `lib/cert_validator.py` (the `treatment_method_check` function specifically, line ~84 last I looked)

---

### 3. DH — Dielectric Heating

Radio frequency (RF) or microwave heating to achieve the same 56°C core for 30 minutes.

Faster than conventional HT, better for dense or wet wood. Not as common — requires specialized equipment. Mostly used in specific industrial contexts.

| Parameter | Requirement |
|---|---|
| Method | RF or microwave |
| Core temp target | 56°C |
| Duration | ≥ 30 minutes |
| Advantage | Even heating, good for green/wet wood |

Honestly I've only seen this in the wild twice. Once from a Canadian softwood supplier, once from a New Zealand cert that I'm still not 100% sure was legitimate. If you're validating a DH cert, same rules as HT but also check that the equipment used was calibrated — some DH setups miss the core on thick stock.

---

### 4. SF — Sulfuryl Fluoride Fumigation

The alternative to MB that actually made it into the approved list. Effective against most target pests.

| Temperature | SF Concentration | Minimum Exposure |
|---|---|---|
| ≥ 20°C | Varies by national standard | 24 hours |

> **Incomplete section.** I started writing this and realized I don't know enough about SF to do it justice and I don't want to give Alexei wrong info when he's building the cert parsing for this. Leaving a stub. — Kira, 2024-09-14

TODO: get the SF spec table from the IPPC annex, it's on pages 11–13 of the 2019 document. Someone remind me. #738

---

## The ISPM 15 Mark

Every treated WPM must carry the official mark. This is non-negotiable. A perfect cert with missing or wrong mark = rejected.

```
    ┌──────────────────────┐
    │  ──/\/\/──           │
    │  XX  CC  YY          │
    │  [treatment code]    │
    └──────────────────────┘
```

(yes I know this ASCII is terrible, see the actual IPPC graphic in /assets/mark_reference.png which Dmitri added in the last commit)

Components of the mark:

| Element | Meaning | Example |
|---|---|---|
| Wheat ear / grain symbol | Official IPPC symbol | (graphic only) |
| XX | ISO 2-letter country code of producing country | `US`, `DE`, `CN` |
| CC | Producer/treatment provider code (assigned nationally) | `123`, `NZ-W45` |
| YY | Unique number of producer/treatment provider | varies |
| Treatment code | One of: HT, MB, DH, SF | `HT` |
| DB (optional suffix) | Debarked — wood is free of bark | `HT-DB` |

**HT-DB** is what you'll see most on legit EU export pallets. The debarked requirement is separate from the heat treatment but they're usually done together at the mill.

---

## Compliance Checklist by Treatment Method

### Universal (All Methods)

- [ ] Mark is physically present on two opposite sides of the WPM
- [ ] Mark is legible and permanent (burned, painted, or branded — NOT stickers, stickers aren't accepted everywhere)
- [ ] Country code matches country of origin on shipping docs
- [ ] Treatment provider code is issued by national plant protection organization (NPPO)
- [ ] Certificate (if required by destination) matches mark exactly

---

### HT — Heat Treatment Specific

- [ ] Certificate states core temperature of ≥ 56°C
- [ ] Certificate states duration of ≥ 30 continuous minutes
- [ ] Core measurement point is specified (not just "kiln temperature")
- [ ] Temperature logs available on request (some destinations require these upfront)
- [ ] No visible bark remaining (if DB claimed)
- [ ] No evidence of live infestation, boring dust, exit holes
- [ ] Treatment date is on cert and is plausible (< 5 years is informal guideline, some countries have specific expiry windows)

---

### MB — Methyl Bromide Specific

- [ ] ⚠️ Confirm destination country still accepts MB — verify current IPPC country profile
- [ ] Concentration and exposure duration matches temperature-appropriate schedule
- [ ] Aeration certificate or period is documented (MB must be fully aerated before use — worker safety + effectiveness)
- [ ] Cert issued by licensed/accredited fumigator
- [ ] If pre-2016 cert on reused pallet: flag for review, do not auto-accept

---

### DH — Dielectric Heating Specific

- [ ] Same temp/duration requirements as HT (56°C / 30 min core)
- [ ] Equipment type specified (RF vs microwave)
- [ ] Equipment calibration current (ask for calibration date if in doubt)
- [ ] Operator/facility is NPPO-accredited

---

### SF — Sulfuryl Fluoride Specific

- [ ] Destination country NPPO has formally accepted SF treatment
- [ ] Concentration schedule used matches temperature at time of treatment
- [ ] Monitoring records available (SF concentration must be measured at start, middle, and end of exposure)
- [ ] Aeration documented

> TODO: verify Australia's current SF acceptance status. Last I heard they were in a review period. Don't clear AU shipments with SF-only certs until someone checks this. — 2024-10-30

---

## Destination Country Notes

> Deze sectie is half af. Sorry. — Kira

### Australia / DAFF
Strictest in the world, basically. They want HT, they want DB, they want logs. MB: no (with extremely narrow exceptions). SF: check current DAFF advisory. Their inspectors will literally count boring holes.

### European Union
ISPM 15 fully adopted. HT+DB standard. For timber from certain high-risk origins (e.g. some Asian countries), they sometimes require additional documentation beyond the mark. Check the EU Commission phytosanitary database.

### United States / APHIS
ISPM 15 compliance required for WPM entering US. APHIS has its own regulated pest list but generally follows the standard. HT dominant. MB technically still allowed for incoming but almost no one does it.

### China / GACC
Big market, specific rules. Historically accepted MB longer than most, has specific certification requirements for wood from certain countries. Some requirements seem to change without much notice — monitor GACC bulletins. This bit us in Q2.

### Japan / MAFF
Very strict interpretation. Mark requirements enforced precisely. Any ambiguity in the provider code = hold.

### Canada / CFIA
Similar to US/APHIS, HT standard. CFIA has a specific import requirements database (AIRS) that should be checked per commodity.

---

## Common Hold/Rejection Triggers

Things I've seen or heard about from other people in the Slack channel (shoutout #customs-horror-stories):

1. **Missing mark entirely** — someone used an unmarked pallet at the last minute. Happens more than it should.
2. **Sticker mark** — some countries explicitly reject stick-on marks. Always burned/branded.
3. **Cert says HT, pallet says MB** — cert and mark must match.
4. **Bark present despite DB claim** — inspectors check, especially AU and JP.
5. **Live insects found** — doesn't matter how good the cert is. Fumigation on arrival, minimum.
6. **Treatment provider code not in NPPO registry** — fake/expired codes. We've flagged a few of these in the validator. See issue #552.
7. **Cert date anomalies** — cert dated after shipment sailed (yes this happens), or expired facility.
8. **Wood replaced post-treatment** — if any piece of the WPM is replaced or repaired with untreated wood after certification, the whole thing needs re-treatment. This is a supply chain problem that's hard to detect.

---

## References

- IPPC official text: https://www.ippc.int/en/publications/regulation/ispm-15/
- IPPC countries page: https://www.ippc.int/en/countries/
- USDA APHIS: https://www.aphis.usda.gov/aphis/ourfocus/planthealth
- Australian DAFF: https://www.agriculture.gov.au/biosecurity-trade/import
- GACC (China): http://www.customs.gov.cn/
- CFIA AIRS: https://airs.inspection.gc.ca/

> I know some of these links are probably dead already. Web archiving is a solved problem that nobody applies to government websites. — Kira, frustrated, again

---

*docs/ispm15_reference.md — palletbishop-os internal use only. Not for distribution to customers without review.*