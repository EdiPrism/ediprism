# EdiPrism X12 EDIFACT — Offline EDI Inspector, Semantic Diff & HIPAA Scrubber

[![JetBrains Marketplace](https://img.shields.io/jetbrains/plugin/v/35990-ediprism-x12-edifact?label=JetBrains%20Marketplace&color=087CFA)](https://plugins.jetbrains.com/plugin/35990-ediprism-x12-edifact)
[![Downloads](https://img.shields.io/jetbrains/plugin/d/35990-ediprism-x12-edifact?color=10B981)](https://plugins.jetbrains.com/plugin/35990-ediprism-x12-edifact)

**Deterministic, 100% offline / air-gapped `ASC X12`, `CMS-0057-F` (`X12 278 ↔ FHIR R4 Da Vinci PAS`), & `UN/EDIFACT` inspector, semantic diff, financial balancing validator, and HIPAA test-fixture scrubber for all JetBrains IDEs** (`IntelliJ IDEA`, `Rider`, `PyCharm`, `DataGrip`, `GoLand`, `WebStorm`).

Built for healthcare (`837P`/`837I`/`837D`, `835`, `278` + `FHIR R4 Da Vinci PAS`, `270`/`271`, `276`/`277`, `834`), retail & supply-chain (`850`, `856`, `810`, `997`/`999`), logistics, and banking engineers who cannot paste regulated HIPAA, PCI, or NDA payloads into web-based EDI parsers or cloud AI tools.

- **100% Local & Air-Gapped:** Zero backend servers, zero databases, zero telemetry, zero cloud or LLM API calls.
- **Cross-IDE Native:** Works identically across `IntelliJ IDEA`, `Rider`, `PyCharm`, `DataGrip`, `GoLand`, and `WebStorm` (`2025.1`+).

![EdiPrism X12 & EDIFACT Offline Inspector, Semantic Diff & Balancing Validator](./assets/ediprism-showcase.gif)

---

## Installation

- **Direct Marketplace Page:** **[Install EdiPrism X12 EDIFACT on JetBrains Marketplace](https://plugins.jetbrains.com/plugin/35990-ediprism-x12-edifact)**
- **Inside Any JetBrains IDE (`2025.1+`):** Go to **Settings / Preferences** (`Ctrl+Alt+S` / `Cmd+,`) -> **Plugins** -> **Marketplace** -> search **`EdiPrism X12 EDIFACT`** -> click **Install** (no IDE restart required).
  *(JetBrains IDEs also suggest **EdiPrism X12 EDIFACT** automatically whenever you open `.x12`, `.edifact`, `.edi`, `.837`, `.835`, `.850`, or `.999` files!)*

---

## Free vs. `[Pro]` Capabilities

| Capability | Free Tier | `[Pro]` Tier (14-Day Free Trial) |
| :--- | :---: | :---: |
| **Zero-Hijack `CMS-0057-F` `FHIR R4 Da Vinci PAS` & 6-Level `X12 278` (`EV`/`SS`/`UM`/`HCR`) Tree Explorer** | Yes | Yes |
| **Lenient `ISA` (`<106`-byte Slack/Jira/Teams) & `UNA` Pre-Normalizer + 1-Click Padding Fix** | Yes | Yes |
| **Fast Incremental Large-File (`20–50+ MB`) Syntax Highlighting** | Yes | Yes |
| **Hover & Quick-Doc (`Ctrl+Q`) Coordinate Tooltips (`NM1-08`, `CLM-02`, `UM-01`, `HCR-01`, `NAD-02`) & Loop Folding** | Yes | Yes |
| **1-Click Wrap / Unwrap Single-Line EDI (`Alt+Shift+E`, `?'` release-character safe)** | Yes | Yes |
| **Side-by-Side `X12 278 ↔ FHIR PAS` Conceptual Inspector & Semantic `Ctrl+D` Diff (`Alt+Shift+P`, Masks UUIDs/Envelopes)** | — | **Yes** |
| **Offline `CMS-0057-F` Validator (PAS Bundle Refs, `80840` Luhn NPIs, `reviewAction`/`HCR-01`, `278` `HL` & Trailers)** | — | **Yes** |
| **Paired `X12 278` + `FHIR PAS` `HmacSHA256` HIPAA Safe Harbor Scrubber (`Alt+Shift+H` — Referentially Linked CI Fixtures)** | — | **Yes** |
| **`999` / `997` Rejection-to-Source Pinpointer (`IK3`/`IK4` `ST`-Relative Jump to Exact Source Element)** | — | **Yes** |
| **1-Click Unit-Test Fixture Slicer & HIPAA Scrubber (`Alt+Shift+X` — Re-Numbered `HL` & Balanced Trailers)** | — | **Yes** |
| **Hierarchical `HL` & Business Loop Tree + Live Breadcrumbs + Inline Ghost-Text Hints (`Alt+Shift+I`)** | — | **Yes** |
| **1-Click (`Alt+Shift+D`) & Native `Ctrl+D` Semantic EDI Diff (Masks `ISA`/`GS`/`ST`/`UNB` Noise)** | — | **Yes** |
| **Offline Trailer (`SE01`/`GE01`/`IEA01`), Orphan `HL` & `BigDecimal` Claim/Remittance Balancing** | — | **Yes** |
| **Deterministic Offline HIPAA / PII Scrubber (Preserves Widths & Luhn / `80840` NPI Check Digits)** | — | **Yes** |
| **Git-Shared `.ediprism` Partner Schemas (`StAEDI` XML & JSON `BYOS`) + Offline JSON / CSV Export** | — | **Yes** |

---

## New in v1.2.0 — Offline `CMS-0057-F` (`X12 278 ↔ FHIR R4 Da Vinci PAS`)

| Capability | Live JetBrains IDE Capture |
| :--- | :--- |
| **Zero-Hijack `FHIR R4 Da Vinci PAS` & `X12 278` Crosswalk Inspector** | ![CMS-0057-F X12 278 & FHIR PAS Inspector](./assets/05-cms0057-x12-278-fhir-pas-crosswalk.png) |
| **Semantic `X12 278 ↔ FHIR PAS` Diff (`Ctrl+D` / `Alt+Shift+P`)** | ![Semantic X12 278 vs FHIR PAS Diff](./assets/06-cms0057-278-vs-pas-semantic-diff.png) |
| **Offline `CMS-0057-F` PAS Validator & Paired `278 + PAS` HIPAA Scrubber (`Alt+Shift+H`)** | ![CMS-0057-F Validator & Paired HIPAA Scrubber](./assets/07-cms0057-pas-validator-and-paired-hipaa.png) |

---

## Quick Keyboard Shortcuts & Workflow

- **`Alt + Shift + E`:** Toggle **Wrap / Unwrap Single-Line EDI** (safely ignores escaped `UN/EDIFACT` `?'` delimiters).
- **`Alt + Shift + P`:** Launch **Semantic `X12 278 ↔ FHIR PAS` Diff `[Pro]`**, projecting both formats into a clean-room canonical prior-authorization view masking UUIDs, timestamps, and control numbers.
- **`Alt + Shift + H`:** Open **Paired HIPAA Safe Harbor Scrubber (`X12 278 + FHIR PAS`) `[Pro]`**, scrubbing paired `.x12` + `.json` fixtures with identical synthetic Patient names, Member IDs, valid `80840` Luhn NPIs, and Prior Auth Ref numbers.
- **`Alt + Shift + D`** *(or select 2 files in Project View and press **`Ctrl + D`**)*: Launch **EdiPrism Semantic EDI Diff `[Pro]`**, masking envelope dates, times, and control numbers (`<DATE>`, `<TIME>`, `<GCN>`, `<TCN>`) so real business loop changes stand out immediately.
- **Hover or `Ctrl + Q`:** Inspect exact segment, element, composite sub-element, and repetition coordinates (`SV1-01-2`, `CLM-02`, `ISA-06`).
- **Right-Hand `EdiPrism` ToolWindow:** Browse **Loops**, run **Validate** (plus load custom `StAEDI` `.xml` or `.json` `BYOS` schemas), and run **Scrub & Export** (deterministic `HmacSHA256` HIPAA/PII anonymizer + JSON/CSV export).

---

## Engineering & Troubleshooting Guides

- **[How to Fix "ISA Segment Must Be 106 Characters" After Slack, Jira, or Teams Copy-Paste](./guides/fix-collapsed-x12-isa-106-characters.md)**
- **[How to Map ASC X12 `999` (`IK3` / `IK4`) Rejections Directly to Your `837` / `834` / `850` File](./guides/map-x12-999-ik3-ik4-rejection-to-837-segment.md)**
- **[How to Create HIPAA-Safe `837` & `835` Unit-Test Fixtures Offline (Preserving `80840` NPIs & Balancing)](./guides/hipaa-scrub-837-835-unit-test-fixtures-offline.md)**

---

## Sister Plugin in the EdiPrism Air-Gapped Suite

- **[EbcdicPrism Copybook Viewer](https://ediprism.github.io/cobol/):** 100% offline mainframe `COBOL Copybook` (`.cpy`) byte-offset calculator, `EBCDIC` / `COMP-3` / `Zoned Decimal` record overlay decoder, `S0C7` validator, semantic binary diff, and `PCI-DSS` binary PAN scrubber ([GitHub Docs & Issues](https://github.com/EdiPrism/ebcdicprism)).

---

## Legal, Privacy & Support

- **Privacy & Air-Gapped Security Attestation:** [PRIVACY.md](./PRIVACY.md) • [ediprism.github.io/privacy.html](https://ediprism.github.io/privacy.html)
- **End-User License Agreement (EULA):** [EULA.md](./EULA.md) • [ediprism.github.io/eula.html](https://ediprism.github.io/eula.html)
- **Release Notes:** [CHANGELOG.md](./CHANGELOG.md)
- **Bug Reports & Feature Requests:** [GitHub Issues](https://github.com/EdiPrism/ediprism/issues) • [Support Hub](https://ediprism.github.io/support.html)

*X12 is a registered trademark of X12 Incorporated. HL7 and FHIR are registered trademarks of Health Level Seven International. EdiPrism is an independent clean-room developer debugging & inspection tool derived from public HL7 FHIR / Da Vinci PAS specifications, public-domain US Federal specifications (`17 U.S.C. § 105`), and public UNECE directories, and is not affiliated with, endorsed by, or sponsored by X12 Incorporated, HL7 International, or UNECE.*
