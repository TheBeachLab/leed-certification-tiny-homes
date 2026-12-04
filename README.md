# LEED Certification for Tiny Homes

**Working paper, December 2026, by Francisco Sanchez Arroyo, Dipl.-Ing., LEED AP BD+C**

📄 **[Read the PDF](paper/main.pdf)** (25 pages, A4)

This paper looks at whether, and how, tiny houses can obtain LEED certification, with particular attention to LEED v5 (USGBC, 2025). Under the International Residential Code, a tiny house is a dwelling of 400 ft² (37 m²) or less.

## Main findings

1. **A single tiny house cannot be certified directly under LEED v5 today.**
   - v5 has no residential or single-family rating system.
   - LEED v5 BD+C requires at least 1,000 ft² (93 m²) of gross floor area (MPR 3).
   - No LEED version accepts a building designed to move (MPR 1), so tiny houses on wheels are excluded.
2. **LEED v5's carbon-focused logic suits tiny houses well.** Tiny houses can readily meet the four Platinum minimums:
   - full electrification;
   - high efficiency;
   - 100 % renewable supply, which takes under 1 kW of rooftop PV for the Tier 1 capacity route;
   - a 20 % cut in embodied carbon.
3. **Small buildings look worse per square metre but better per person.** LEED v5 BD+C has no size or sufficiency mechanism, unlike the Home Size Adjustment in LEED for Homes 2008.
4. **Two routes are open today:**
   - A tiny house on a permanent foundation can be certified under LEED v4.1 Residential Single Family, individually or in a batch, while being designed to v5 criteria.
   - Where certification is not possible, LEED v5 can serve as a design reference.

## Contents

| Path | What it is |
|---|---|
| `paper/main.tex` | LaTeX source |
| `paper/references.bib` | Bibliography. Every DOI was checked against Crossref and every URL was opened. |
| `paper/figures/photos/` | Photos of real projects from Wikimedia Commons, all freely licensed |
| `paper/main.pdf` | Compiled paper |
| `docs/VERIFICATION.md` | Evidence ledger: which claims are verified from primary sources, which come only from secondary sources, and which are the author's own estimates |
| `docs/IMAGE_CREDITS.md` | Author, source and licence of every photograph |

## Build

You need TeX Live with `latexmk`. The bibliography uses biblatex with the BibTeX backend.

```bash
cd paper && latexmk -pdf main.tex
```

## Licence

- The text and the figures drawn in LaTeX are licensed under [CC BY 4.0](LICENSE).
- Each photograph keeps its own licence (CC BY, CC BY-SA, CC0 or public domain). See [docs/IMAGE_CREDITS.md](docs/IMAGE_CREDITS.md).

## Notes

Sources were last checked on 4 December 2026.

LEED® and USGBC® are registered trademarks of the U.S. Green Building Council. This paper is independent and has not been reviewed or endorsed by USGBC or GBCI.
