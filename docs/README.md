# docs

**`PhuLucVI-KhaiBao-AI.docx`/`.pdf`** — Phụ lục VI, the AI/digital-tool
declaration required for the national-round submission (Công văn
7292/BGDĐT-GDPT), matching the official form's table layout exactly. The
`.pdf` is print-ready as-is; open the `.docx` to fill in the blank personal
fields (marked with blank underscores) before printing a final copy.

**`PhuLucIV-HoSoPhapLy.docx`/`.pdf`** — Phụ lục IV, the legal/risk
paperwork: phiếu IVa (school risk approval) and IVb (integrity commitment),
left completely blank on purpose for full hand-filling (no mix of typed and
handwritten fields). Last page is an internal-only note (not for
submission) on why phiếu IVc and IVd aren't attached.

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
