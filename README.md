# Türkiye Civic Legibility Corpus

An open-access visual dataset and metadata archive documenting how Türkiye’s 1928 Alphabet Reform and modern urban wayfinding solve public onboarding, visual hierarchy, and progressive disclosure in modern physical spaces.

## Project Overview
In 1928, Türkiye transitioned from the Ottoman Arabic script to the modern Latin-based Turkish alphabet. Overnight, everyday civic surfaces like street signs, transit corridors, building plaques, and municipal notices became public classrooms.

This repository collects geo-tagged photography and structured metadata across **Istanbul, İzmit, Bursa, Edirne, and Ankara** to preserve transition-era inscriptions and map historical wayfinding patterns to modern information architecture (IA) and UI/UX design.

## Repository Structure
```text
├── .github/
│   └── ISSUE_TEMPLATE/
│       └── submit-sign.yml      # No-code submission form for contributors
├── data/
│   └── corpus.csv               # Master flat dataset of civic signage records
├── schema/
│   └── corpus_schema.json       # Machine-readable JSON schema & controlled tags
├── docs/
│   └── field-guide-notes.md     # IA & progressive disclosure pattern definitions
├── CONTRIBUTING.md              # Step-by-step guide for adding signs
└── README.md
```

## Controlled Tags & Information Architecture Patterns
Each entry in `data/corpus.csv` is indexed by script type, physical medium, and information-design pattern:
* **Scripts (`script_types`):** `ottoman_arabic`, `modern_latin`, `karamanlidika`, `armenian_turkish`, `multilingual`
* **IA & UI Patterns (`ia_ui_patterns`):**
  * `dual_script_transition`  Parallel or transitional lettering bridging legacy and modern scripts.
  * `progressive_disclosure`  Layered signage revealing high-level orientation first and detailed rules on closer inspection.
  * `visual_hierarchy`  Typographic scale, color contrast, and iconography used to guide rapid navigation.
  * `deprecation_notice`  Overpainted, corrected, or superseded civic instructions.

## How to Contribute
You do not need to know how to code or use Git to add to this archive:
1. **No-Code Upload:** Open the **[Issues](../../issues)** tab, select **Submit a Civic Sign**, and drag-and-drop your photo into the form.
2. **Pull Request:** Upload your image to [Wikimedia Commons](https://wikimedia.org) under `CC BY-SA 4.0` and add a row to `data/corpus.csv`.

See [CONTRIBUTING.md](CONTRIBUTING.md) for photo privacy guidelines and formatting rules.

## License & Citation
* **Metadata & Documentation:** Released under [CC BY 4.0](https://creativecommons.org).
* **Signage Photography:** Hosted on Wikimedia Commons and released under [CC BY-SA 4.0](https://creativecommons.org).

**Maintainer:** Brit Van Blake — *Structure, Insight, Impact*
