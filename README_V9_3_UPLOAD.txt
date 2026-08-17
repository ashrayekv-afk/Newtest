KCN VERSION 9.3 — LEGACY HISTORY FORMAT SUPPORT

Minimal update files:
- kcn_dual_calculator_app.py
- pentacam_component_index.html
- pentacam_component_app.js

Version 9.4 supports:
1. Current Continuum PdfReport filenames.
2. Older history filenames containing _od_/_os_ and DDMMYYYY_HHMMSS.
3. Six-page legacy report groups, with the final three pages mapped to KC-Staging, Belin/Ambrósio, and ABCD progression if title OCR is inconclusive.
4. Automatic longitudinal ordering from legacy timestamps.
5. Source-page previews and editable extracted values before confirmation.

After uploading, reboot Streamlit and hard-refresh the browser. Confirm the app shows Version 9.4 and component footer Version 2.4.


VERSION 9.4 BAD-D FIX
---------------------
BAD-D now uses a fail-safe cascade: exact final D box, dynamic rightmost colored-box detection, full bottom-row semantic parsing, and ABCD progression-table fallback.
