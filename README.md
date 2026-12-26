# Quarantix

Deterministic, zero-LLM multi-modal security scanner built for ForgeHacks Winter 2026.

## What It Scans
- **Text:** Mock secrets (`aws_key`), clean notes, and heuristic rules
- **Links:** URL hygiene, raw IP redirects, and redirect probes
- **Pictures:** EXIF summary, polyglot checks, and Tesseract OCR phishing rules
- **Files:** Magic bytes, archives, entropy, and JSON audit export (`Copy JSON` / `Download JSON`)

## How to Run
1. Open `Quarantix.ipynb` in Google Colab.
2. Run the FastAPI/Uvicorn startup cell and expose it via a `trycloudflare.com` quick tunnel (temporary while the runtime stays active).

## Known Limitations
- Heuristic edge cases under tuning include low-contrast dark-mode OCR, extortion-lure phrasing, and lookalike payment domains.
