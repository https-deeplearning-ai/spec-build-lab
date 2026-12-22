# Proposed pattern card: Document AI: From OCR to Agentic Doc Extraction

*Proposed, not confirmed. Written because the course has no pattern card yet; it waits for the owner's confirmation. Lesson numbers follow the transcripts.*

## The one kind of program (P1)

A program that reads documents (scans, photos, PDFs) as pictures of a page, splits each page into typed regions with their locations, and turns them into structured data: the fields a schema asks for, each value traced back to the place on the page it came from.

## Pattern card

**1. Each page is split into typed regions, and each region keeps its location.** The program does not treat a page as one block of text. It finds the regions on the page (text, title, table, chart or figure, and so on) and gives each one a type, a position on the page and an id.
- Lesson 6: "Rather than treating a document as a corpus of raw text, layout detection identifies meaningful regions on the page and figures out where they are and what they represent. It distinguishes between paragraphs, tables, figures, headers, footers, and captions."
- Lesson 6: "The moment we flatten a document, structure is lost. columns and rows get mixed together, tables become meaningless floating text blobs."
- Lesson 8: "Vision-First means that we treat documents as visual objects where the meaning is encoded in the layout, structure, and spatial relationships."
- Lesson 9: "you'll notice bounding boxes of different colors for the different chunk types [...] notice also that each chunk has a unique identifier in addition to the type."

**2. The parsed text follows the order a person would read it, and keeps its structure.** Text from multi-column pages is not mixed across columns. Tables stay tables in the output text. Each piece of the text is tagged with the id of the region it came from.
- Lesson 5 (shown failing without layout): "what we've learned about PaddleOCR is that it is not able to handle these multi-column layouts and runs the risk of garbling your text"; and with layout detection: "the layout model is now really going to help keep this text together."
- Lesson 6: "Layout tells us where things are. Reading order tells us in what sequence a human would actually read them."
- Lesson 2: "Markdown or HTML, which is designed for humans like us and LLMs. This preserves structures like headers, tables, and lists, and is perfect for feeding into LLMs."
- Lesson 9: "Conveniently, the identifier is included along with the markdown content for each one of these chunks."

**3. Charts, figures and tables are read from the image, not only from their recognized characters.** Visual regions are interpreted as pictures, so a chart's values and a table's rows and columns survive.
- Lesson 5 (shown failing): the chart's axis labels "are now completely out of context [...] there's really no way of understanding that these were Y-axis labels or that they actually belonged to a chart which was ignored completely."
- Lesson 6: "OCR only captures text. It misses visual information, images, charts, diagrams, spatial relationships, and visual context. So even with perfect reading order, you're working with incomplete information."
- Lesson 7: the chart tool extracts "visual information about the trends. and data points that cannot be determined from OCR text alone."

**4. Fields are extracted by meaning, against a declared schema.** The user states the fields they want (names, types, descriptions). A model reads the parsed content and returns those fields as structured data. Fixed patterns over raw text are not the extractor.
- Lesson 3 (shown failing): "It misses the tax line entirely, and it grabs the wrong total. it grabs the subtotal first. [...] This is a fundamental flaw of rules interacting with noisy OCR data. Regex doesn't equal understanding."
- Lesson 3: "the agent returned structured JSON and it picked up the right tax and the total instead of the subtotal. So you didn't have to create any rules or templates to achieve this."
- Lesson 9: "the extraction step combines the markdown from the parse step together with a schema [...] each field has a fairly robust description. The more descriptive you are, the more likely you are to get what you want when you go to extract these fields."

**5. Every extracted value points back to where it came from.** Each value carries a reference to the region (or, for tables, the cell) it was read from, so the program can show that part of the page.
- Lesson 8: "Users who receive a lot of user-supplied documents need the ability to extract specific information from those documents. and the ability to trace that back to the original."
- Lesson 9: "in the extraction metadata, we see the references for where that information was obtained. This 0-a is one of the table cells from chunk 9 [...] These two responses combined with the parse result give me all the information I would need to actually build a user interface to display back to the user the fields that they wanted and exactly the portion of the document that that came from."
- Lesson 10: "If you're building a document processing system, say with human in the loop, it can be really helpful to draw the human's eyes to the specific fields where those extracted values were found."
- Lesson 9 notebook summary: "Visual grounding: Every extracted value can be traced to its source location."

**6. Values are reported as the document has them.** A value is returned as written, not corrected or guessed. A field the document leaves blank is reported as not found, not filled in.
- Lesson 3 (shown failing): "instead of picking up the actual answer by the student, which was is, it overcorrected and came up with are as the answer, which is not what we want."
- Lesson 5: "notice that the task instructs do not correct any grammatical errors [...] the incorrect grammatical answer has stayed true to the student's original response. [...] we don't want the LLM overwriting the student's response."
- Lesson 5: "this ByteNet and this Deep-Att are correctly noted as not found, because they are blank areas in the original table."

## Considered but left off the card

- **Which engine does the parsing (one document-extraction API, or OCR + reading-order model + layout detection + VLM tools).** Lessons 7 and 9 build the same behavior in two ways; it is a choice of how, so it belongs in the questions, not on the card.
- **An agent loop (ReAct, tool calls) that decides which tool to run.** Used in Lessons 3, 5 and 7, but the final extraction pipeline (Lesson 10) calls parse and extract directly; it is one way to build items 3-4, not the essence.
- **OCR alone, and fixed patterns (regex) over OCR text.** Shown failing (Lessons 3, 5); this makes it an excluded option (5.3), not a card item.
- **Document categorization and routing to a per-type schema (Lesson 10).** A feature of the full loan pipeline; a single known document type is still this pattern.
- **Cross-document checks: name matching, year check, asset totals (Lesson 10).** Business rules of the course's example on top of the extracted fields, not the pattern.
- **Drawing boxes on the page and a summary table (Lessons 9, 10).** Ways to show the output; item 5 only requires that the reference exists.
- **Per-page parsing (`split="page"`), using only the first page to classify (Lesson 10).** A setting of the full program.
- **Image cleanup (deskew, denoise), confidence scores, model version choice (dpt-1 vs dpt-2).** Settings or parts of one engine.
- **Question answering over the parsed chunks with retrieval (RAG: embed, store, retrieve, answer with grounding images) (Lessons 11, 12).** Another lesson's program that consumes the parsed, grounded chunks; it does not change the extraction stages. Left for the owner to decide whether to offer it.
- **Cloud deployment, event-driven parsing on upload, managed knowledge base, agent memory (Lessons 13, 14).** Deployment and a chatbot built on the RAG program; it does not change the extraction stages.
- **Chunk-level vs page-level embedding, hybrid search with metadata filters (Lessons 11, 12).** Only relevant to the RAG program.
