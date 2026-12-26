# BioLabeler

[日本語](README.ja.md) · [BioLabeler for Windows](https://biolabeler.com/) · [Community](https://www.reddit.com/r/BioLabeler/)

I build BioLabeler to help insect collectors turn field notes into printable specimen labels. A small label leaves little space for a long locality, but the original wording matters when someone revisits the record years later.

**Try two examples in your browser** using sample data. Neither needs your location.

- [Make a label](https://mush-dot-com.github.io/specimen-field-label-kit/) — Load Mount Fuji and compare how the same place fits different label formats. The demo uses fictional boundaries.
- [Check a GPS fix](https://mush-dot-com.github.io/field-gps-quality/demo/) — Choose **Moving** to see why three readings that each report 8 m accuracy can still be too far apart.

## 17 open-source projects

These libraries and datasets work independently of the Windows app. Pick a task below and open the repository for examples and installation instructions. Check its **Issues** tab for known limitations.

### Field notes and labels

| Repository | What you can do |
|---|---|
| [field-gps-quality](https://github.com/mush-dot-com/field-gps-quality) | Compare the age, accuracy and spread of GPS readings before choosing a fix. |
| [specimen-field-label-kit](https://github.com/mush-dot-com/specimen-field-label-kit) | Turn a location you’ve confirmed into a compact label with control over location detail. |
| [specimen-image-scale](https://github.com/mush-dot-com/specimen-image-scale) | Convert pixels to millimetres using a known length in the same plane as the specimen. |
| [specimen-label-layout](https://github.com/mush-dot-com/specimen-label-layout) | Arrange labels on sheets and check for overlaps and overflow before printing. |

### Place names and historical records

| Repository | What you can do |
|---|---|
| [specimen-locality-expander](https://github.com/mush-dot-com/specimen-locality-expander) | Compare possible readings of abbreviations such as CA while retaining the original text. |
| [specimen-locality-kit](https://github.com/mush-dot-com/specimen-locality-kit) | Look up historical names by date and review evidence for modern equivalents. |
| [specimen-locale-rules-data](https://github.com/mush-dot-com/specimen-locale-rules-data) | Check how country and region context changes the meaning of abbreviations. |
| [specimen-natural-places-data](https://github.com/mush-dot-com/specimen-natural-places-data) | Read GeoNames natural feature records from a coordinate-free dataset. |
| [specimen-world-history-data](https://github.com/mush-dot-com/specimen-world-history-data) | Trace historical names through dated records, aliases and sources. |

### Transcription and data checks

| Repository | What you can do |
|---|---|
| [specimen-ocr](https://github.com/mush-dot-com/specimen-ocr) | Compare text from independent OCR sources and flag disagreements. Image recognition runs separately. |
| [specimen-coordinate-parser](https://github.com/mush-dot-com/specimen-coordinate-parser) | Extract latitude and longitude candidates from label text for review. |
| [specimen-scientific-name-parser](https://github.com/mush-dot-com/specimen-scientific-name-parser) | Extract possible scientific names and authorship for a person to verify. |
| [specimen-dwc-validator](https://github.com/mush-dot-com/specimen-dwc-validator) | Check selected Darwin Core fields for missing values, date errors and coordinate issues. |

### Collection management

| Repository | What you can do |
|---|---|
| [specimen-drawer-mapper](https://github.com/mush-dot-com/specimen-drawer-mapper) | Find unplaced specimens and conflicting assignments in a drawer grid. |
| [specimen-loan-reconciler](https://github.com/mush-dot-com/specimen-loan-reconciler) | Compare expected returns with scanned IDs to spot missing or unexpected items. |
| [specimen-duplicate-detector](https://github.com/mush-dot-com/specimen-duplicate-detector) | Flag possible duplicates using catalog keys and external IDs before merging records. |
| [specimen-identification-diff](https://github.com/mush-dot-com/specimen-identification-diff) | Compare two identifications to see which names, authors, determiners or dates changed. |

### Have a tricky label?

Would you expand “CA” differently if the label read “US: CA”? Share a fictional example and the reading you’d expect in the community above. Please leave out precise collecting sites and personal details.
