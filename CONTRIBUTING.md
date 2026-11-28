# Contributing to the Türkiye Civic Legibility Corpus

Thank you for helping document historical script transitions, civic wayfinding, and public typography across Türkiye! Anyone can contribute photos and metadata, whether or not you use Git.

## Photo & Privacy Guidelines
* **Focus on Public Information:** Photograph street signs, transit maps, building plaques, memorial inscriptions, and public notices.
* **Protect Privacy:** Crop or blur identifiable faces, private home interiors, and vehicle license plates before uploading.
* **Keep Text Legible:** Shoot straight-on whenever possible so the lettering and layout hierarchy are clear.
* **Open Licensing:** All submitted photos must be your own original work and released under a **CC BY-SA 4.0** license.

---

## Option 1: Non-Technical Submission (No Coding Required)
1. Go to the **Issues** tab in this repository and click **New Issue**.
2. Select the **Submit a Civic Sign** template.
3. Drag and drop your photo directly into the issue description box.
4. Fill in the city, neighborhood, approximate address or GPS coordinates, and any notes about the script or sign material.
5. Submit the issue. A maintainer will verify the metadata, upload the image to Wikimedia Commons, and add your record to `corpus.csv`.

---

## Option 2: Direct Pull Request (For Git Users)
1. Upload your full-resolution image to [Wikimedia Commons](https://wikimedia.org) under `CC-BY-SA-4.0` and copy the file URL.
2. Fork this repository and open `data/corpus.csv`.
3. Add a new row following the exact column headers in `schema/corpus_schema.json`.
4. Use standardized tags for `script_types` (`ottoman_arabic`, `modern_latin`, `armenian_turkish`, `karamanlidika`, `multilingual`) and `ia_ui_patterns` (`progressive_disclosure`, `visual_hierarchy`, `dual_script_transition`, `deprecation_notice`).
5. Submit a **Pull Request** with your `record_id` in the title.
