# Field Guide: Information Architecture (IA) & UI Patterns in Civic Signage

This reference defines the controlled tags used in `data/corpus.csv` and `schema/corpus_schema.json`. Use these definitions when tagging historical inscriptions, transition-era plaques, and modern public wayfinding across Türkiye.

---

## 1. Script Tags (`script_types`)

* **`ottoman_arabic`**: Turkish written in the Perso-Arabic script used prior to the November 1928 Alphabet Reform (*Harf Devrimi*), including *rik'a*, *sülüs*, and *talik* calligraphic styles on stone *kitabe*, fountains, and institutional headers.
* **`modern_latin`**: Post-1928 Turkish written in the 29-letter Latin-based Turkish alphabet.
* **`karamanlidika`**: Turkish spoken language printed or inscribed using the Greek alphabet, historically used by Turkish-speaking Orthodox Christians.
* **`armenian_turkish`**: Turkish spoken language printed or inscribed using the Armenian alphabet, widely used in 19th- and early-20th-century Istanbul publishing and signage.
* **`multilingual`**: Signs displaying two or more distinct languages side by side (e.g., Turkish, English, Arabic, or Russian in modern transit hubs and historic districts).

---

## 2. Information Architecture & UI Tags (`ia_ui_patterns`)

### `dual_script_transition`
* **Definition:** Any physical surface where two writing systems appear together; or where a newer script directly overlays, replaces, or parallels an older script to help readers bridge a linguistic shift.
* **Look For:**
  * Buildings displaying both an original Ottoman Arabic stone inscription above the entrance and a post-1928 Latin plaque below it.
  * Street signs or commercial storefronts pairing phonetic Latin spellings with legacy script layouts.
* **Modern UI Parallel:** Side-by-side legacy-to-new interface migrations, inline tooltips, and onboarding overlays during system cutovers.

### `progressive_disclosure`
* **Definition:** Spatial layering that gives pedestrians or transit riders only the primary directional cue they need at a distance, revealing secondary rules, schedules, or detailed instructions only as they move closer.
* **Look For:**
  * Marmaray, metro, and ferry terminal totems using high-contrast line numbers/colors at eye-level from 30 meters away, paired with fine-print fare rules and transfer maps at arm's reach.
  * Museum or historic complex entry plaques separating a bold landmark title from smaller historical context paragraphs.
* **Modern UI Parallel:** Collapsible accordions, summary cards with "Read more" drawers, and stepped user flows that prevent cognitive overload.

### `visual_hierarchy`
* **Definition:** Intentional use of typographic scale, weight, color blocking, alignment, and iconography to establish reading order without requiring the viewer to read every word.
* **Look For:**
  * Municipal street signs (*sokak* vs. *cadde*) using distinct background colors, borders, and postal code placement to distinguish main avenues from side streets.
  * Regulatory notices using red/yellow warning headers above plain-text compliance rules.
* **Modern UI Parallel:** H1/H2/H3 heading scales, primary vs. secondary action buttons, and semantic status badges.

### `deprecation_notice`
* **Definition:** Physical evidence of retired, corrected, or superseded civic instructions left visible in public space.
* **Look For:**
  * Chiseled-out or plastered-over pre-1928 inscriptions, crossed-out former street names on older enamel plates, or pasted-over transit route stickers.
* **Modern UI Parallel:** Deprecation banners, redirect notices, and version-control changelogs in technical documentation.

---

## 3. City Code Prefixes (`record_id`)

Format every `record_id` as `CITYCODE-YYYY-NNN` (e.g., `IST-2027-001`):
* **`IST`**: İstanbul
* **`IZM`**: İzmit (Kocaeli)
* **`BUR`**: Bursa
* **`EDI`**: Edirne
* **`ANK`**: Ankara
* **`OTH`**: Other Turkish municipalities (specify city name in the `city` column)
