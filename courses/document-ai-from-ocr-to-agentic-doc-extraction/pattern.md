# Pattern card: Document AI: From OCR to Agentic Doc Extraction

*Confirmed by the owner on 2026-12-22.*
*Drafted by a fresh general-purpose agent on Opus 5.5 (claude-opus-5-5) with guide v2.9, as `pattern-proposed.md` (6 items). Every quote was checked against `materials/` by grep: all 29 fragments found, each in the lesson claimed; two had small wording slips (a Lesson 2 quote cut mid-sentence, a notebook quote with its bold dropped), and the notebook one is given exactly below. Each item was reviewed with the owner by one test: what does requiring it cost a learner's build, and does the course show the path it closes failing?*
*Changes from the proposal:*
- *The program: kept as proposed, field extraction (Lessons 3–10) over question answering (Lessons 11–14). The course calls them "the two primary use cases, field extraction and RAG"; both build on the same parse step. Suggested by Claude (the orchestrator) and accepted by the owner.*
- *Item 1 (typed, located regions): kept as proposed. The owner's decision.*
- *Proposed item 2 (reading order, structure, region ids): reduced to "each piece of text keeps its block's id" (item 2 below); putting the blocks in reading order becomes a learner question (see below). Suggested by Claude (the orchestrator) and accepted by the owner.*
- *Proposed item 3 (charts, figures and tables read from the image): dropped from the card and made a learner question (see below), because requiring it makes every build carry a vision model even for text-only documents. The owner's own edit.*
- *Proposed items 4 (extraction by meaning against a schema) and 5 (every value traced to its source): kept as proposed, now items 3 and 4. The owner's decisions.*
- *Proposed item 6 (values as the document has them): reduced to "a blank field is reported as not found; no value is invented" (item 5 below). "As written" was dropped because the course's own schemas convert values to numbers (Lessons 9–10 notebooks); correcting what the document says becomes a learner question (see below). Suggested by Claude (the orchestrator) and accepted by the owner.*
- *Offered from other lessons: question answering over the parsed document (Lessons 11–12). Suggested by Claude (the orchestrator) and accepted by the owner. Cloud deployment on AWS (Lessons 13–14) is not offered: the owner's decision, since a learner can extend their own build after completing it.*

*Learner questions recorded for the generator (the owner's decisions): three parts of the proposal are to be offered in the spec as questions the learner answers about their own documents, not fixed for every build:*
- *(a) Reading charts, figures and tables from the image (a vision model per region, or the extraction API) versus OCR text alone. For documents that contain charts or tables. Lessons 5, 6, 7.*
- *(b) Putting the blocks in reading order with a reading-order step versus plain top-to-bottom order. For multi-column or mixed layouts. Lessons 5, 6, 7.*
- *(c) Reporting values exactly as written versus cleaning them up (typos, grammar). The course shows correcting going wrong where the original wording matters (Lesson 3). Converting a value to the type the schema asks for is allowed either way.*

*Lesson numbers are transcript numbers. Notebook quotes name the lab's transcript lesson.*

**The one kind of program:** A program that reads documents (scans, photos, PDFs) as pictures of a page, splits each page into typed regions with their locations, and turns them into structured data: the fields a schema asks for, each value traced back to the place on the page it came from.

## What every build keeps

**1. Each page is split into typed regions, and each region keeps its location.** The program does not treat a page as one block of text. It finds the regions on the page (text, title, table, chart or figure, and so on) and gives each one a type, a position on the page and an id.
- Lesson 6: "Rather than treating a document as a corpus of raw text, layout detection identifies meaningful regions on the page and figures out where they are and what they represent. It distinguishes between paragraphs, tables, figures, headers, footers, and captions."
- Lesson 6: "The moment we flatten a document, structure is lost. columns and rows get mixed together, tables become meaningless floating text blobs."
- Lesson 8: "Vision-First means that we treat documents as visual objects where the meaning is encoded in the layout, structure, and spatial relationships."
- Lesson 9: "you'll notice bounding boxes of different colors for the different chunk types [...] notice also that each chunk has a unique identifier in addition to the type."

**2. Each piece of the parsed text keeps the id of the block it came from.** The text the extractor reads is still linked to its regions, so a value read from it can be traced to its place on the page (item 4).
- Lesson 9: "Conveniently, the identifier is included along with the markdown content for each one of these chunks."
- Lesson 5: "the layout model is now really going to help keep this text together."

**3. Fields are extracted by meaning, against a declared schema.** The user states the fields they want (names, types, descriptions). A model reads the parsed content and returns those fields as structured data. Fixed patterns over raw text are not the extractor.
- Lesson 3 (shown failing): "It misses the tax line entirely, and it grabs the wrong total. it grabs the subtotal first. [...] This is a fundamental flaw of rules interacting with noisy OCR data. Regex doesn't equal understanding."
- Lesson 3: "the agent returned structured JSON and it picked up the right tax and the total instead of the subtotal. So you didn't have to create any rules or templates to achieve this."
- Lesson 9: "the extraction step combines the markdown from the parse step together with a schema [...] each field has a fairly robust description. The more descriptive you are, the more likely you are to get what you want when you go to extract these fields."

**4. Every extracted value points back to where it came from.** Each value carries a reference to the region (or, for tables, the cell) it was read from, so the program can show that part of the page.
- Lesson 8: "Users who receive a lot of user-supplied documents need the ability to extract specific information from those documents. and the ability to trace that back to the original."
- Lesson 9: "in the extraction metadata, we see the references for where that information was obtained. This 0-a is one of the table cells from chunk 9 [...] These two responses combined with the parse result give me all the information I would need to actually build a user interface to display back to the user the fields that they wanted and exactly the portion of the document that that came from."
- Lesson 10: "If you're building a document processing system, say with human in the loop, it can be really helpful to draw the human's eyes to the specific fields where those extracted values were found."
- Lesson 9 notebook: "**Visual grounding**: Every extracted value can be traced to its source location"

**5. No value is invented: a field the document leaves blank is reported as not found.**
- Lesson 5: "this ByteNet and this Deep-Att are correctly noted as not found, because they are blank areas in the original table."

## Offered from other lessons

- **Question answering over the parsed document (Lessons 11, 12):** for a learner who also wants to ask free-form questions about their documents, not only pull fixed fields. The parsed blocks are embedded and stored, the closest ones are retrieved for a question, and the answer shows the blocks it used with their place on the page.
  - Lesson 11: "You'll first use ADE to parse the documents. Then store the parsed chunks in a vector database and retrieve them to answer questions about your documents."
  - Lesson 11: "verify every result visually using grounding images."
