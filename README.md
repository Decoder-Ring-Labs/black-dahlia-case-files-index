---
pretty_name: "Black Dahlia Case Files — Full OCR Text & Index (Elizabeth Short: FBI, LAPD, LADA)"
license: cc-by-4.0
language:
  - en
tags:
  - foia
  - cpra
  - fbi-vault
  - declassified-documents
  - ocr
  - black-dahlia
  - elizabeth-short
  - cold-case
  - osint
configs:
  - config_name: records
    default: true
    data_files:
      - split: train
        path: records.csv
  - config_name: source_pages
    data_files:
      - split: train
        path: source-pages.csv
---

# Black Dahlia Case Files — Full OCR Text & Index (Elizabeth Short: FBI, LAPD, LADA)

**Published by Decoder Ring Labs, LLC · [The Octopus Files](https://theoctopusfiles.com/)**

- **Cabinet history & cited guide:** [https://theoctopusfiles.com/cabinets/black-dahlia/](https://theoctopusfiles.com/cabinets/black-dahlia/)
- **How to search declassified documents with AI:** [https://theoctopusfiles.com/guides/research-declassified-documents-with-ai/](https://theoctopusfiles.com/guides/research-declassified-documents-with-ai/)
- **Scale:** 354 records (352 with full OCR text) · 1,229 pages · 48 dated (1946–2006) · Counts as of Nov 23, 2026 (2,145,502 characters of cleaned OCR text across 352 records)

Full LightOnOCR-cleaned text and document-level archival index of 354 public records (1,229 pages) on the 1947 murder of Elizabeth Short across three agencies: the FBI Vault (192 records), Los Angeles Police Department release 18-261 (50 records), and Los Angeles County District Attorney CPRA release 2026-0914-0931 (112 records).

The same files are published on GitHub (`https://github.com/Decoder-Ring-Labs/black-dahlia-case-files-index`) and Hugging Face (`https://huggingface.co/datasets/jdbillio/black-dahlia-case-files-index`).

## What is inside

This is a **full-text dataset**, not just an index. Each row in `records.csv` and `records.jsonl` contains the full cleaned OCR text (`text`), document ID (`octopus_docid`), descriptive title, document date, page count, source agency, exact PDF filename and page range, and direct link to the official government release. `source-pages.csv` maps every document page back to its exact page number in the official agency PDF.

Want to run **semantic search**, **boolean keyword search (`AND`, `OR`, `NOT`)**, or **Ask Octopus** AI questions with page-level citations across 22 declassified archives (1,253,482 documents including CIA CREST, JFK, RFK, MLK, Pentagon PURSUE UAP, Project Blue Book, Zodiac, and D.B. Cooper)? Visit **[The Octopus Files](https://theoctopusfiles.com/)** — alpha access is free by request.

## Files

| File | Description |
| --- | --- |
| `records.csv` | Full UTF-8 CSV dataset with metadata and full cleaned OCR `text` column. |
| `records.jsonl` | Identical records in newline-delimited JSON. |
| `source-pages.csv` | Page-level provenance mapping each record page to the exact official PDF page. |
| `CITATION.cff` | Citation metadata. |
| `LICENSE` | CC BY 4.0 for the curated segmentation, titles, and cleaned OCR dataset. Underlying U.S. federal government works are public domain (17 U.S.C. § 105). |
| `SHA256SUMS.txt` | SHA-256 checksums for all release files. |

## Provenance & OCR notes

- **Source:** Compiled from FBI Vault Black Dahlia Parts 1–2 (posted Feb 19, 2016), City of Los Angeles NextRequest release 18-261 (released Mar 15, 2018), and Los Angeles County District Attorney CPRA release 2026-0914-0931 (released Sep 15, 2026), re-OCR'd with The Octopus Files LightOnOCR pipeline (Nov 20, 2026 overlay).
- **Text notes:** Includes full LightOnOCR text for all 352 government and historical case records. Only the two modern February 5, 2006 *New York Times* reprints in the District Attorney folder (`bd-lada-20260915-096` and `-097`) have `text` omitted while preserving their bibliographic rows.

## Quickstart (Python / Hugging Face `datasets`)

```python
from datasets import load_dataset

ds = load_dataset("jdbillio/black-dahlia-case-files-index", split="train")
print(ds[0]["title"])
print(ds[0]["text"][:500])
```

## Publisher

Prepared by **Decoder Ring Labs, LLC** for **[The Octopus Files](https://theoctopusfiles.com/)**. Public records only. Contact: `admin@theoctopusfiles.com`.
