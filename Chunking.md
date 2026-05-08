Library: LangChain Text Splitters
Chunking uses a two-stage approach: structure-based splitting first, then recursive text splitting as a fallback for oversized sections.

Stage 1 — Structure-Based Splitting
The document is first split by detected section boundaries, not by character count. Heading detection works by scoring each extracted text block across four signals:

Font size larger than surrounding body text
Bold font flag set
All-caps text
Numbered patterns (1., 2.1, Section 3, etc.)

No single signal is reliable alone — plenty of bold text is not a heading — but scoring across all four gives high confidence. Once headings are identified, the document is divided into sections, and each section becomes the base unit for a chunk.
This produces semantically meaningful chunks that respect the document's own structure rather than cutting arbitrarily mid-paragraph.

Stage 2 — Recursive Text Splitting
When a section is too large to fit within the chunk size limit, RecursiveCharacterTextSplitter from LangChain is applied to that section. It respects natural boundaries — trying paragraph breaks first, then sentences, then words — only splitting mid-sentence as a last resort. This keeps the resulting sub-chunks as coherent as possible.

Separate Chunk Types
Chunks are typed as text, table, or image. This matters because they need to be handled differently downstream — a table chunk is formatted as markdown, an image chunk stores a reference or base64 blob, and a text chunk is plain prose. Keeping content_type in metadata lets retrieval and generation steps treat them appropriately rather than pushing everything through the same path.

Metadata per Chunk
Each chunk carries: page, section_title, chunk_index, and content_type. The section title in particular directly improves RAG retrieval quality — when a query comes in, the section title gives the retriever extra signal about what the chunk is about, beyond just matching against its content.