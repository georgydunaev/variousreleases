# Project Overview: Archival Releases, PDFs, and Presentation Bundles (`variousreleases`)

## Purpose and Immutability Policy

`variousreleases` (`/botworkspace/variousreleases`) is an archival repository preserving compiled PDF documents, slide decks, and static HTML presentation snapshots. Per workspace governance rules, all stored `.pdf` and compiled binary artifacts in this repository are strictly immutable and are never modified or overwritten.

## Repository Contents

- [README.md](file:///botworkspace/variousreleases/README.md): Repository overview and verification command.
- **Stored Archival PDFs (Strictly Immutable)**:
  - `CV_EN.pdf`, `CV_EN_reportlab.pdf`, `CV_DE.pdf`, `CV_RU.pdf`: Multilingual curriculum vitae releases.
  - `FABLE.pdf`: Formal logic and mathematical exposition release.
  - `output.pdf` and `output_white.pdf`: Compiled presentation slide decks (dark and light themes).
- **Presentation Source and HTML Snapshots**:
  - `antivibecoding.odp`: OpenDocument Presentation slide deck.
  - [output.html](file:///botworkspace/variousreleases/output.html), [output_white.html](file:///botworkspace/variousreleases/output_white.html), and [output_html/index.html](file:///botworkspace/variousreleases/output_html/index.html): Self-contained HTML slide deck renders.
- [tests/](file:///botworkspace/variousreleases/tests/): Non-destructive integrity verification tests checking file presence and headers without mutating any stored artifacts.

## Verification Command

```bash
python3 -m unittest discover -s /botworkspace/variousreleases/tests -p "test_*.py"
```
