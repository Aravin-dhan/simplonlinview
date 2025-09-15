Simple Online Document Viewer
================================

Open and view common document formats directly in your browser, and copy text from them easily. All processing happens locally in your browser — no uploads.

Supported formats
- PDF: rendered with selectable text overlay; text extraction for search/copy
- DOCX: converted to HTML (text, basic formatting)
- XLSX: displayed as HTML tables (per sheet); copy as TSV
- PPTX: slide text extracted and listed per slide (copy per slide or all)

Note: Legacy binaries (.doc, .xls, .ppt) are not supported. Convert them to the modern formats if needed.

Quick start
1. Open `index.html` in a modern browser (Chrome, Edge, Firefox, Safari).
2. Drag one or more files into the drop area, or click “Add files”.
3. Switch between files using tabs. Use controls to navigate (PDF pages, Excel sheets) and copy.

Full‑text search
- Search box in the header searches the current document or all open documents.
- Press Enter or F3 for next match (Shift+Enter for previous).
- For PDFs, hits are listed by page and highlighted on the text layer.
- For XLSX, results are grouped by sheet and switches the sheet on navigation.

Copying text
- Use the "Copy all text" button to copy everything shown.
- For PPTX, use "Copy all slide text" to copy extracted slide content.
- For PPTX, each slide also has “Copy slide text”.
- For XLSX, use “Copy sheet as TSV” to quickly paste into spreadsheets.
- For PDF, use “Copy all text” to extract text from all pages.

Privacy
All work is done client-side using JavaScript libraries: pdf.js, Mammoth, SheetJS, and JSZip. No data leaves your machine.

Troubleshooting
- If PDF pages look blank, refresh the page. Some browsers require network access to load the PDF worker from CDN.
- If a DOCX looks unstyled, Mammoth prioritizes semantic content over exact layout.
- If XLSX tables look odd, try widening the window; wide sheets can exceed the viewport.
- PPTX extraction focuses on text; images and complex diagrams are not rendered.

Shortcuts
- Ctrl/Cmd+O: Open file picker
- Ctrl/Cmd+F: Focus search
- F3 or Enter in search: Next match (Shift for previous)
- Ctrl/Cmd+W: Close current tab
