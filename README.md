# Global Postal Code Validator & Finder

A browser-based tool that validates and finds postal codes for vendor master data across ~150 countries. Upload an Excel/CSV vendor file and get one final postal code per vendor, with a status, confidence score and plain-English comment, plus a data quality report.

**Live demo:** https://aditya-kapse.github.io/postal-code-validator/

📄 **User Guide / SOP:** [Postal_Code_Validator_SOP.pdf](Postal_Code_Validator_SOP.pdf) – step-by-step procedure with marked-up screenshots, status meanings, troubleshooting and a worked example.

## Features
- **Format check first (offline):** country-specific postal code rules, spacing/case fixes, leading zeros, placeholders, countries without postal codes.
- **Online verification:** compares results from ArcGIS World Geocoder, OpenStreetMap Nominatim, Open-Meteo (GeoNames) and Zippopotam.us using a weighted scoring model.
- **Clear outcome per row:** Confirmed, Format fixed, Corrected, Found, Review, Not verified, Not found – with a confidence score and comment.
- **Robust error handling:** timeouts, rate limits, blocked sites and server errors are retried or paused automatically; falls back to format-only checks if no site is reachable.
- **Speed:** parallel processing in a background worker, per-site rate limiting, caching, and each repeated address checked only once.
- **Duplicate detection:** flags vendors that share the same address.
- **Data Quality Report:** quality score, field completeness, issue breakdown, confidence distribution and country-level table – with clickable charts, Excel export and print/PDF.
- **Single HTML file:** no installation or server; vendor data is processed in the browser.

## Tech
HTML, CSS, vanilla JavaScript, Web Workers, built-in Excel (.xlsx) reader/writer with no external libraries, public geocoding APIs.

## How to use
1. Open the page and upload an Excel or CSV vendor file.
2. Check the auto-detected column mapping (Postal Code and Country are required).
3. Click **Check all rows** and download the Excel result or view the Data Quality Report.

See the [User Guide / SOP](Postal_Code_Validator_SOP.pdf) for full details.
