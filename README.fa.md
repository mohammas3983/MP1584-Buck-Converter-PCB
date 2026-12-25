<div dir="rtl">

<div align="center">
  <img src="docs/banner.svg" alt="طراحی PCB مبدل کاهنده MP1584" width="100%" />
  <br/><br/>
  <a href="#معماری"><img alt="Altium" src="https://img.shields.io/badge/Altium%20Designer-PrjPcb-0ea5e9?style=for-the-badge" /></a>
  <p><a href="README.md">English Documentation</a> | <strong>نسخه فارسی</strong></p>
</div>

---
## فهرست مطالب

- [خلاصه مدیریتی](#خلاصه-مدیریتی)
- [معماری](#معماری)
- [فایل‌های طراحی](#فایل‌های-طراحی)
- [فهرست فایل‌ها (SHA-256)](#فهرست-فایل‌ها-sha-256)

## خلاصه مدیریتی

پروژه **MP1584-Buck-Converter-PCB** (`MP1584_saino.PrjPcb`) شامل شماتیک و طراحی برد مدار چاپی یک ماژول رگولاتور کاهنده سوئیچینگ بر پایه آی‌سی MP1584 در محیط Altium Designer است.

## معماری

<div align="center">
  <img src="docs/architecture.svg" alt="فلوچارت مبدل کاهنده MP1584" width="100%" />
</div>

```mermaid
flowchart LR
    VIN["ورودی DC و خازن‌های صافی"] --> IC["آی‌سی سوئیچینگ MP1584"]
    IC --> LC["سلف و فیلتر خروجی"]
    LC --> VOUT["ولتاژ خروجی تثبیت‌شده"]
    VOUT -->|"تقسیم‌کننده فیدبک"| IC
```

## فایل‌های طراحی

- **فایل پروژه**: `MP1584_saino.PrjPcb`
- **شماتیک‌ها**: `Sheet2.SchDoc`، `Sheet2n.SchDoc`، `Sheet2.sch`
- **برد PCB**: `PCB1.PcbDoc`

## فهرست فایل‌ها (SHA-256)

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

## مجوز و نویسنده

منتشرشده تحت [مجوز MIT](LICENSE).

**محمدصادق قاسمی** — مهندسی برق و کامپیوتر، دانشگاه صنعتی اصفهان (IUT) — [@mohammas3983](https://github.com/mohammas3983)

</div>
