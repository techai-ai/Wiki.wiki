PDF Processing Pipeline — Design Decisions

Extraction
Library: PyMuPDF (fitz)
PyMuPDF was the right call here because it is the fastest pure-Python PDF renderer available — it wraps MuPDF, a C library, so text extraction is nearly instant compared to pdfminer or pdfplumber. More importantly, it gives structured output, not just a raw text dump.

Text — extract_text.py
page.get_text("dict") returns blocks with full metadata — bounding box, font size, font flags, and span-level detail. That font and bbox information is what makes heading detection in the chunking stage possible later. Without it at extraction time, you would have no signal to differentiate a heading from body text.
Sort order is computed from bbox coordinates (top-to-bottom, left-to-right) because PDF internal ordering is notoriously unreliable — elements are stored in draw order, not reading order.

Tables — extract_tables.py
page.find_tables() was added in PyMuPDF 1.23 and is genuinely good for native PDFs — it detects tables by looking at line and rect geometry on the page rather than trying to infer structure from text spacing.
The key advantage over alternatives like Camelot or tabula-py is zero extra dependencies. Camelot requires ghostscript; tabula-py requires a JVM. Both add significant overhead for a feature PyMuPDF now handles natively within the same library context already in use.

Images — extract_images.py
page.get_images() returns image XObjects embedded in the PDF along with their metadata. The 40,000px threshold (roughly 200×200) filters out decorative elements — bullets, dividers, small icons — that would pollute chunks with useless image entries.
Size is computed from the raw image dimensions, not the rendered bbox, so a tiny logo scaled up on the page still gets correctly filtered.
