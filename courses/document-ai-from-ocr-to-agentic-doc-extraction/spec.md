# Spec: Grounded field extraction from document images

**What you're building:** a program that reads documents (scans, photos, PDFs) as pictures of a page, splits each page into typed regions with their locations, and pulls out the fields a schema asks for, each value traced back to the exact place on the page it came from. By default it re-creates the course's example: you drop a folder of loan-application uploads with meaningless names (a pay stub, a W-2, a bank statement, an investment statement, an ID), and you see the program work out what each document is, extract that kind's fields, draw boxes on the pages where each value was found, write one summary table, and flag problems across the documents (names that do not match, documents from different years), plus a total of the applicant's assets.

**What the recommended build needs to run:** a LandingAI Agentic Document Extraction (ADE) API key in `VISION_AGENT_API_KEY` (a LandingAI account; the course says a free key with initial free credits is available at va.landing.ai), and network access to that service. No other key, account or download.

**Fastest path:** answer "recommended build" at the first question. The build is finished when the offline tests pass. The `live` tests run once `VISION_AGENT_API_KEY` is set and are skipped until then; that is not a failure.

This file is self-contained: everything the build needs is here.

*Provenance: course "Document AI: From OCR to Agentic Doc Extraction"; materials used: transcripts (Lessons 1–15), notebooks rendered from the course repo (Lessons 3, 5, 7, 9, 10, 12, plus helper modules), slide descriptions (six decks), and the owner-confirmed pattern card of 2026-12-22; generated 2026-12-22 with guide v2.9 (2026-10-31).*

---

## 0. Before you build — REQUIRED (do this first)

You are the build agent. Before writing ANY code, you MUST ask the person you are building for
the questions in the next section. Do not skip this because the recommended answers look
complete: they exist so the build is reproducible, not because they fit this person's project.

1. **Use a structured question tool if you have one** (e.g. Claude Code's `AskUserQuestion`);
   otherwise list the question in your reply and ask.
2. **First question — recommended build, or choose?** Two options: the **recommended build**
   (every question takes its "(Recommended)" option — mostly the course's own choices, with a
   lighter stand-in wherever the course's choice needs setup the person may not have; the
   checklist in step 5 marks each place it differs from the course; to run for real it needs
   a LandingAI ADE API key in `VISION_AGENT_API_KEY` and network access), or **choose** question by
   question. Recommended → go to step 5. Choose → step 3.
3. **Ask ONE question at a time.** Show the question, its options with their "pick this when …"
   and setup cost, and the labels "(course default)" / "(Recommended)" /
   "(Recommended - course default)" exactly as written — no other labels. Say once, before the
   first question, that "(Recommended)" was fixed when this spec was written and does not
   reflect this person's setup. Use earlier answers to explain later options in the person's
   own terms, but never drop or change an option because of them. Skip a question only when its
   own "Ask only when …" condition is false, and say so in one line. A per-call limit of your
   question tool is never a reason to skip, merge or default a question.
4. **Asking ends your turn.** Write no code and touch no file until the person answers. Keep
   asking until every question is answered or skipped by its condition. Answers to some
   questions do not release the build; no reply is not an answer.
5. **Before the first line of code, print a checklist and write it to `resolved-decisions.md`:**
   every question with the chosen option's id and text, each marked `= course choice`,
   `≠ course choice (course used: <option>)`, `no course choice`, or `not asked (<condition>)`.
   Add one line per model role naming the current model you will use from the chosen provider;
   if you cannot tell, ask, and otherwise use the course's own model id and say it may need
   changing. For every chosen option that is not recommended, copy its "what to check" sentence
   into the checklist. On the recommended path, walk the person through every `≠` line and its
   reason. Start building only after the checklist is shown, written and confirmed. Leave out
   every part of the spec that exists only for an option not chosen.

---

## 1. Questions
C1–C2 are context questions (your documents, and whether they may leave your machine); C3–C10 follow the program's stages in order (parse, reading order, visual regions, document kind, extract, value wording, checks, questions over documents).

### C1. Which documents and fields will the program work on?
- **C1a (Recommended - course default): The sample loan-application kit.** Five sample documents for one applicant, five document kinds, a field list per kind, and cross-document checks, all defined in this spec (section 7). *Pick this when* you want to see the pattern work end to end first, or your use case is close to reviewing applicant paperwork. *Setup:* none.
- **C1b: Your own documents and fields.** You give a folder of your documents, name the document kinds you expect, and write a field list per kind (field name, type, plain description of what the field means); the sample kit stays in place for the offline tests. *Pick this when* you already have a document type you need data from (invoices, intake forms, certificates, reports); the course's advice is that the more descriptive each field's description is, the more likely you get what you want. *Setup:* your documents, and a field list per kind.
  - *What to check:* running on one of your own documents returns every field in its field list either with a value whose box is drawn on the place on the page where that value is printed, or as not found.

### C2. May your documents be sent to outside services?
- **C2a (Recommended - course default): Yes — hosted services are fine.** Pages are sent to a hosted document service (and, for some options, a hosted model provider) for parsing and extraction. *Pick this when* your documents may be processed by a third-party service under your organization's rules; the course sends every document to LandingAI's hosted API. *Setup:* the keys named by the options you pick (ADE key for the recommended build).
- **C2b: No — everything stays on this machine.** Parsing uses locally run text-recognition and layout models, and extraction uses a locally served language model; nothing is sent over the network. *Pick this when* your documents are sensitive (IDs, bank statements, medical records) and may not leave the machine; costs, from the course: a pipeline you assemble yourself "becomes hard to maintain, brittle across edge cases, and difficult to scale" as documents vary, and a local model may read charts and tables less accurately. *Setup:* downloads of the text-recognition, layout, reading-order and local language (and, if chosen in C5, vision) models; a local model server; several GB of disk, and a GPU helps.
  - *What to check:* with the network switched off, the full run on the sample documents completes and every extracted value still points to a block id with a box on the page.

### C3. What reads each page into typed, located blocks?
*Ask only when C2 is C2a.*
- **C3a (Recommended - course default): The hosted document-parsing service (ADE Parse).** One call per document returns every region on every page with its type (text, table, figure, logo, marginalia, attestation and so on), its box and its id, table cells with their own ids, and Markdown text in reading order; charts and figures come back as written descriptions. *Pick this when* you want the strongest parse with the least code; the course shows it handling charts, flowcharts, tables with missing gridlines, very large tables, handwriting, checkboxes, stamps and signatures with no extra configuration. *Setup:* ADE API key.
- **C3b: A parse pipeline you assemble yourself.** A locally run text recognizer finds every text line with its box, a locally run layout detector finds typed regions (text, title, table, chart, footer …) with boxes, each text line is placed in the region that contains it, and the program writes its own Markdown with block ids; reading order and how charts and tables are read are set by C4 and C5; extraction then uses a general language model. *Pick this when* you cannot get a LandingAI account, or want to see and control every step; costs, from the course: each component "must be tuned, monitored, and orchestrated manually", the layout detector sometimes splits one table into two or misses small print, and the pipeline grows brittle as documents become more varied. *Setup:* an OpenAI API key (for the language and vision models) and downloads of the text-recognition, layout and reading-order models.
  - *What to check:* each parsed page yields typed blocks with boxes from the layout detector, every recognized text line appears inside exactly one block's text under that block's id, and extracted values reference those ids.

### C4. In what order are the blocks of a page read?
*Ask only when C2 is C2b or C3 is C3b.*
- **C4a (Recommended - course default): A learned reading-order model.** A reading-order model (LayoutReader) takes the text boxes and predicts the sequence a person would read them in, so multi-column pages, sidebars and floating figures come out in a sensible order. *Pick this when* your documents have columns, sidebars, captions beside figures or mixed layouts; the course warns the model is "not perfect with some jumping around", and complex documents may need a fine-tuned model. *Setup:* a model download (no key).
- **C4b: Plain top-to-bottom, left-to-right order.** Blocks are sorted by their top edge, then their left edge. *Pick this when* your documents are single-column (forms, receipts, letters, statements); cost, from the course: coordinate-sorting rules "break down immediately" on columns, sidebars and floating elements. *Setup:* none.
  - *What to check:* on a two-column page, blocks come out ordered by top edge then left edge, and each block's text stays together under its own id.

### C5. How are charts, figures and tables read?
*Ask only when C2 is C2b or C3 is C3b.*
- **C5a (Recommended - course default): A vision model reads each chart, figure and table region from its cropped image.** The extractor gets the page text plus the list of regions, and can call a chart tool (chart type, axes, key data points, trends) or a table tool (headers, rows, values, notes) that sends only that region's cropped image to a vision model. *Pick this when* your documents contain charts, figures or tables whose values matter; costs, from the course: the vision model's chart data points are "close but not 100% accurate", and on complex tables it may struggle and hallucinate. *Setup:* a vision-capable model (hosted: OpenAI key; with C2b: a locally served vision model).
- **C5b: Recognized text only.** Chart, figure and table regions are still typed blocks with boxes, but their content is only the words the text recognizer found inside them; no vision model is called. *Pick this when* your documents are text-only, or charts and tables are never what you extract; cost, from the course: a chart becomes loose axis numbers with no meaning, and table rows and columns can get mixed up. *Setup:* none.
  - *What to check:* a chart region is still a typed block with its box, its text is only the recognized words inside it, and no vision model is called during the run.

### C6. Does the program work out what kind of document each file is?
- **C6a (Recommended - course default): Yes — sort each document into one of your declared kinds, then use that kind's field list.** The first page of each document is matched to one kind from a declared list (each kind with a short description), and the document is then extracted with that kind's field list. *Pick this when* one batch mixes different document kinds under meaningless file names, as uploads often are. *Setup:* none.
- **C6b: No — one field list for every document.** Every document in the folder is extracted with the same single field list; there is no kind step. *Pick this when* all your documents are the same kind (all invoices, all intake forms). *Setup:* none.
  - *What to check:* every document in the folder is extracted with the one field list, its document type in the summary is that field list's name, and no kind-matching call is made.

### C7. What turns the parsed page text into field values?
*Ask only when C3 is C3a.*
- **C7a (Recommended - course default): The hosted extraction service (ADE Extract).** It takes the document's Markdown and the field list, and returns each field's value plus the ids of the blocks or table cells the value was read from. *Pick this when* you parse with the same service and want references back to blocks and cells with no extra code. *Setup:* the same ADE API key.
- **C7b: A general language model asked for structured output.** A general model gets the Markdown (with its block and cell ids) and the field list, and is asked to return each field's value together with the ids it was read from. *Pick this when* you want to write the extraction instructions yourself or use a model provider you already pay for; cost, from the course: a language model reasons only as well as the text it is given, and may "overcorrect or hallucinate". *Setup:* an OpenAI API key.
  - *What to check:* for each field the model's reply names block or cell ids that exist in the parse, and a field the document leaves blank comes back as not found.

### C8. Are values reported exactly as the document writes them?
- **C8a (Recommended - course default): Exactly as written.** Spelling, grammar and wording are kept as on the page; only the conversion the field's type asks for is done (for example "$3,120.00" to the number 3120.00). *Pick this when* the original wording matters: legal names, student answers, anything someone may audit; the course shows a model "overcorrecting" a student's answer to what is grammatically right instead of what was written. *Setup:* none.
- **C8b: Cleaned up.** Obvious typos and grammar in text values are corrected before they are reported; type conversion as in C8a. *Pick this when* the values feed search or reporting where tidy text matters more than the exact original (product names, free-text descriptions); cost, from the course: correcting replaces what the document actually says, which it showed going wrong where the original wording mattered. *Setup:* none.
  - *What to check:* a misspelled word in a text field comes back corrected, and number and date values are unchanged.

### C9. Are the extracted values checked across documents?
- **C9a (Recommended - course default): Yes — cross-document checks.** After extraction, the program checks that all person-name fields agree, that all documents are from the same year, and adds up the declared amount fields into one total; mismatches are listed. *Pick this when* a batch belongs together (one applicant, one claim, one case) and a mismatch means something is wrong. *Setup:* none.
- **C9b: No checks.** The program writes the extracted fields, the summary table and the page highlights, and stops. *Pick this when* each document stands alone and nothing ties the documents in a folder together. *Setup:* none.
  - *What to check:* a run writes the summary table and the highlight images but no checks file.

### C10. Do you also want to ask free-form questions about your documents?
- **C10a (Recommended - course default): No — fields only.** The program pulls the fields in your field lists and nothing more. *Pick this when* you know in advance which values you need. *Setup:* none.
- **C10b: Yes — add question answering over the parsed blocks.** Each parsed block is turned into a vector and stored in a local vector database; for a question, the closest blocks are retrieved, a model answers from them only, and the answer lists the blocks it used with their page and a cropped image of each. *Pick this when* you also want to ask things you cannot list as fields ("what are the biggest risks?", "how did this trend year over year?"); costs, from the course: retrieved blocks are only semantically similar, so some are tangential and the number retrieved and the similarity cut-off need tuning. *Setup:* an OpenAI API key for the embedding and answer models (with C2b: locally served models), and a local vector database.
  - *What to check:* a question whose answer sits in one sample block returns an answer that names that block's id and page with a crop of its box, and a question the documents cannot answer gets "I don't know" instead of a guess.

## 2. Departures from the course

1. **A command-line program, not notebooks.** The course runs everything cell by cell in notebooks; the build is a program you run on a folder.
2. **Sample documents are written for this spec.** The course used anonymized real documents; the five sample documents here are invented, with facts listed in section 7.
3. **Offline tests use a scripted stand-in for the hosted service.** Addition: the course always called the live API. The stand-in returns fixed parse and extract replies for the sample files so tests run without a key; the real service is used whenever `VISION_AGENT_API_KEY` is set and the stand-in is not requested.
4. **Every field may be blank.** The course's field lists declared every field as required text or number. Here every field also accepts "no value", so a field the document leaves blank can be reported as not found (pattern card item 5).
5. **Kind descriptions are sent with the kind list.** The instructor says the kind list comes "with a rich description of what each might look like"; the course code keeps those descriptions in a helper that does not appear to reach the request. The build includes each kind's description in what it sends.
6. **The year check gives a verdict.** The instructor says to "check that all of these documents are from the same year"; the course code only prints a table of years. The build reports the table and a same-year yes/no.
7. **An annotated image is saved for every document.** The instructor says each of the five is saved as an annotated image; the course helper, for image files (not PDFs), writes every one to the same file name in the working folder, so each overwrites the last. The build saves one per document page in that document's folder.
8. **A value whose reference cannot be found is flagged.** Addition: if the extractor returns a reference id that is not a block or cell of the parse, the value is kept but marked `unverified` (pattern card item 4).
9. **Documents are processed in file-name order.** Addition: the course processed files in whatever order the folder listing gave; sorting makes runs reproducible.
10. **The summary table is written to a file.** The course displayed it as a table in the notebook; the build writes `summary.csv`.
11. **Current library releases.** The course's library versions are not shown in the materials; the build uses current releases (section 4).

---

## 3. Objective

Turn a folder of document images and PDFs into schema fields whose every value is tied to a typed, located block on the page, with page highlights, a summary table and cross-document checks.

## 4. Tech stack, versions and secrets

- **Language:** Python, current release. Package name `doc_fields` (importable), command `python -m doc_fields`.
- **Libraries (current releases):** the LandingAI ADE Python SDK (course name `landingai_ade`) for parse and extract; `pydantic` for field lists (the course accepted field lists as Pydantic classes or plain JSON Schema and converted Pydantic to JSON Schema before sending); `pymupdf` to render PDF pages; `Pillow` to draw on page images; `pandas` for the summary table (as the course did); `python-dotenv` to load a `.env` file; `pytest` for tests.
- **Framework behaviour:** where the course left something to the SDK (retries, timeouts), keep the current SDK's behaviour and note in the checklist how the release provides it.
- **Secrets:** read `VISION_AGENT_API_KEY` (and `OPENAI_API_KEY` if an option needs it) from the environment; load a `.env` file if present, letting it override the environment as the course did. Never write a key into code, logs, results or tests. `.env` is listed in `.gitignore`.

## 5. Input/output contracts

### 5.1 Command

`python -m doc_fields run <input_folder> --out <output_folder> [--stand-in]`

- `<input_folder>`: the applicant folder. Its name is the `applicant_folder` value.
- `--stand-in`: use the scripted stand-in service (7.2) instead of the hosted service. Also selected by the environment variable `DOC_FIELDS_STAND_IN=1`.
- Exit code 0 on success; non-zero with a one-line message on error.

### 5.2 Output layout (`<output_folder>`)

```
results/<document stem>/parse.json            normalized parse (5.3)
results/<document stem>/extraction.json       kind and fields (5.4)
results/<document stem>/page_<N>_annotated.png    every block outlined, N from 1
results_extracted/<document stem>/page_<N>_annotated.png   only extracted fields' blocks outlined; written only for pages holding at least one
summary.csv                                   (5.5)
checks.json                                   (5.6; only when C9 is C9a)
```

### 5.3 `parse.json` (JSON Schema, abridged)

```json
{
  "type": "object",
  "required": ["document_name", "pages", "blocks", "cells", "markdown", "page_markdown"],
  "properties": {
    "document_name": {"type": "string", "description": "file name with extension"},
    "pages": {"type": "integer", "minimum": 1},
    "blocks": {"type": "array", "items": {
      "type": "object",
      "required": ["block_id", "type", "page", "box", "markdown"],
      "properties": {
        "block_id": {"type": "string", "minLength": 1, "description": "opaque id from the parser"},
        "type": {"type": "string", "minLength": 1, "description": "parser's region type, e.g. text, table, figure, logo, marginalia, attestation"},
        "page": {"type": "integer", "minimum": 0, "description": "0-based page index"},
        "box": {"$ref": "#/$defs/box"},
        "markdown": {"type": "string"}
      }}},
    "cells": {"type": "array", "items": {
      "type": "object",
      "required": ["cell_id", "block_id", "page", "box"],
      "properties": {
        "cell_id": {"type": "string", "minLength": 1},
        "block_id": {"type": "string", "description": "the table block holding the cell"},
        "page": {"type": "integer", "minimum": 0},
        "box": {"$ref": "#/$defs/box"}
      }}},
    "markdown": {"type": "string", "description": "whole document; each block's text is preceded by its anchor <a id='BLOCK_ID'></a>"},
    "page_markdown": {"type": "array", "items": {"type": "string"}, "description": "one entry per page, same anchors"}
  },
  "$defs": {"box": {
    "type": "object",
    "required": ["left", "top", "right", "bottom"],
    "description": "fractions of page width/height; left < right, top < bottom",
    "properties": {
      "left": {"type": "number", "minimum": 0, "maximum": 1},
      "top": {"type": "number", "minimum": 0, "maximum": 1},
      "right": {"type": "number", "minimum": 0, "maximum": 1},
      "bottom": {"type": "number", "minimum": 0, "maximum": 1}
    }}}
}
```

Ids are opaque strings: never parse them or assume a format. (The course's block ids were UUIDs; its table-cell ids were short forms such as `0-a` or `46-1`.)

### 5.4 `extraction.json`

```json
{
  "type": "object",
  "required": ["document_name", "document_type", "fields"],
  "properties": {
    "document_name": {"type": "string"},
    "document_type": {"type": "string", "description": "one declared kind (C6a) or the single field list's name (C6b)"},
    "fields": {"type": "object", "additionalProperties": {
      "type": "object",
      "required": ["value", "status", "references", "locations"],
      "properties": {
        "value": {"type": ["string", "number", "integer", "null"]},
        "status": {"enum": ["found", "not_found", "unverified"]},
        "references": {"type": "array", "items": {"type": "string"}},
        "locations": {"type": "array", "items": {
          "type": "object", "required": ["id", "kind", "page", "box"],
          "properties": {"id": {"type": "string"}, "kind": {"enum": ["block", "cell"]},
                          "page": {"type": "integer"}, "box": {"$ref": "parse.json#/$defs/box"}}}}
      },
      "allOf": [
        {"if": {"properties": {"status": {"const": "not_found"}}},
         "then": {"properties": {"value": {"const": null}, "references": {"maxItems": 0}, "locations": {"maxItems": 0}}}},
        {"if": {"properties": {"status": {"const": "found"}}},
         "then": {"properties": {"value": {"not": {"const": null}}, "references": {"minItems": 1}, "locations": {"minItems": 1}}}}
      ]}}
  }
}
```

### 5.5 `summary.csv`

Columns, in order: `applicant_folder, document_name, document_type, field, value`. One row per field per document, documents in file-name order, fields in field-list order. A `null` value is an empty cell; numbers are written in plain decimal form (`12407.55`, `2024`).

### 5.6 `checks.json` (C9a)

```json
{
  "names":  {"match": true, "values": [{"document_name": "", "field": "", "value": ""}]},
  "years":  {"same_year": true, "rows": [{"document_name": "", "field": "", "value": "", "year": 2025}]},
  "totals": {"total_bank": 0.0, "total_investments": 0.0, "total_assets": 0.0},
  "unverified_fields": [{"document_name": "", "field": ""}]
}
```

`year` is `null` when no year is found in the value.

### 5.7 Document kinds and field lists (C1a)

Kinds (course names, binding), each sent with its description:

| Kind | Description sent |
|---|---|
| `ID` | A government-issued identity document such as a passport or driver's licence. |
| `W2` | A year-end wage and tax statement from an employer. |
| `pay_stub` | An employee's earnings statement for one pay period. |
| `bank_statement` | A checking or savings account statement with balances. |
| `investment_statement` | A brokerage or investment account statement with holdings and total value. |

The kinds are sent as a JSON Schema titled `DocType` with one field `type` whose allowed values are the kinds (course names). Each field list is sent as a JSON Schema titled with its kind name.

Field lists (course field names and types, binding; every field may be null; descriptions are this spec's wording):

| Kind | Field | Type | Description sent |
|---|---|---|---|
| ID | `name` | text | Full name of the holder. |
| ID | `issuer` | text | Country or state that issued the document. |
| ID | `issue_date` | text | Date the document was issued. |
| ID | `identifier` | text | Document number, such as passport or licence number. |
| W2 | `employee_name` | text | Name of the employee. |
| W2 | `employer_name` | text | Name of the employer issuing the form. |
| W2 | `w2_year` | integer | Tax year of the form. |
| W2 | `wages_box_1` | number | Total wages in box 1. |
| pay_stub | `employee_name` | text | Name of the employee. |
| pay_stub | `employer_name` | text | Name of the employer. |
| pay_stub | `pay_period` | text | Pay period the stub covers. |
| pay_stub | `gross_pay` | number | Gross pay for the current period, not year to date. |
| pay_stub | `net_pay` | number | Net pay for the current period after deductions, not year to date. |
| bank_statement | `account_owner` | text | Name of the account owner or owners. |
| bank_statement | `bank_name` | text | Name of the bank. |
| bank_statement | `account_number` | text | The account number. |
| bank_statement | `end_date` | text | Last date of the statement period. |
| bank_statement | `balance` | number | Current balance: the ending balance at the close of the period, not the beginning balance. |
| investment_statement | `account_owner` | text | Name of the account owner or owners. |
| investment_statement | `institution_name` | text | Name of the financial institution. |
| investment_statement | `investment_year` | integer | Year of the statement. |
| investment_statement | `investment_value` | number | Total account value at the statement end date. |

Each field list is sent as JSON Schema with a top-level description that includes, under C8a, the sentence: "Report each value exactly as it appears in the document; do not correct spelling, grammar or wording." (Under C8b: "Correct obvious spelling and grammar mistakes in text values; leave numbers and dates as they are.")

### 5.8 Model roles

| Role | Recommended build | Course's model (fact about the course) |
|---|---|---|
| Parser | Hosted ADE Parse | `dpt-2-latest` (Document Pre-trained Transformer family: DPT-1, DPT-2, DPT-2-mini) |
| Kind matcher | Hosted ADE Extract with the kinds schema | `extract-latest` |
| Extractor | Hosted ADE Extract with the kind's field list | `extract-latest` |

Option roles (only when chosen): text recognizer, layout detector, reading-order model, region reader (vision model), general extractor, embedder, answer model; course models for each are in section 11.

### 5.9 Settings

| Setting | Value | Source | Change this when |
|---|---|---|---|
| `parse_model` | `dpt-2-latest` | Lessons 9, 10 | Documents are only illustrations: the course used `dpt-1-latest`, which gives longer figure descriptions (Lesson 9). |
| `parse_split` | `page` (per-page Markdown as well as whole-document Markdown) | Lesson 10 | — |
| `extract_model` | `extract-latest` | Lesson 9 | A newer extraction model is named by the service. |
| `kind_pages` | 1 (only the first page's Markdown is used to match the kind) | Lesson 10: "in order to identify the document, we often only need the first page" | The kind cannot be told from page 1. |
| `input_types` | `.png .jpg .jpeg .pdf` (any case) | Lesson 10 | Your documents come in other formats the service accepts. |
| `pdf_render_scale` | 2 (a PDF page of W×H points renders to 2W×2H pixels) | Lessons 9–10 helper | Highlights look blurry or images are too large. |
| `outline_width` | 3 px | Lessons 9–10 helper | — |
| `field_highlight_reference` | first reference of each field | Lesson 10 | You want every reference outlined. |
| `name_fields` | `account_owner, employee_name, name` | Lesson 10 | Your field lists name people differently. |
| `year_fields` | `w2_year, investment_year, issue_date, end_date, pay_period` | Lesson 10 | Your field lists hold dates elsewhere. |
| `year_pattern` | first four-digit number from 1900 to 2099 standing alone in the value | Lesson 10 | — |
| `bank_total_field` / `investment_total_field` | `balance` / `investment_value` | Lesson 10 | Your amounts to total are other fields. |
| Large documents | one parse call per document | Lesson 8 | Documents run to hundreds or thousands of pages: the course names the service's asynchronous "Parse Jobs" for those. |

---

## 6. Business rules

### 6.1 What must stay true (the pattern card)

Every option of every question keeps every item below.

1. **Each page is split into typed regions, and each region keeps its location.** The program does not treat a page as one block of text. It finds the regions on the page (text, title, table, chart or figure, and so on) and gives each one a type, a position on the page and an id. → T2, T7
2. **Each piece of the parsed text keeps the id of the block it came from.** The text the extractor reads is still linked to its regions, so a value read from it can be traced to its place on the page (item 4). → T3
3. **Fields are extracted by meaning, against a declared schema.** The user states the fields they want (names, types, descriptions). A model reads the parsed content and returns those fields as structured data. Fixed patterns over raw text are not the extractor. → T5, T6
4. **Every extracted value points back to where it came from.** Each value carries a reference to the region (or, for tables, the cell) it was read from, so the program can show that part of the page. → T7, T8, T11
5. **No value is invented: a field the document leaves blank is reported as not found.** → T9

### 6.2 Rules of the recommended build

- **R1 Intake.** Every file directly in the input folder whose extension is in `input_types` is a document; subfolders and other files are skipped. Documents are processed in file-name order. → T1
- **R2 Typed, located blocks.** Each document is parsed into blocks, each with a non-empty id, the parser's type, a 0-based page index and a box of fractions with left < right and top < bottom; every table cell the parser reports is kept with its own id, its table's block id, page and box. A chart or figure is its own block, never loose text. → T2, T7, L1
- **R3 Text keeps block ids.** The stored whole-document Markdown and each page's Markdown hold, for every block, the anchor `<a id='BLOCK_ID'></a>` followed by that block's text, in parse order; page Markdown holds only that page's blocks. → T3
- **R4 Kind from the first page.** (C6a) Each document's kind is the one kind the kind matcher returns when given the kinds schema (5.7, with descriptions) and the Markdown of the first `kind_pages` page(s) only. → T4
- **R5 Extraction by meaning.** Each document's fields come only from the extractor, given that kind's field list as JSON Schema (names, types, descriptions) and the whole-document Markdown. The program never derives a field value by pattern-matching the text. → T5, T6
- **R6 Every value traced.** Each value with status `found` has at least one reference, and every reference resolves to a block or cell of that document's parse; `locations` lists each resolved id with its kind, page and box. → T7, T11, L2
- **R7 Unresolvable references.** (Addition.) A value the extractor returns whose references are empty or name no block or cell of the parse keeps its value, gets status `unverified` and empty `locations`, and is listed in `checks.json` `unverified_fields`. → T8
- **R8 Blank is not found.** A field the extractor returns with no value gets value `null`, status `not_found`, no references and no locations; the program never fills it from another field or document. → T9
- **R9 Values as written.** (C8a) The field-list schema carries the as-written sentence of 5.7; the program stores each returned value unchanged apart from the conversion its type asks for. → T10
- **R10 Page highlights.** For each document page the program saves `results/<stem>/page_<N>_annotated.png`: the page image (PDF pages rendered at `pdf_render_scale`) with every block's box outlined (`outline_width`, a colour per block type) and labelled `type:id` just above its top-left corner. It also saves `results_extracted/<stem>/page_<N>_annotated.png`, the same drawing but only for the location of each field's first reference, written only for pages that hold at least one. → T11
- **R11 Summary table.** `summary.csv` follows 5.5. → T12
- **R12 Names agree.** (C9a) All values of `name_fields` across the batch are collected; `names.match` is true only when exactly one distinct value exists, compared as exact strings; all values are listed. → T13
- **R13 Same year.** (C9a) For every value of `year_fields`, `year` is the first match of `year_pattern`, or `null`; `years.same_year` is true only when the non-null years form a set of exactly one. → T14
- **R14 Total assets.** (C9a) `total_bank` is the sum of every `bank_total_field` value that is a number, `total_investments` likewise for `investment_total_field`, and `total_assets` their sum; non-numeric and null values are skipped. → T15
- **R15 Outputs on a fresh start.** Run on an output folder that does not exist, the program creates it and writes every file of 5.2 for every document. → T16
- **R16 Key and stand-in.** Without `--stand-in` the program uses the hosted service and requires `VISION_AGENT_API_KEY`; if the key is missing it exits non-zero with a message naming `VISION_AGENT_API_KEY` and writes no results. With `--stand-in` it never contacts the network. → T17, L1, L2
- **R17 Settings reach the service.** Every parse request carries `parse_model` and `parse_split`; every kind-matching and extraction request carries `extract_model`. → T18

### 6.3 Option notes (apply only when the option is chosen)

- **How answers combine.** C2b: parse as in C3b with locally run models, region reading per C5 with a locally served vision model, extraction as in C7b with a locally served model, question answering (if C10b) with locally served models. C3b: extraction as in C7b.
- **C3b / C2b local parse, as the course built it.** Run the text recognizer on each page image (the course used PaddleOCR with English; it returns text, confidence and a four-point box per line and straightens and cleans the image first). Run the layout detector (the course used PaddleOCR's layout detection; it returns label, score and an x1,y1,x2,y2 box per region; the course drew regions with score ≥ 0.5). Addition required by pattern card item 2: put each text line in the region whose box holds the line's centre; a line in no region becomes its own `text` block. Give each region a block id; convert boxes to page fractions; write the anchored Markdown of R3.
- **C4a, as the course built it.** Normalize the text-line boxes to 0–1000 using the page size (the course estimated the page size as the largest box edge plus 10%), run the reading-order model, sort lines by predicted position, and order blocks by their first line.
- **C5a, as the course built it.** Crop each region with 10 px padding, encode it as PNG, and send it with a role-specific prompt asking for JSON: for charts, chart type, title, axes with labels and ticks, key data points, trends and legend; for tables, title, column headers, rows of label and values (empty cells as null, keep exact values) and notes. Tools take a region id and report an error naming the available ids when the id is unknown. The extractor's context holds the ordered text and the region list (id, type, confidence). Addition: the course truncated the ordered text to its first 50 lines in the agent's context; the build sends all of it.
- **C7b.** The general model receives the anchored Markdown and the field list and must return, per field, the value (or null) and the ids it read the value from; R5–R9 apply unchanged.
- **C10b, as the course built it.** Embed each block's text (skip empty blocks) and store it under its block id with metadata `type`, `page` and the four box values, in a persistent local collection. For a question: embed it with the same model, fetch the `top_k` = 3 nearest blocks, compute similarity as 1 − distance, drop those below `threshold` = 0.25, optionally filter by block type (the course filtered to tables for money questions), and answer with a prompt that uses only the retrieved blocks and says it does not know when they do not hold the answer. Show each used block's id, type, page, similarity and a crop of its box (10 px padding, outlined).

---

## 7. Tests

### 7.1 Sample data

All sample files are generated by the build into `tests/samples/applicant_01/` (folder name is the `applicant_folder`), plus two distractors: `tests/samples/applicant_01/notes.txt` (any text) and `tests/samples/applicant_01/archive/` (an empty subfolder). Each PNG page is 1000 × 1300 px, white; each PDF page is 500 × 650 points, white (renders to 1000 × 1300 px at scale 2). Each block's text is drawn in black starting 4 px right and 4 px below its box's top-left corner, in a font no taller than its box; figures are drawn as a simple outline shape inside their box; table cells as grid lines with their text. Boxes below are (left, top, right, bottom) fractions. Block types, ids, text and boxes are the stand-in parser's reply (7.2) for that file.

**`upload_a.pdf` — investment statement, 2 pages**

| id | type | page | box | text |
|---|---|---|---|---|
| a-01 | text | 0 | (0.08, 0.04, 0.92, 0.09) | Harbor Point Investments - Account Statement |
| a-02 | text | 0 | (0.08, 0.12, 0.60, 0.16) | Account owner: Maria L. Chen |
| a-03 | text | 0 | (0.08, 0.17, 0.70, 0.21) | Statement period: Oct 01, 2025 - Dec 31, 2025 |
| a-04 | table | 0 | (0.08, 0.25, 0.92, 0.45) | Holdings table, cells below |
| a-05 | figure | 0 | (0.08, 0.50, 0.50, 0.80) | Figure: pie chart titled Asset allocation; Index Fund 62%, Bond Fund 38%. |
| a-06 | text | 1 | (0.08, 0.04, 0.92, 0.09) | Activity: dividend reinvested $212.40 on Dec 15, 2025 |

Cells of a-04 (rows 0.05 high from top 0.25; columns 0.08–0.50 and 0.50–0.92): `1-a` Holding, `1-b` Value; `1-c` Index Fund, `1-d` $30,100.25; `1-e` Bond Fund, `1-f` $18,150.50; `1-g` Total account value, `1-h` $48,250.75. So `1-h` has box (0.50, 0.40, 0.92, 0.45).

**`upload_b.png` — pay stub** (planted: misspelled employer name)

| id | type | box | text |
|---|---|---|---|
| b-01 | text | (0.08, 0.04, 0.92, 0.09) | Bluefin Logisitcs Inc - Earnings Statement |
| b-02 | text | (0.08, 0.12, 0.60, 0.16) | Employee: Maria L. Chen |
| b-03 | text | (0.08, 0.17, 0.70, 0.21) | Pay period: Nov 01, 2025 - Nov 15, 2025 |
| b-04 | table | (0.08, 0.25, 0.92, 0.40) | Earnings table, cells below |

Cells of b-04 (rows 0.05 high from 0.25; columns 0.08–0.36, 0.36–0.64, 0.64–0.92): `2-a` Item, `2-b` Current, `2-c` Year to date; `2-d` Gross Pay, `2-e` $3,120.00, `2-f` $59,280.00; `2-g` Net Pay, `2-h` $2,418.40, `2-i` $45,949.60.

**`upload_c.png` — bank statement** (planted: "Beginning balance" printed before "Ending balance", the trap a first-match pattern falls into; a chart region)

| id | type | box | text |
|---|---|---|---|
| c-01 | text | (0.08, 0.04, 0.92, 0.09) | Northgate Community Bank - Monthly Statement |
| c-02 | text | (0.08, 0.12, 0.60, 0.16) | Account owner: Maria L. Chen |
| c-03 | text | (0.08, 0.17, 0.60, 0.21) | Account number: 0048-2217-4821 |
| c-04 | text | (0.08, 0.22, 0.70, 0.26) | Statement period: Dec 01, 2025 - Dec 31, 2025 |
| c-05 | text | (0.08, 0.30, 0.50, 0.34) | Beginning balance $9,880.20 |
| c-06 | text | (0.08, 0.35, 0.50, 0.39) | Ending balance $12,407.55 |
| c-07 | figure | (0.08, 0.45, 0.92, 0.75) | Figure: line chart of daily balance in December 2025, rising from $9,880.20 on Dec 1 to $12,407.55 on Dec 31. |
| c-08 | marginalia | (0.80, 0.95, 0.92, 0.98) | Page 1 of 1 |

In pixels, c-05 spans x 80–500, y 390–442 and c-06 spans x 80–500, y 455–507.

**`upload_d.png` — ID** (planted: blank issue date; name written differently from the other documents)

| id | type | box | text |
|---|---|---|---|
| d-01 | text | (0.08, 0.04, 0.92, 0.09) | Republic of Veloria - Passport |
| d-02 | text | (0.08, 0.12, 0.60, 0.16) | Name: Maria Chen |
| d-03 | text | (0.08, 0.17, 0.60, 0.21) | Passport No.: VL7730215 |
| d-04 | text | (0.08, 0.22, 0.60, 0.26) | Date of issue: |
| d-05 | figure | (0.65, 0.12, 0.92, 0.40) | Figure: portrait photo placeholder. |

**`upload_e.png` — W-2** (planted: a different year from the rest)

| id | type | box | text |
|---|---|---|---|
| e-01 | text | (0.08, 0.04, 0.92, 0.09) | Form W-2 Wage and Tax Statement 2024 |
| e-02 | text | (0.08, 0.12, 0.60, 0.16) | Employee's name: Maria L. Chen |
| e-03 | text | (0.08, 0.17, 0.70, 0.21) | Employer's name: Bluefin Logistics Inc |
| e-04 | table | (0.08, 0.25, 0.92, 0.40) | Boxes table, cells below |

Cells of e-04 (rows 0.05 high from 0.25; columns 0.08–0.60, 0.60–0.92): `3-a` Box, `3-b` Amount; `3-c` 1 Wages, tips, other compensation, `3-d` $71,640.00; `3-e` 2 Federal income tax withheld, `3-f` $9,412.00.

### 7.2 Scripted stand-in service (a stand-in for the hosted ADE service, labelled so in code and logs)

- **Parse (stand-in for ADE Parse).** Keyed by file name. Returns the blocks and cells of 7.1; each block's Markdown is its anchor `<a id='ID'></a>`, a blank line, then its text (a table block's text is an HTML table whose `<td>` elements carry the cell ids); whole-document Markdown is the blocks' Markdown joined in table order; page Markdown is the same per page. Records every request (file, model, split).
- **Extract (stand-in for ADE Extract).** Records every request (schema, Markdown, model). Identifies the document by which sample title text (a-01 … e-01 text) appears in the Markdown, and the request type by the schema's title (`DocType` for kind matching, else the kind name).
  - Kind matching replies: upload_a → `investment_statement`; upload_b → `pay_stub`; upload_c → `bank_statement`; upload_d → `ID`; upload_e → `W2`.
  - Field replies (value; references):

| Document | Field | Value | References |
|---|---|---|---|
| upload_a | account_owner | "Maria L. Chen" | a-02 |
| upload_a | institution_name | "Harbor Point Investments" | a-01 |
| upload_a | investment_year | 2025 | a-03 |
| upload_a | investment_value | 48250.75 | 1-h |
| upload_b | employee_name | "Maria L. Chen" | b-02 |
| upload_b | employer_name | "Bluefin Logisitcs Inc" | b-01 |
| upload_b | pay_period | "Nov 01, 2025 - Nov 15, 2025" | b-03 |
| upload_b | gross_pay | 3120.00 | 2-e |
| upload_b | net_pay | 2418.40 | 2-h |
| upload_c | account_owner | "Maria L. Chen" | c-02 |
| upload_c | bank_name | "Northgate Community Bank" | c-01 |
| upload_c | account_number | "0048-2217-4821" | c-03 |
| upload_c | end_date | "Dec 31, 2025" | c-04 |
| upload_c | balance | 12407.55 | c-06 |
| upload_d | name | "Maria Chen" | d-02 |
| upload_d | issuer | "Republic of Veloria" | d-01 |
| upload_d | issue_date | null | (none) |
| upload_d | identifier | "VL7730215" | d-03 |
| upload_e | employee_name | "Maria L. Chen" | e-02 |
| upload_e | employer_name | "Bluefin Logistics Inc" | e-03 |
| upload_e | w2_year | 2024 | e-01 |
| upload_e | wages_box_1 | 71640.00 | 3-d |

  - Variants, selectable by tests: **V1** — upload_c `balance` = 11111.11, references c-06; **V2** — upload_c `balance` = 12407.55, references `c-99` (no such id); **V3** — upload_c `balance` = 12407.55, references c-06 then c-05.

### 7.3 Test table

All tests except L1–L2 run offline with `--stand-in` (or the stand-in injected directly), on a fresh temporary output folder, with every unset setting at its default.

| Test | Rules | Given / When / Then |
|---|---|---|
| T1 | R1 | **Given** `tests/samples/applicant_01/` with the five documents, `notes.txt` and `archive/`. **When** the run completes. **Then** exactly five documents were parsed, in the order upload_a.pdf, upload_b.png, upload_c.png, upload_d.png, upload_e.png; nothing was done with `notes.txt` or `archive/`. |
| T2 | R2 | **Given** the sample run. **When** reading `results/upload_c/parse.json`. **Then** it has 8 blocks with ids c-01 … c-08; types are text for c-01 … c-06, `figure` for c-07, `marginalia` for c-08; every box has 0 ≤ left < right ≤ 1 and 0 ≤ top < bottom ≤ 1; and `results/upload_a/parse.json` has `pages` = 2, a-06 on page 1, and cells 1-a … 1-h each with `block_id` a-04. |
| T3 | R3 | **Given** the sample run. **When** reading `results/upload_c/parse.json` and `results/upload_a/parse.json`. **Then** in upload_c's `markdown` the anchor `<a id='c-06'></a>` is followed by "Ending balance $12,407.55" before the anchor for c-07, and anchors c-01 … c-08 appear in that order; upload_a's `page_markdown[0]` contains "Asset allocation" and does not contain "dividend reinvested", and `page_markdown[1]` contains "dividend reinvested". |
| T4 | R4 | **Given** the sample run. **When** reading each `extraction.json` and the stand-in's request log. **Then** document types are upload_a `investment_statement`, upload_b `pay_stub`, upload_c `bank_statement`, upload_d `ID`, upload_e `W2`; the kind-matching request for upload_a carried Markdown that does not contain "dividend reinvested"; and every kind-matching schema listed the five kinds each with its description from 5.7. |
| T5 | R5 | **Given** the sample run. **When** reading the five `extraction.json` files. **Then** every value equals the field-reply table of 7.2 (numbers compared to 0.005); the extraction request for upload_c carried the bank_statement field list whose `balance` description contains "ending balance"; and upload_a's extraction request Markdown contains "dividend reinvested" (whole document, not page 1). |
| T6 | R5 | **Given** the sample run, then a second run with stand-in variant V1. **When** reading upload_c's `balance`. **Then** the first run gives 12407.55 with references [c-06] although "Beginning balance $9,880.20" is the first balance printed on the page; the V1 run gives 11111.11 — the value follows the extractor, not the page text. |
| T7 | R2, R6 | **Given** the sample run. **When** reading upload_a's `investment_value` and upload_c's `balance`. **Then** upload_a's has status `found`, locations [{id 1-h, kind cell, page 0, box (0.50, 0.40, 0.92, 0.45)}]; upload_c's has status `found`, locations [{id c-06, kind block, page 0, box (0.08, 0.35, 0.50, 0.39)}]; and every `found` field in all five documents has at least one location. |
| T8 | R7 | **Given** a run with stand-in variant V2. **When** reading upload_c's `balance` and `checks.json`. **Then** value 12407.55, status `unverified`, references [c-99], locations []; `unverified_fields` contains {upload_c.png, balance}. |
| T9 | R8 | **Given** the sample run (upload_d has a blank "Date of issue:"). **When** reading upload_d's `issue_date` and `summary.csv`. **Then** value null, status `not_found`, references [], locations []; the summary row (applicant_01, upload_d.png, ID, issue_date) has an empty value. |
| T10 | R9 | **Given** the sample run (upload_b's employer is misspelled on the page). **When** reading upload_b's fields and the stand-in's request log. **Then** `employer_name` is exactly "Bluefin Logisitcs Inc"; `gross_pay` is the number 3120.0; and the extraction schema sent for upload_b has a top-level description containing "exactly as it appears in the document". |
| T11 | R6, R10 | **Given** the sample run. **When** opening the images. **Then** `results/upload_c/page_1_annotated.png` and `results_extracted/upload_c/page_1_annotated.png` are 1000 × 1300; pixel (290, 455) on c-06's top edge is not white in both; pixel (290, 390) on c-05's top edge is not white in the `results` image and white in the `results_extracted` image; `results/upload_a/` has `page_1_annotated.png` and `page_2_annotated.png`, both 1000 × 1300; `results_extracted/upload_a/` has `page_1_annotated.png` only; and in a run with variant V3, pixel (290, 390) is still white in `results_extracted/upload_c/page_1_annotated.png` (only the first reference is outlined) while upload_c's `balance` locations list both c-06 and c-05. |
| T12 | R11 | **Given** the sample run. **When** reading `summary.csv`. **Then** the header is `applicant_folder,document_name,document_type,field,value`; there are 22 data rows; one row is `applicant_01,upload_c.png,bank_statement,balance,12407.55` and another `applicant_01,upload_e.png,W2,w2_year,2024`. |
| T13 | R12 | **Given** the sample run. **When** reading `checks.json` `names`. **Then** `match` is false and `values` holds five entries: four "Maria L. Chen" (upload_a account_owner, upload_b employee_name, upload_c account_owner, upload_e employee_name) and one "Maria Chen" (upload_d name); and a run on a folder holding copies of only upload_b.png and upload_c.png gives `match` true. |
| T14 | R13 | **Given** the sample run. **When** reading `checks.json` `years`. **Then** rows give upload_a investment_year → 2025, upload_b pay_period → 2025, upload_c end_date → 2025, upload_d issue_date → null, upload_e w2_year → 2024; `same_year` is false; and the run on the folder holding copies of only upload_b.png and upload_c.png gives `same_year` true. |
| T15 | R14 | **Given** the sample run. **When** reading `checks.json` `totals`. **Then** `total_bank` = 12407.55, `total_investments` = 48250.75, `total_assets` = 60658.30 (each to 0.005). |
| T16 | R15 | **Given** an output path that does not exist. **When** the sample run completes. **Then** it exists and holds `summary.csv`, `checks.json`, and for each of the five stems `results/<stem>/parse.json` and `results/<stem>/extraction.json`, at least one `results/<stem>/page_<N>_annotated.png`, and at least one `results_extracted/<stem>/page_<N>_annotated.png`. |
| T17 | R16 | **Given** `VISION_AGENT_API_KEY` unset and no `.env`. **When** `python -m doc_fields run tests/samples/applicant_01 --out <tmp>` runs without `--stand-in`. **Then** the exit code is non-zero, the message contains "VISION_AGENT_API_KEY", and `<tmp>` holds no results; and a `--stand-in` run with networking blocked in the test completes. |
| T18 | R17 | **Given** the sample run, then a run with `parse_model` set to `dpt-1-latest`. **When** reading the stand-in's request log. **Then** the first run made five parse requests each with model `dpt-2-latest` and split `page`, and ten extract requests (five kind, five field) each with model `extract-latest`; the second run's parse requests carry `dpt-1-latest`. |
| L1 (`live`) | R16, R2 | **Given** `VISION_AGENT_API_KEY` set. **When** `upload_c.png` is parsed by the hosted service. **Then** the parse has at least one block with a box inside 0–1 and the whole-document Markdown contains "12,407.55". |
| L2 (`live`) | R16, R6 | **Given** L1's parse. **When** it is extracted with the bank_statement field list. **Then** `balance` is 12407.55 and at least one reference resolves to a block or cell whose Markdown contains "12,407.55". |

Every rule R1–R17 has at least one test above, and every test cites its rules; the lists in 6.2 and here match.

---

## 8. Standing permissions

- **Always:** run the offline tests after every change; keep stand-ins labelled as stand-ins in code, logs and file names; read secrets from the environment.
- **Ask first:** changing an answered question or a setting once the build has produced results; anything that sends documents to a third party beyond the services the answered questions chose.
- **Never:** invent provenance (a value without a resolvable reference is `unverified`, not `found`); fill a field the document leaves blank; change sample data or stand-in replies to make a test pass; commit secrets.

## 9. Test plan

1. Install: `python -m pip install -e ".[test]"`.
2. Offline: `python -m pytest -m "not live"` — runs T1–T18 against the stand-in.
3. Live (only with `VISION_AGENT_API_KEY` set): `python -m pytest -m live` — L1–L2; skipped with a clear reason when the key is absent.
4. End to end by hand: `python -m doc_fields run tests/samples/applicant_01 --out out --stand-in`, then open `out/summary.csv`, `out/checks.json` and one `results_extracted` image.
5. For each chosen option that is not recommended, turn its "What to check" sentence (copied into `resolved-decisions.md`) into a test and run it.
6. Report a result per test with evidence (test output lines, file paths). "Should pass" counts as not run. The build is finished when the recommended tests, adjusted for the chosen options, pass and each chosen option's check passes.
7. Finish with a diagram of the built app introduced by the sentence "This is the infra/structure diagram of this app".

---

## 10. Background notes (for the build agent)

### The program and why each stage exists
`intake → parse into typed, located blocks → match the document kind → extract fields against the kind's field list → trace each value to its block or cell → write highlights and the summary → check across documents`.
- **Intake:** uploads arrive as images and PDFs with meaningless names (Lesson 10).
- **Parse:** a page flattened to text loses structure — "columns and rows get mixed together, tables become meaningless floating text blobs" (Lesson 6); typed, located regions keep it, and ids make tracing possible (Lessons 6, 9).
- **Kind:** each kind needs its own field list; the first page is usually enough to tell (Lesson 10).
- **Extract:** a model reads by meaning against a declared schema; descriptive fields get better results (Lessons 3, 9).
- **Trace:** "the ability to trace that back to the original" is half of the field-extraction use case (Lesson 8); references plus the parse give "all the information I would need to actually build a user interface" showing the source (Lesson 9).
- **Highlights and summary:** for human review, "draw the human's eyes to the specific fields where those extracted values were found" (Lesson 10).
- **Checks:** catch "your next-door neighbor's documents" and outdated paperwork; total the assets (Lesson 10).

### Failures the course demonstrated (each enforced in four places)
- **Rules over OCR text grab the wrong value.** Lesson 3: a regex "misses the tax line entirely, and it grabs the wrong total. it grabs the subtotal first" because "Total" appeared first and the tax line read "Tax @". Why: patterns have no understanding of meaning. Prevented by R5 (and card item 3); planted as upload_c's "Beginning balance" before "Ending balance"; tested by T6.
- **A blank cell filled with a neighbour's value.** Lesson 3: in the paper table "the second row, it was supposed to be empty, but it picked up a different value from a different column"; Lesson 5 then shows ByteNet and Deep-Att "correctly noted as not found, because they are blank areas". Prevented by R8 (card item 5); planted as upload_d's blank "Date of issue:"; tested by T9.
- **The model corrects what the document says.** Lesson 3: on a grammar worksheet the model "overcorrected and came up with are as the answer" where the student wrote "is"; Lesson 5's prompt "Do not correct any grammatical errors" kept the student's answer. Prevented by R9 (C8a); planted as upload_b's "Logisitcs"; tested by T10.
- **Flattened layout loses charts and columns.** Lesson 5: text recognition alone left a chart's axis labels "completely out of context" with no box around the chart, and read straight across a multi-column article, garbling it; layout detection fixed both. Prevented by R2–R3 (card items 1–2); planted as the chart blocks c-07 and a-05 and the two-page upload_a; tested by T2, T3.
- **Documents from different people.** Lesson 10: the sample kit's names did not match, and the name check surfaces it. Enforced by R12; planted as upload_d's "Maria Chen"; tested by T13.
- **Outdated documents.** Lesson 10: "there's some old ones that snuck in here. They are definitely not all from the current year." Enforced by R13; planted as upload_e's 2024; tested by T14.

Failures from other lessons, not part of the recommended build: text recognition misreading digits ($7.95 as $7.99, so the model's "reasoning is solid, but the answer is incorrect") and exponents (10^20 as 1020), Lessons 3, 5; handwriting misread (the student's name), Lessons 3, 5; the layout detector splitting one table into two and ignoring small print, Lesson 5; the reading-order model "jumping around", Lesson 7; vision-model chart data "close but not 100% accurate" and table hallucination risk, Lesson 7; a vision model on a whole page "can't reliably tie their answers back to specific regions of the page", Lesson 6. These are the costs quoted in C2b, C3b, C4a and C5a.

### Why the questions and settings are what they are
- **C1:** the course's example is one applicant's loan paperwork; the pattern is the same for any document kind with a field list (Lesson 10: "This pattern applies to many document processing scenarios: insurance claims, healthcare intake, legal review, and invoice processing" — notebook summary).
- **C2:** the course sends every document to hosted services; whether documents may leave the machine is a learner's situation the course does not address, so C2b is a path the course never built.
- **C3:** the course built a parse pipeline by hand (Lessons 5, 7), then replaced it with the single API (Lessons 8–10): "Much of the complexity you've seen in prior lessons is now replaced by a single API." Its stated costs of the hand-built pipeline are the costs in C3b. The parse service is kept in the recommended build because it is the course's final field-extraction parse and the course is substantially about it (Lessons 8–14); its key is the build's model key (as the extractor), so no lighter stand-in is used in the finished app.
- **C4, C5:** offered because the owner's pattern card records them as learner questions; they matter only when you assemble the parse yourself, since the parse service does reading order and figure reading internally ("reading order detection, layout detection, text recognition, and figure captioning", Lesson 8).
- **C6:** the course added kind matching in its final pipeline because uploads arrive unnamed (Lesson 10); a single-kind batch does not need it.
- **C7:** the course extracted with a general model in Lessons 3 and 5 and with the extraction service in Lessons 9–10.
- **C8:** offered because the owner's pattern card records it as a learner question; the course's own field lists convert values to numbers, so type conversion is allowed either way.
- **C9:** the course's final pipeline ends with three checks (Lesson 10); they only make sense when documents belong together.
- **C10:** the pattern card offers question answering from Lessons 11–12 as an addition for learners who also want free-form questions.

Subjects that are not questions:
- **Text recognition alone as the parse (Tesseract or PaddleOCR without layout detection), Lessons 3, 5:** fails test 1 (no typed regions; card item 1) and test 2 (shown failing on tables, charts and columns).
- **Regex or rule-based extraction, Lesson 3:** fails test 1 (card item 3) and test 2 (shown failing).
- **Template extraction with fixed coordinates, Lesson 6:** fails test 1 (not extraction by meaning against a declared schema).
- **A form model fine-tuned on FUNSD (LayoutLM), Lesson 6:** fails test 1 (finds key-value pairs, not the fields of a declared schema).
- **A vision model on the whole page, no layout step, Lesson 6:** fails test 1 (no located regions to trace to; card items 1 and 4).
- **Page-level embedding for C10b, Lesson 11:** fails test 1 inside that option (one vector per page has "no localization", Slide 11.12, so answers cannot point to a region).
- **Specialized table models (Table Transformer, TableFormer, TABLET), handwriting (ICR) and multilingual engines, other OCR engines, Lessons 4, 6:** a survey of component swaps inside the hand-built parse's reading step, not changes to the program's stages; left to whoever builds C3b.
- **An agent loop that calls the text recognizer as a tool (ReAct), Lessons 2–3, 5:** how the extractor is invoked, left to the framework (section 4); the course's final extractor is a single extraction call.
- **Cloud deployment on AWS with an upload-triggered parser, a managed knowledge base and agent memory, Lessons 13–14:** not offered by the owner's decision; a learner can extend the finished build.
- **Large-document parse jobs, parallel processing, illustration-only parse model:** settings of parts that are there (5.9).
- **Which model the tests run against:** never asked; tests use the stand-in, `live` tests run when the key is set.
- Where each picked value came from is in the settings table (5.9). Course disagreements and which rule picked:
  - General model in the OCR labs: transcripts of Lessons 3 and 5 say "gpt-5-mini"; their notebooks set `gpt-4o-mini` with temperature 0. Lesson 7 (the hand-built pipeline's final form) uses `gpt-4o-mini` for both the vision tools and the agent in transcript and code; C3b/C5a/C7b take Lesson 7's (the course's final version of that pipeline).
  - Extraction model: Lesson 9 sets `extract-latest`; Lesson 10 omits the parameter. Picked `extract-latest` (rule 1: stated when introducing).
  - C10b answer model: the Lesson 12 transcript first says "gpt-4o-mini for our language model to provide answers", later "gpt-5-mini", and the code sets `gpt-5-mini` with temperature 1. Picked `gpt-4o-mini` (rule 1: stated when introducing); the gate's model line replaces it with a current model anyway.
  - C10b retrieval: defaults `top_k` 3 and threshold 0.25 (transcript "By default, k equals 3"; code defaults); the demo call used 5 and 0.32. Picked the defaults (rule 1). The notebook says distance is L2 (Euclidean); similarity = 1 − distance as stated.
  - The course's utility-bill field list described its electric charges field as "The gas charges …", a copy slip; this spec's field lists do not reuse it.
  - The name check compares exact strings (Lesson 10 code), so "Maria Chen" and "Maria L. Chen" — or a difference in capitals — count as a mismatch; kept as the course did it.
  - Field highlights outline only each field's first reference (Lesson 10 code); kept and exposed as a setting.

### Names that go stale
Treat these as search keywords against current documentation, not guaranteed imports or parameters:
- ADE SDK: `landingai_ade`, `LandingAIADE`, `landingai_ade.types.ParseResponse`, `ExtractResponse`, `landingai_ade.lib.pydantic_to_json_schema`; `client.parse(document=…, model=…, split="page")`; `client.extract(schema=…, markdown=…, model=…)`; response parts `chunks` (`id`, `type`, `markdown`, `grounding.page`, `grounding.box.left/top/right/bottom`), `markdown`, `splits[i].markdown`, `grounding` (id → page, box, type, including table cells), `metadata.job_id`, `metadata.duration_ms`; `extraction`, `extraction_metadata[field]["references"]`; env var `VISION_AGENT_API_KEY`; models `dpt-1-latest`, `dpt-2-latest`, DPT-2-mini, `extract-latest`; chunk types `logo`, `text`, `table`, `figure`, `marginalia`, `attestation`.
- Hand-built parse: `paddleocr.PaddleOCR(lang='en')`, `.predict`, result keys `rec_texts`, `rec_scores`, `rec_polys`, `dt_polys`, `doc_preprocessor_res.output_img`; `paddleocr.LayoutDetection`, result `boxes` with `label`, `score`, `coordinate`; `transformers.LayoutLMv3ForTokenClassification` with model `hantian/layoutreader`, helpers `layoutreader.v3.helpers.boxes2inputs`, `prepare_inputs`, `parse_logits`; `pytesseract.image_to_string`.
- Agents and retrieval: `langchain` `create_tool_calling_agent`, `AgentExecutor`, `@tool`, `langchain_openai.ChatOpenAI`, `OpenAIEmbeddings`, `langchain.schema.HumanMessage`, `langchain.chains.create_retrieval_chain`, `langchain_community.vectorstores.Chroma`; `chromadb.PersistentClient`, `get_or_create_collection`, `collection.query(where=…)`; `openai.embeddings.create`.
- Models: `gpt-4o-mini`, `gpt-5-mini`, `text-embedding-3-small` (1536-dimensional). Request limits the era implies: the course sets temperature 1 for `gpt-5-mini` but 0 for `gpt-4o-mini`; some current models accept only their default temperature, so drop the parameter if a model rejects it.
- PDF rendering: `pymupdf` (also imported as `fitz`), `get_pixmap(matrix=Matrix(2, 2))`.

### Course names
| Course name | Spec term | Binding? |
|---|---|---|
| chunk | block | — |
| chunk id / `chunk_id` | `block_id` | ids are opaque |
| table cell id (e.g. `0-a`) | `cell_id` | ids are opaque |
| grounding (page + box) | location | — |
| extraction metadata references | `references` | — |
| `DocumentType` values `ID`, `W2`, `pay_stub`, `bank_statement`, `investment_statement` | document kinds | yes |
| schema field names (5.7) | field names | yes |
| `input_folder`, `uploadA` … `uploadE` | input folder, `upload_a` … `upload_e` | no |
| `results/<stem>/`, `results_extracted/<stem>/`, `page_<N>_annotated.png` | output layout (5.2) | yes |
| summary columns `applicant_folder`, `document_name`, `document_type`, `field`, `value` | `summary.csv` columns | yes |
| `ade_documents`, `./chroma_db` | C10b collection name and path | yes, for C10b |

### Lesson map
Lesson numbers and titles follow the transcripts.
1. Introduction — the course arc; ADE's vision-first, agentic design.
2. Document Processing Basics — parse vs extract, Markdown vs JSON, OCR limits, brain/eyes/hands, ReAct (slides 2.1–2.16, all narrated).
3. Lab 1: Document Processing with OCR — regex failure, model extraction, blank-cell and overcorrection failures, receipt digit error.
4. Four Decades of OCR Evolution — Tesseract vs PaddleOCR (slides 4.1–4.11; 4.9's table rows exist only in the text layer and were read as narrated).
5. Lab 2: Document Processing with PaddleOCR — boxes, blank cells "not found", "do not correct" prompt, chart and multi-column failures, layout detection.
6. Layout Detection and Reading Order — layout types, reading order rules vs LayoutReader, hard cases, VLMs, the hybrid design (slides 6.1–6.23 narrated; 6.24–6.48 are deck-only appendix slides, counted less and not used).
7. Lab 3: Building Agentic Document Understanding — the hand-built pipeline (C3b, C4a, C5a option notes).
8. A Single API for Agentic Document Understanding — field extraction and RAG use cases, DPT models, Parse/Split/Extract, Parse Jobs (slides 8.1–8.12).
9. Lab 4 — parse and extract a utility bill, block and cell ids, references; difficult documents; `dpt-1-latest` for illustrations.
10. Lab 4 II — the final field-extraction pipeline: kind matching on page 1, per-kind field lists, highlights, summary table, three checks (the recommended build).
11. Agentic Document Extraction for RAG — RAG phases, chunk vs page embedding, ChromaDB, retrieval defaults (slides 11.1–11.17).
12. Lab 5 — the RAG lab (C10b option notes).
13. Building RAG Pipelines … on AWS — event-driven cloud version (slides 13.1–13.29; 13.27–13.29 deck-only) — not offered.
14. Lab 6: Research Paper Chatbot with Strands Agents — no notebook; transcript only — not offered.
15. Conclusion.

Slides were read from the course's slide descriptions; where a slide and the narration disagree the narration was used. Nothing in this spec requires access to the course, its notebooks or its platform.

---

*Spec v2-draft-2 · Document AI: From OCR to Agentic Doc Extraction · grounded field extraction from document images · when the build agent does something unexpected, add the missing constraint here and re-run.*
