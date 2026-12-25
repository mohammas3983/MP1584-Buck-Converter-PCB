<div align="center">
  <img src="docs/banner.svg" alt="MP1584 Step-Down Buck Converter PCB" width="100%" />
  <br/><br/>
  <a href="#architecture"><img alt="Altium" src="https://img.shields.io/badge/Altium%20Designer-PrjPcb-0ea5e9?style=for-the-badge" /></a>
  <a href="#license--author"><img alt="License" src="https://img.shields.io/badge/License-MIT-34d399?style=for-the-badge" /></a>
  <p><strong>English</strong> | <a href="README.fa.md">نسخه فارسی (مستندات کامل)</a></p>
</div>

---
## Table of Contents

- [Executive Summary & Problem Statement](#executive-summary--problem-statement)
- [Architecture](#architecture)
- [Design Files](#design-files)
- [File Inventory (SHA-256)](#file-inventory-sha-256)
- [License & Author](#license--author)

## Executive Summary & Problem Statement

**MP1584-Buck-Converter-PCB** (`MP1584_saino.PrjPcb`) is a compact Altium Designer schematic and PCB layout for a step-down DC-DC switching regulator module centered around the MP1584 buck converter IC.

## Architecture

<div align="center">
  <img src="docs/architecture.svg" alt="MP1584 Buck Converter Flow" width="100%" />
</div>

```mermaid
flowchart LR
    VIN["DC Input + Decoupling"] --> IC["MP1584 Switching Stage"]
    IC --> LC["Inductor + Output Filter"]
    LC --> VOUT["Regulated DC Output"]
    VOUT -->|"Feedback Divider"| IC
```

## Design Files

- **Project**: `MP1584_saino.PrjPcb`
- **Schematics**: `Sheet2.SchDoc`, `Sheet2n.SchDoc`, `Sheet2.sch`
- **PCB Layout**: `PCB1.PcbDoc`

## File Inventory (SHA-256)

| File | Size (Bytes) | SHA-256 (8-char) |
| :--- | ---: | :---: |
| `.gitignore` | 600 | `33088d94` |
| `docs/architecture.svg` | 2,906 | `29324c2d` |
| `docs/banner.svg` | 3,229 | `bd075e4e` |
| `LICENSE` | 1,116 | `e2ac7042` |
| `MP1584_saino.PrjPcb` | 31,343 | `41849237` |
| `MP1584_saino.PrjPcbStructure` | 63 | `e7026669` |
| `PCB1.PcbDoc` | 1,585,152 | `b83d015d` |
| `Sheet2.sch` | 19,873 | `6c37909b` |
| `Sheet2.SchDoc` | 90,112 | `424403db` |
| `Sheet2n.SchDoc` | 84,059 | `f756dbe4` |

---

## License & Author

Licensed under the [MIT License](LICENSE).

**MohammadSadegh Ghasemi** — Electrical & Computer Engineering, Isfahan University of Technology (IUT) — [@mohammas3983](https://github.com/mohammas3983)
