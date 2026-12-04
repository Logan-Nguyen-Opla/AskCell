# docs

**`PhuLucVI.docx`/`.pdf`** — Phụ lục VI, the AI/digital-tool declaration
required for the national-round submission (Công văn 7292/BGDĐT-GDPT),
matching the official form's table layout exactly, filled in with the
team/school info and prompt-log summary. `.pdf` is print-ready as-is.

**`PhuLucIV.docx`/`.pdf`** — Phụ lục IV, the legal/risk paperwork: phiếu
IVa (school risk approval, mục 8 ticked "Không") and IVb (integrity
commitment), filled in with real team/school/guardian info. IVb's
signature dates are set to the project's actual start date (20/04/2026),
since the form itself requires the commitment to be signed before
research began. Phiếu IVc/IVd aren't attached -- the BioTuring/Gene
Solutions contact was a feedback meeting only, not supervised off-site
work or a research subject providing data.

---

**`AskCell-Bao-Cao-Nghien-Cuu.html`** — the formal Vietnamese-language research
report (báo cáo nghiên cứu) for a school science-fair submission, following the
competition's required format (A4, 3/2/2/2 cm margins, Times New Roman 14,
single spacing, cover page + mục lục + 5 chapters + references). Regenerate
the PDF with any Chromium browser:

```bash
chrome --headless --disable-gpu --no-pdf-header-footer \
  --print-to-pdf=docs/AskCell-Bao-Cao-Nghien-Cuu.pdf \
  file:///absolute/path/to/docs/AskCell-Bao-Cao-Nghien-Cuu.html
```

On Windows, `chrome` is usually
`"C:/Program Files/Google/Chrome/Application/chrome.exe"`, and `msedge.exe`
works identically. The mục lục's page numbers are hand-estimated and should
be checked against the actual PDF pagination before submission; the
reference list (6 sources) was verified against real published papers, not
generated from memory alone.
