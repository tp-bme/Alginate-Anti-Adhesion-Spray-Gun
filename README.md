# Alginate Anti-Adhesion Surgical Spray Gun

> Design History File for a dual-cartridge surgical spray system delivering in-situ forming alginate hydrogel barriers to prevent post-operative peritoneal adhesions

**Author:** Tejas Patel  
**Affiliation:** University of Illinois at Chicago — Department of Biomedical Engineering  
**Date:** September 2025  
**Standards:** FDA 21 CFR Part 820 | ISO 13485:2016 | ISO 14971:2019 | ISO 10993-1:2018

---

## Overview

Post-surgical abdominal adhesions cause **300,000 hospitalizations** and **~$2 billion** in annual healthcare costs in the U.S. alone. Current solutions like Seprafilm provide only 24–48 hours of protection, are difficult to apply laparoscopically, and stick to surgeon gloves.

This project designs a **dual-cartridge spray gun** that delivers a slow-gelling alginate hydrogel barrier directly to intestinal surfaces during surgery. The hydrogel maintains mechanical integrity for **21+ days** (vs. Seprafilm's 24–48 hours) and degrades by Day 28 via ion exchange — covering the full wound healing window.

## Device Specifications

| Parameter | Specification |
|---|---|
| **Formulation A** | 2.5% m/v high-G sodium alginate + GDL + 1% glycerol in sterile water |
| **Formulation B** | CaCO₃ sterile suspension (GDL:CaCO₃ = 2:1 molar ratio) |
| **Gelation Mechanism** | GDL hydrolyzes → gluconic acid → releases Ca²⁺ from CaCO₃ → ionic crosslinking of alginate |
| **Gelation Time** | 10–30 minutes at 37°C (PBS) — provides surgical working time |
| **Barrier Duration** | ≥21 days mechanical integrity; full biodegradation by Day 28 |
| **Device Dimensions** | Total length ~100 mm, nozzle ~64 mm, handle height ~43 mm |

## Design Innovations

- **Slow-gelling formulation:** GDL-mediated delayed crosslinking gives surgeons 10–30 min working time (vs. instant gelation in SprayGel)
- **Dual-stream atomization nozzle:** Two cartridge streams remain separate until tissue contact, preventing premature in-nozzle clogging
- **Conformal spray application:** Eliminates the glove-adhesion and geometric-conformity issues of sheet-based barriers
- **Laparoscopic compatibility:** One-handed operation, error-proof cartridge loading, ≤20 N activation force

## Regulatory Strategy

| Item | Detail |
|---|---|
| Classification | Class II Medical Device (FDA Product Code FRO) |
| Pathway | 510(k) Premarket Notification |
| Primary Predicate | Seprafilm (K011588) — same intended use, different technology |
| Secondary Predicate | SprayGel (K012248) — same spray delivery, different formulation |

## Risk Analysis (FMEA)

Top risks identified per ISO 14971 with initial and residual RPNs:

| Failure Mode | Initial RPN | Risk Controls | Residual RPN |
|---|---|---|---|
| Ineffective crosslinking | 128 (HIGH) | Strict QC on GDL:CaCO₃ ratio, batch testing, cold chain | 64 (MEDIUM) |
| Barrier detachment/migration | 160 (HIGH) | Optimized alginate concentration, adhesion force testing | 80 (MEDIUM) |
| Off-target tissue adhesion | 112 (HIGH) | Nozzle cone angle ≤30°, surgeon training, IFU guidance | 56 (MEDIUM) |

## Biocompatibility

All materials assessed per ISO 10993-1:2018:

- **Sodium alginate** — FDA GRAS, extensive clinical use in wound dressings
- **GDL** — Food additive (E575), hydrolyzes to naturally occurring gluconic acid
- **Glycerol** — USP-grade pharmaceutical excipient
- **CaCO₃** — Pharmaceutical-grade, USP antacid
- **ABS housing** — No patient tissue contact
- **PP cartridges** — USP Class VI, pharmaceutical primary packaging

## Verification & Validation Plan

9 verification tests (VT-001 to VT-009) and 1 validation test (VV-001) covering:
- Mechanical integrity & degradation (21-day PBS study)
- Intestinal patency (>95% lumen diameter maintained)
- Spray precision & coverage (>95% target, <5% off-target)
- Gelation time characterization (10–30 min window)
- Activation force & usability
- Nozzle anti-clogging (30 consecutive bursts)
- Sterility validation (SAL 10⁻⁶)
- Preclinical efficacy (rat cecal abrasion model, Nair scoring)
- Simulated use validation (5 surgeons, box trainer)

## Repository Contents

```
├── README.md
├── DHF_antiadhesion_spraygun.pdf    # Full Design History File
```

## References

Key references (see full list in DHF):
- Kalaf et al. (2016) — Slow-gelling alginate hydrogel characterization
- Savic Gajic et al. (2023) — Alginate hydrogel preparation and properties
- Gao et al. (2016) — Glycerol-plasticized alginate films
- Lee & Mooney (2011) — Alginate properties and biomedical applications

## License

This project was developed for academic purposes at UIC. Contact the author for collaboration or usage inquiries.
