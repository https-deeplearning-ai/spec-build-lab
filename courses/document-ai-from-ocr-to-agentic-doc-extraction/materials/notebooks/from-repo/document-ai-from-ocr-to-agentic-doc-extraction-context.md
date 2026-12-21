# Document AI: From OCR to Agentic Doc Extraction

---

## Lesson Map

- works/L2/L2.ipynb → Lesson 3: Lab 1: Document Processing with OCR
- works/L4/L4.ipynb → Lesson 5: Lab 2: Document Processing with PaddleOCR
- works/L6/L6.ipynb → Lesson 7: Lab 3: Building Agentic Document Understanding
- works/L8/L8.ipynb → Lesson 9: Lab 4: Document Understanding with Agentic Document Extraction
- works/L9/L9.ipynb → Lesson 10: Lab 4: Document Understanding with Agentic Document Extraction II
- works/L11/L11.ipynb → Lesson 12: Lab 5: Agentic Document Extraction for RAG
- (no notebook) → Lesson 14: Lab 6: Building a Research Paper Chatbot with Strands Agents — the course repo has no notebook for this lab; only its transcript describes it.

> Generated from `https://github.com/deeplearningai-eng/courses` (subdirectory `course_10141`) @ main by ingest_repo.py. Lesson numbers were relabeled by hand to the transcript's lesson numbers, matched on each notebook's own title (which equals the transcript's lab title). The empty notebook copy `works/L11/.virtual_documents/ADE_10K_Processing_Local.ipynb` (a JupyterLab leftover, unreadable JSON) was dropped. The transcripts under materials/transcripts/ are authoritative for lesson numbering and titles.

---

## Lesson 3: Lab 1: Document Processing with OCR — works/L2/L2.ipynb


[markdown] cell 0

# Lab 1: Document Processing with OCR

In this lesson, you'll learn how to parse documents using optical character recognition (OCR) and integrate its results into agentic workflows.

**Learning Objectives:**
- Understand what document parsing is and why it matters
- Build an OCR tool that an agent can call
- See how OCR, rules (regex), and LLM-based reasoning fit together
- Identify failure modes: tables, handwriting, and low-quality scans
- Build a document processing agent using the ReAct framework

## Background

Documents—PDFs, invoices, reports, statements—contain critical information in formats built for humans, not machines. This makes the data hard to search, analyze, or automate.

Document parsing converts unstructured documents into structured, machine-readable data. When documents are scanned images, OCR (Optical Character Recognition) converts pixels to text. However, OCR alone produces raw text without structure or meaning. Adding an LLM-based agent introduces semantic understanding, making extraction far more effective.

## Outline

- [1. Import Libraries](#1)
- [2. Create OCR Tool](#2)
  - [2.1. Use OCR to Parse a Sample Document](#2-1)
  - [2.2. Use Regex to Extract Information](#2-2)
- [3. Create the Agent](#3)
- [4. Run the Agent and Extract Information](#4)
- [5. OCR Limitations](#5)

[markdown] cell 1

<a id="1"></a>

## 1. Import Libraries

Import the packages needed for the document processing system:

- **Pillow (PIL)**: Load and manipulate images
- **Pytesseract**: Python wrapper for Tesseract OCR engine
- **LangChain**: Framework for building tool-enabled LLM applications
- **OpenAI models**: LLM that provides reasoning capabilities

[code] cell 2

from PIL import Image

import pytesseract
from langchain.agents import initialize_agent, Tool
from langchain.agents import AgentType
from langchain_openai import ChatOpenAI
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain.agents import AgentExecutor

[markdown] cell 3

<a id="2"></a>

## 2. PaddleOCR Limitations

Test PaddleOCR on challenging cases that expose its limitations.

### Charts and Figures

This `report.png` document contains a table (top), text (center), and a **line chart** with caption (bottom).

[code] cell 4

from langchain.tools import tool
import base64
from langchain_openai import ChatOpenAI

@tool
def ocr_read_document(image_path: str) -> str:
    """Reads an image from the given path and returns extracted text using OCR."""
    try:
        text = pytesseract.image_to_string(Image.open(image_path))
        return text
    except Exception as e:
        return f"Error reading image: {e}"

[markdown] cell 5

<a id="2-1"></a>

### 2.1. Use OCR to Parse a Sample Document

Here's a clean digital invoice—ideal for OCR with perfect lighting, crisp fonts, no handwriting, and no shadows. This is where traditional OCR excels.

[code] cell 6

from IPython.display import display
from PIL import Image

image_path = 'invoice.png'
img = Image.open(image_path)
display(img)

[markdown] cell 7

Now run the OCR tool on the invoice. This output is exactly what Tesseract produces—raw text with no structure, no meaning, no understanding.

This is why downstream processing with regular expressions, ML models, or extraction rules is often brittle.

[code] cell 8

ocr_text = ocr_read_document.run("invoice.png")
print("Raw OCR Output:\n----------------\n", ocr_text)

[markdown] cell 9

<a id="2-2"></a>

### 2.2. Use Regex to Extract Information

Here's where rule-based systems start to break. We'll use simple regex patterns for tax and total to see what happens.

The regex looks for "Tax" and "Total" followed by optional spacing and a dollar sign, then captures the numbers. But notice in the document:
- "Total" appears multiple times ("Sub Total" and "Total")
- The tax line has an "@" symbol that can interfere with pattern matching

When processing millions of invoices from different vendors with different formats, regex-based extraction breaks quickly.

[code] cell 10

import re

# Regex to find Tax or Total followed by optional space and dollar sign, 
# capturing the amount
tax_match = re.search(r'Tax\s*\$?([0-9.,]+)', ocr_text)
total_match = re.search(r'Total\s*\$?([0-9.,]+)', ocr_text)

# Print tax amount if found
if tax_match:
    print("Tax found by regex:", tax_match.group(1))
else:
    print("Tax not found by regex.")

# Print total amount if found
if total_match:
    print("Total found by regex:", total_match.group(1))
else:
    print("Total not found by regex.")

[markdown] cell 11

**What went wrong?** 
- The regex for "Tax" failed because the OCR output had "Tax @", not just "Tax"
- The regex matched "Sub Total" instead of "Total" because it appeared first and fit the pattern

Regex has no semantic understanding—it doesn't know that "Tax" refers to a tax line item or that "Total" at the end is the final total.

> **Key Takeaway:** OCR provides raw text. Regex provides pattern matching. Neither understands meaning. That's where LLMs and agents come in.

[markdown] cell 12

<a id="3"></a>

## 3. PaddleOCR Layout Detection

Layout understanding is critical for real-world OCR—multi-column articles, complex reports, and structured documents are everywhere.

PaddleOCR includes a **Layout Detection** module that identifies document regions (paragraphs, tables, figures) before text extraction.

[code] cell 13

import os
from dotenv import load_dotenv

# Load environment variables from .env
_ = load_dotenv(override=True)

[code] cell 14

# 1. Define the list of tools
tools = [ocr_read_document]

# 2. Set up the OpenAI GPT model
from langchain_openai import ChatOpenAI
llm = ChatOpenAI(
    model="gpt-4o-mini",  # Using GPT-4o-mini: fast and cost-effective
    temperature=0
)

[markdown] cell 15

Create the agent using the ReAct framework with the LLM, tools, and prompt. Then set up the `AgentExecutor` to run the tool-enabled loop.

[code] cell 16

from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain.agents import create_tool_calling_agent
from langchain.agents import AgentExecutor

# 3. Create the OpenAI-compatible prompt
prompt = ChatPromptTemplate.from_messages(
    [
        (
            "system",
            "You are a helpful assistant designed to extract information " 
            +"from documents."
            "You have access to this tool: "
            "OCR tool to extract raw text from images "
        ),
        ("user", "{input}"),
        MessagesPlaceholder(variable_name="agent_scratchpad"),
    ]
)

# 4. Create a proper tool-calling agent
agent = create_tool_calling_agent(llm, tools, prompt)

# 5. Set up the AgentExecutor to run the tool-enabled loop
agent_executor = AgentExecutor(agent=agent, tools=tools, verbose=True)

[markdown] cell 17

<a id="4"></a>

## 4. More Complex Layout

Test layout detection on a **bank statement**. Bank statements require extracting key-value pairs from complex tabular layouts.

Watch for:
- Table header detection accuracy
- Whether multiple tables are distinguished
- Small text (legal disclaimers) detection

[markdown] cell 18

<p style="background-color:#f7fff8; padding:15px; border-width:3px; border-color:#e0f0e0; border-style:solid; border-radius:6px"> 🚨
&nbsp; <b>Different Run Results:</b> The output generated by AI chat models can vary with each execution due to their dynamic, probabilistic nature. Don't be surprised if your results differ from those shown in the video.</p>

[code] cell 19

# The agent needs the path to the document and a clear instruction
task = """
Please process the document at 'invoice.png' using the OCR tool 
and extract the following information in JSON format:
- tax
- total
"""

# Use .invoke() with a dictionary input for the agent_executor
response = agent_executor.invoke({"input": task})

[markdown] cell 20

The agent returned structured JSON with the **correct tax** and **total** (not the subtotal).

No rules or templates were needed. The LLM's comprehension capabilities enable the agent to extract information correctly based on the OCR output.

[markdown] cell 21

<a id="5"></a>

## 5. OCR Limitations

The earlier example worked well because the invoice had a clean layout and high text quality. Real-world documents aren't always so kind. Let's explore what happens when input quality degrades.

### 5.1. Complex Tables

Here is a table from the "Attention Is All You Need" paper. Tables are difficult for OCR:
- They require spatial alignment and column reconstruction
- Tesseract wasn't designed to handle complex table structures
- No clear lines separate columns and rows
- Empty cells and scientific notation can confuse OCR

[code] cell 22

image_path = 'table.png'
img = Image.open(image_path)
display(img)

[markdown] cell 23

Extract FLOPs from the EN-DE column. Notice:
- **ByteNet** and **Deep-Att** correctly marked as "not found" (blank cells)
- Scientific notation corrected (e.g., `1020` → `10^20`)

This demonstrates LLM reasoning—recognizing that FLOPs (floating point operations) must be large numbers, not small integers like 1020.

[code] cell 24

task = """
Extract the Training Cost (FLOPs) for EN-DE for ALL methods from the table.png 
using the OCR tool.
Return as a list with model name and its training cost.
"""

# First, get the raw OCR output
ocr_output = ocr_read_document.run("table.png")

# Use .invoke() with a dictionary input for the agent_executor
response = agent_executor.invoke({"input": task})

# Display results side by side
print("="*80)
print(" " * 22 + "OCR TABLE RESULTS")
print("="*80)
print("\n" + "─"*35 + " OCR OUTPUT " + "─"*33)
print(ocr_output[:600] + "..." if len(ocr_output) > 600 else ocr_output)
print("\n" + "─"*35 + " LLM RESULT " + "─"*33)
print(response["output"])
print("="*80)

[markdown] cell 25

Look at the OCR output—it's chaotic:
- Exponents become apostrophes
- Decimals become exclamation points
- Columns are misaligned

The agent attempts a best-effort interpretation. LLMs excel at understanding intent even when input is degraded.

While the LLM can recognize patterns like empty cells, it may extract incorrect values from wrong columns due to garbled OCR output.

### 5.2. Handwriting

Let's push OCR beyond its limits with handwriting. This is a fill-in-the-blanks student exercise.

[code] cell 26

image_path = 'fill_in_the_blanks.jpg'
img = Image.open(image_path)
display(img)

[markdown] cell 27

Extract the student name and all answers from the handwritten worksheet.

[code] cell 28

task = """
Please process the document at 'fill_in_the_blanks.jpg' using ocr 
and extract the following information in JSON format:
- `student name`
- `student answer to all the ten questions`
"""

# First, get the raw OCR output
ocr_output = ocr_read_document.run("fill_in_the_blanks.jpg")

# Use .invoke() with a dictionary input for the agent_executor
response = agent_executor.invoke({"input": task})

# Display results side by side
print("="*80)
print(" " * 22 + "HANDWRITTEN WORKSHEET RESULTS")
print("="*80)
print("\n" + "─"*35 + " OCR OUTPUT " + "─"*33)
print(ocr_output[:600] + "..." if len(ocr_output) > 600 else ocr_output)
print("\n" + "─"*35 + " LLM RESULT " + "─"*33)
print(response["output"])
print("="*80)

[markdown] cell 29

**Results:**
- Correct JSON formatting
- Grammatical error preserved (question 9: "is" instead of "are")—the LLM did not override the student's answer

**Takeaway:** PaddleOCR's two-stage pipeline reduces character-level errors compared to Tesseract, but handwriting remains challenging.

[code] cell 30

image_path = 'receipt.jpg'
img = Image.open(image_path)
display(img)

[markdown] cell 31

Ask the agent to verify if the total on the receipt is mathematically correct.

[code] cell 32

task = """
Please process the document at 'receipt.jpg' and evaluate the correctness 
of the total.
"""

# Use .invoke() with a dictionary input for the agent_executor
response = agent_executor.invoke({"input": task})

[markdown] cell 33

Look at the first line item—the actual value might be $7.95, but OCR could misread it as $7.99. This small numerical error throws off the entire total calculation.

The LLM's reasoning is sound—it reads line items, notes unclear values, performs calculations, and compares to the printed total. But the **answer is incorrect** because the OCR tool didn't capture the numbers accurately.

> **The Lesson:** Agent reasoning quality is limited by input quality.

## Summary

Here's what we covered:

| Component | Strength | Limitation |
|-----------|----------|------------|
| **OCR** | Great at reading clean printed text | Struggles with tables, handwriting, low-quality scans; no structure understanding |
| **Regex** | Pattern-based extraction rules | Breaks easily with OCR output variations; no semantic understanding |
| **LLM Agent** | Adds semantic understanding; reasons through ambiguity | Dependent on OCR quality; may overcorrect or hallucinate |

**Key Insights:**
- OCR excels at reading but not understanding
- Regex breaks easily when OCR output changes
- Adding an LLM layer introduces semantic understanding
- Agents combine tools and reasoning for modern document systems
- Real-world document understanding requires OCR, layout detection, vision language models, agentic workflows, and validation

In the next lesson, explore how OCR has evolved over four decades—from Tesseract to modern deep learning approaches like PaddleOCR—and why that evolution matters for real-world document workflows.

[markdown] cell 34

Let's give the agent a new task: extract the Training Cost (FLOPs) for English-to-German translation for all methods from this table.

[markdown] cell 35

The raw OCR output:
- Could not capture the student name
- Fill-in-the-blank answers are mostly incorrect ("am" read as "Aum")
- Numbers recognized as letters
- Some answers completely missed

The LLM can assume and correct some answers, but it may **overcorrect**—for example, changing "is" to "are" based on grammar rules, even though the student wrote "is".

> **Important:** When processing student work, capture what the student actually wrote, not what's grammatically correct.

### 5.3. Low-Quality Receipts

Receipts are messy—low resolution, thermal printing, misaligned text, shadows. Let's see how the agent handles this.

[markdown] cell 36

<a id="2"></a>

## 2. Create OCR Tool

The `@tool` decorator from LangChain transforms this function into a tool the agent can recognize and call by name.

This function takes an `image_path`, uses Tesseract to extract text, and returns the result. During the agent loop, the LLM decides when to call the OCR tool, receives the text output, and continues reasoning.

> **Key Insight:** The agent's reasoning quality depends on the inputs it receives. Poor OCR results lead to poor conclusions.

[markdown] cell 37

<a id="3"></a>

## 3. Create the Agent

Build the agent with three key components:

1. **The LLM (Brain)**: GPT-4o-mini for reasoning and decision-making
2. **The Tools**: OCR for reading documents
3. **The Prompt**: Instructions on available tools and how to use them

This implements the **ReAct (Reason + Act) framework**: Think, Act, Observe, repeat. The agent loop enables adaptability and error correction.

[markdown] cell 38

<a id="4"></a>

## 4. Run the Agent and Extract Information

When we ask the agent to extract the tax and total:
1. It recognizes it needs OCR
2. It calls the OCR tool
3. It reads the text **semantically** (understanding meaning, not just patterns)
4. It returns structured JSON

No regex, no rules, no templates. This is why agentic systems are replacing static intelligent document processing (IDP) pipelines.

---

## Lesson 5: Lab 2: Document Processing with PaddleOCR — works/L4/L4.ipynb


[markdown] cell 0

# Lab 2: Document Processing with PaddleOCR

In this lesson, you'll learn how OCR has evolved over time—from earlier approaches relying on the shapes of letters (Tesseract) to modern deep learning systems (PaddleOCR).

**Learning Objectives:**
- Understand the shift from traditional OCR to deep learning OCR
- Use PaddleOCR's two-stage pipeline: text detection + text recognition
- Work with bounding boxes and confidence scores
- Compare PaddleOCR's improvements over Tesseract on real-world documents
- Identify PaddleOCR's limitations with charts, figures, and multi-column layouts
- Use PaddleOCR's Layout Detection to identify document regions

## Background

**Tesseract** represents the traditional, procedural computer vision approach—hand-engineered features, multi-stage pipelines, and explicit rules. It was state-of-the-art until the mid-2010s.

**PaddleOCR** represents the deep learning era (starting around 2015). It uses neural networks for a two-stage pipeline:
1. **Text Detection**: Locate all text regions in the image
2. **Text Recognition**: Decode the text content from each region

This shift mirrors the broader AI evolution—from handcrafted pipelines to data-driven models that learn from examples.

## Outline

- [1. PaddleOCR Basics](#1)
  - [1.1. Create the PaddleOCR Tool](#1-1)
  - [1.2. Create & Run the Agent](#1-2)
  - [1.3. Run PaddleOCR on Table and Handwriting Examples](#1-3)
- [2. PaddleOCR Limitations](#2)
- [3. PaddleOCR Layout Detection](#3)
- [4. More Complex Layout](#4)

[markdown] cell 1

## Setup

Import the packages for the OCR pipeline:
- **Pillow** for image loading
- **OpenCV and NumPy** for image processing
- **Matplotlib** for visualization
- **PaddleOCR** for deep learning-based OCR

[code] cell 2

from PIL import Image
from pathlib import Path
import cv2
import matplotlib.pyplot as plt
import numpy as np
from paddleocr import PaddleOCR
from matplotlib import colormaps
from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain.agents import create_tool_calling_agent
from langchain.agents import AgentExecutor
import csv

[code] cell 3

import os
from dotenv import load_dotenv

# Load environment variables from .env
_ = load_dotenv(override=True)

[markdown] cell 4

<a id="1"></a>

## 1. PaddleOCR Basics

Initialize PaddleOCR with English language support. This loads two models:
- **_DET**: Text detection model (locates text regions)
- **_REC**: Text recognition model (reads characters)

PaddleOCR handles preprocessing and orchestrates both models automatically.

[code] cell 5

# Initialize English OCR model
ocr = PaddleOCR(lang='en')

[markdown] cell 6

This receipt from Lesson 1 will show how PaddleOCR compares to Tesseract.

[code] cell 7

image_path = 'receipt.jpg'
img = Image.open(image_path)
display(img)

[markdown] cell 8

Run OCR on the image. The result contains one page-level dictionary for single-page images.

[code] cell 9

# Run OCR
result = ocr.predict(image_path)

[markdown] cell 10

Print the OCR results containing:
- **Recognized text** strings
- **Confidence scores** for each line
- **Bounding box coordinates** (localization information)

Note two improvements over Tesseract: (1) bounding boxes showing where each text appears, and (2) correct reading of $7.95 (Tesseract misread this as $7.99).

[code] cell 11

page = result[0]
texts = page['rec_texts'] # recognized text strings
scores = page['rec_scores'] # confidence scores for each text line
boxes  = page['rec_polys'] #  bounding box coordinates

for text, score, box in zip(texts, scores, boxes):
    # box is a numpy array like [[x1, y1], [x2, y2], [x3, y3], [x4, y4]]
    coords = box.astype(int).tolist()  # convert to normal list of ints
    print(f"{text:25} | {score:.3f} | {coords}")

[markdown] cell 12

PaddleOCR preprocesses images automatically—correcting rotation, deskewing, and removing noise.

The visualization below shows the preprocessed image with bounding boxes and recognized text. Compare to the original: the background is cleaner and the image is slightly rotated for better alignment.

[code] cell 13

img = page['doc_preprocessor_res']['output_img']

[code] cell 14

img_plot = img.copy()

for text, box in zip(texts, boxes):
    pts = np.array(box, dtype=int)
    cv2.polylines(img_plot, [pts], True, (0, 255, 0), 2)
    x, y = pts[0]
    cv2.putText(img_plot, text, (x, y - 5), 
                cv2.FONT_HERSHEY_SIMPLEX, 0.6, (255, 0, 0), 2)

plt.figure(figsize=(8, 10))
plt.imshow(cv2.cvtColor(img_plot, cv2.COLOR_BGR2RGB))
plt.axis("off")
plt.title("Aligned Bounding Boxes (Processed Image)")
plt.show()

[markdown] cell 15

<a id="1-1"></a>

### 1.1. Create the PaddleOCR Tool

Convert PaddleOCR into a LangChain tool (similar to Lesson 1). The tool returns text, bounding boxes, and confidence scores.

[code] cell 16

from langchain.tools import tool
import base64
from langchain_openai import ChatOpenAI
from typing import List, Dict, Any

@tool
def paddle_ocr_read_document(image_path: str) -> List[Dict[str, Any]]:
    """
    Reads an image from the given path and returns extracted text 
    with bounding boxes.
    
    Returns a list of dictionaries, each containing:
    - 'text': the recognized text string
    - 'bbox': bounding box coordinates [x_min, y_min, x_max, y_max]
    - 'confidence': recognition confidence score (if available)
    """
    try:
        result = ocr.predict(image_path)
        page = result[0]
        
        texts = page['rec_texts'] 
        boxes = page['dt_polys']         
        scores = page.get('rec_scores', [None] * len(texts))  
        
        extracted_items = []
        for text, box, score in zip(texts, boxes, scores):
            x_coords = [point[0] for point in box]
            y_coords = [point[1] for point in box]
            bbox = [min(x_coords), min(y_coords), max(x_coords), 
                    max(y_coords)]
            
            item = {
                'text': text,
                'bbox': bbox,
            }
            if score is not None:
                item['confidence'] = score
                
            extracted_items.append(item)
        
        return extracted_items
    
    except Exception as e:
        return [{"error": f"Error reading image: {e}"}]

[markdown] cell 17

<a id="1-2"></a>

### 1.2. Create & Run the Agent

Configure the agent with PaddleOCR as its tool. The setup mirrors Lesson 1, using GPT-4o-mini as the LLM.

[code] cell 18

# 1. Define the list of tools
tools = [paddle_ocr_read_document]

# 2. Set up the OpenAI GPT model
llm = ChatOpenAI(
    model="gpt-4o-mini", 
    temperature=0 
)

# 3. Create the OpenAI-compatible prompt
prompt = ChatPromptTemplate.from_messages([
    (
        "system",
        "You are a helpful assistant designed to extract information "+
        "from documents. "
            "You have access to this tool: "
            "Paddle OCR tool to extract raw texts, bounding boxes for "+
            "each text and confidence score from images "
        ),
        ("user", "{input}"),
        MessagesPlaceholder(variable_name="agent_scratchpad"),
    ]
)

# 4. Create a proper tool-calling agent
agent = create_tool_calling_agent(llm, tools, prompt)

# 5. Set up the AgentExecutor to run the tool-enabled loop
agent_executor = AgentExecutor(agent=agent, tools=tools, verbose=True)

[markdown] cell 19

<p style="background-color:#f7fff8; padding:15px; border-width:3px; border-color:#e0f0e0; border-style:solid; border-radius:6px"> 🚨
&nbsp; <b>Different Run Results:</b> The output generated by AI chat models can vary with each execution due to their dynamic, probabilistic nature. Don't be surprised if your results differ from those shown in the video.</p>

[markdown] cell 20

Verify the receipt total. The turquoise output shows PaddleOCR results, and the green output shows LLM reasoning.

With correct OCR inputs (unlike Tesseract's misreads), the total verification succeeds.

[code] cell 21

task = """
Process the document at 'receipt.jpg' and evaluate that 
the total is correct.
"""
response = agent_executor.invoke({"input": task})

[markdown] cell 22

This demonstrates how accurate OCR (PaddleOCR) combined with LLM reasoning produces correct results.

[markdown] cell 23

<a id="1-3"></a>

### 1.3. Run PaddleOCR on the Table and Handwriting Examples

Test PaddleOCR on the table and handwriting examples from Lesson 1.

This helper function runs OCR and visualizes results with bounding boxes.

[code] cell 24

def run_ocr(image_path, ocr_model = ocr, show_text = True):

    display(Image.open(image_path))
    result = ocr.predict(image_path)
    
    page = result[0]
    texts  = page['rec_texts'] 
    scores = page['rec_scores'] 
    boxes  = page['rec_polys'] 
    
    for text, score, box in zip(texts, scores, boxes):
        coords = box.astype(int).tolist()  
        print(f"{text:25} | {score:.3f} | {coords}")
        
    img = page['doc_preprocessor_res']['output_img'] 
    img_plot = img.copy()

    image_path = Path(image_path)
    output_path = image_path.with_stem(image_path.stem + "_output")  
    cv2.imwrite(str(output_path), img)
    
    for text, box in zip(texts, boxes):
        pts = np.array(box, dtype=int)
        cv2.polylines(img_plot, [pts], True, (0, 255, 0), 2)
        x, y = pts[0]
        if show_text:
            cv2.putText(img_plot, text, 
                        (x, y - 5), cv2.FONT_HERSHEY_SIMPLEX, 
                        0.6, (255, 0, 0), 2)
    
    plt.figure(figsize=(8, 10))  
    plt.imshow(cv2.cvtColor(img_plot, cv2.COLOR_BGR2RGB))
    plt.axis("off")
    plt.title("Aligned Bounding Boxes (Processed Image)")
    plt.show()

[markdown] cell 25

#### Table Example

Inspect the output for errors. Notice exponential notation issues—`10^20` may be read as `1020`. This affects both PaddleOCR and Tesseract.

[code] cell 26

run_ocr("table.png")

[markdown] cell 27

Extract FLOPs from the EN-DE column. Notice:
- **ByteNet** and **Deep-Att** correctly marked as "not found" (blank cells)
- Scientific notation corrected (e.g., `1020` → `10^20`)

This demonstrates LLM reasoning—recognizing that FLOPs (floating point operations) must be large numbers, not small integers like 1020.

[code] cell 28

task = """
Extract the Training Cost (FLOPs) for EN-DE for ALL methods from 
the table.png using the OCR tool.
Return as a list with model name and its training cost.
"""

response = agent_executor.invoke({"input": task})

# Display results side by side
print("\n" + "─"*35 + " LLM RESULT " + "─"*33)
print("="*80)
print(response["output"])
print("="*80)

[markdown] cell 29

#### Handwriting Example

Test PaddleOCR on student handwriting. Observe:
- Student name may be misread (handwriting remains challenging)
- Question 1 may have OCR artifacts
- **Question 9** ("They is dancing") correctly reads "is"—an improvement over Tesseract

The prompt instructs the agent not to correct grammatical errors, preserving the student's original answers.

[code] cell 30

run_ocr("handwritten.jpg")

[code] cell 31

task = """
Please process the document at 'handwritten.jpg' using ocr 
and extract the following information in JSON format:
- `student name`
- `student answer to all the ten questions`
Do not correct any grammatical errors.
"""

response = agent_executor.invoke({"input": task})

print("\n" + "─"*35 + " LLM RESULT " + "─"*33)
print(response["output"])
print("="*80)

[markdown] cell 32

**Results:**
- Correct JSON formatting
- Grammatical error preserved (question 9: "is" instead of "are")—the LLM did not override the student's answer

**Takeaway:** PaddleOCR's two-stage pipeline reduces character-level errors compared to Tesseract, but handwriting remains challenging.

[markdown] cell 33

<a id="2"></a>

## 2. PaddleOCR Limitations

Test PaddleOCR on challenging cases that expose its limitations.

### Charts and Figures

This `report.png` document contains a table (top), text (center), and a **line chart** with caption (bottom).

[code] cell 34

run_ocr("report.png", show_text=False)

[markdown] cell 35

**Observations:**
- Table and text extracted successfully
- **Line chart** not recognized as a unit—no bounding box around it
- Axis labels (0, -2, -4, -6) detected but **without context**
- No indication these labels belong to a chart or represent Y-axis values

**Limitation:** PaddleOCR cannot understand charts and figures as semantic units.

### Multi-Column Layouts

This `article.jpg` shows a typical academic article with multiple columns, an abstract, callout boxes, and tables.

[code] cell 36

run_ocr("article.jpg", show_text=False)

[markdown] cell 37

**The Problem: Reading Order**

Correct reading: down the left column, then the next column.

PaddleOCR reads: straight across all columns.

Result: "in most of the Westernized countries that undertake..." becomes "in most of the Westernized countries system based on some of the interview..."

This produces nonsensical text and garbles multi-page documents.

> **Limitation:** PaddleOCR cannot handle multi-column layouts correctly—it reads horizontally across columns instead of vertically within columns.

[markdown] cell 38

<a id="3"></a>

## 3. PaddleOCR Layout Detection

Layout understanding is critical for real-world OCR—multi-column articles, complex reports, and structured documents are everywhere.

PaddleOCR includes a **Layout Detection** module that identifies document regions (paragraphs, tables, figures) before text extraction.

[code] cell 39

from paddleocr import LayoutDetection

[code] cell 40

layout_engine = LayoutDetection()

[markdown] cell 41

This function processes images with the layout engine, returning:
- **label**: Region type (text, chart, table, etc.)
- **score**: Confidence score
- **bbox**: Bounding box coordinates

[code] cell 42

def process_document(image_path):
    # Get layout regions
    layout_result = layout_engine.predict(image_path)
    
    # Parse the boxes
    regions = []
    for box in layout_result[0]['boxes']:
        regions.append({
            'label': box['label'],
            'score': box['score'],
            'bbox': box['coordinate'],  # [x1, y1, x2, y2]
        })
    
    # Sort by confidence
    regions = sorted(regions, key=lambda x: x['score'], reverse=True)
    
    return regions

[markdown] cell 43

Apply layout detection to the economic report. The labels identify region types: **text**, **chart**, **paragraph_title**, **table**, **footer**, etc.

[code] cell 44

regions = process_document("report.png")

for r in regions:
    print(f"{r['label']:20} score: {r['score']:.3f}  bbox: {[int(x) for x in r['bbox']]}")

[markdown] cell 45

Visualize layout detection results with color-coded bounding boxes for each region type.

[code] cell 46

def visualize_layout(image_path, min_confidence=0.5):
    
    layout_result = layout_engine.predict(image_path)
    
    img = cv2.imread(image_path)
    img_plot = img.copy()
    
    # Get all unique labels
    labels = list(set(box['label'] for box in layout_result[0]['boxes']))
    
    # Generate colors dynamically from colormap
    cmap = colormaps.get_cmap('tab20') 
    color_map = {}
    for i, label in enumerate(labels):
        rgba = cmap(i % 20)
        # Convert to BGR (0-255) for OpenCV
        color_map[label] = (int(rgba[2]*255), int(rgba[1]*255), int(rgba[0]*255))
    
    for box in layout_result[0]['boxes']:
        if box['score'] < min_confidence:
            continue
            
        label = box['label']
        score = box['score']
        coords = box['coordinate']
        
        color = color_map[label]
        
        x1, y1, x2, y2 = [int(c) for c in coords]
        pts = np.array([[x1, y1], [x2, y1], [x2, y2], [x1, y2]], dtype=int)
        
        cv2.polylines(img_plot, [pts], True, color, 2)
        text = f"{label} ({score:.2f})"
        cv2.putText(img_plot, text, (x1, y1-8), cv2.FONT_HERSHEY_SIMPLEX, 0.6, color, 2)
    
    return img_plot

[markdown] cell 47

Visualize layout detection on the economic report. Notice:
- Multiple **text** blocks
- **Paragraph_title** and **table** regions
- **Chart** with a complete bounding box (not just axis labels)
- Small elements: **number** and **footer**

The layout model correctly identifies all major document regions.

[code] cell 48

# Run visualization
result_image = visualize_layout("report.png", min_confidence=0.5)

# Display with matplotlib
plt.figure(figsize=(12, 14))
plt.imshow(cv2.cvtColor(result_image, cv2.COLOR_BGR2RGB))
plt.axis("off")
plt.title("Layout Detection Results")
plt.show()

[markdown] cell 49

Apply layout detection to the multi-column article. Notice region labels:
- **text**, **paragraph_title**, **document_title**, **abstract**
- **footnote**, **footer**, **table**

Layout detection preserves column boundaries—text blocks stay intact, preventing the reading order errors seen earlier.

[code] cell 50

# Run visualization
result_image = visualize_layout("article.jpg", min_confidence=0.5)

# Display with matplotlib
plt.figure(figsize=(12, 14))
plt.imshow(cv2.cvtColor(result_image, cv2.COLOR_BGR2RGB))
plt.axis("off")
plt.title("Layout Detection Results")
plt.show()

[markdown] cell 51

<a id="4"></a>

## 4. More Complex Layout

Test layout detection on a **bank statement**. Bank statements require extracting key-value pairs from complex tabular layouts.

Watch for:
- Table header detection accuracy
- Whether multiple tables are distinguished
- Small text (legal disclaimers) detection

[code] cell 52

# Run visualization
result_image = visualize_layout("bank_statement.png", min_confidence=0.5)

# Display with matplotlib
plt.figure(figsize=(15, 20))
plt.imshow(result_image)
plt.axis('off')
plt.title('Layout Detection Results')
plt.tight_layout()
plt.show()

[markdown] cell 53

## Summary

**Main Takeaways:**

| Aspect | PaddleOCR | Tesseract |
|--------|-----------|----------|
| **Era** | Deep Learning | Traditional/Procedural |
| **Approach** | Neural networks | Hand-engineered rules |
| **Strength** | Real-world documents, irregular text | Clean printed text |
| **Output** | Text + bounding boxes + confidence scores | Text only |

**Key Insights:**
- PaddleOCR uses deep learning for superior accuracy on real-world documents
- Basic OCR processes **individual text lines** without document structure
- **Layout Detection** adds region-level understanding (paragraphs, tables, figures)
- Still lacks full semantic understanding of document meaning
- Future lessons introduce vision-based approaches for deeper comprehension

**Remaining Challenges:**
- Charts/figures not fully understood
- Multi-column reading order errors
- Table structure detection limitations
- Handwriting accuracy

The next lesson explores **layout detection and reading order** in depth.

---

## Lesson 7: Lab 3: Building Agentic Document Understanding — works/L6/L6.ipynb


[markdown] cell 0

# Lab 3: Building Agentic Document Understanding

In this lesson, you'll build an intelligent document analysis agent that combines OCR, layout detection, and Vision-Language Model (VLM) tools.

**Learning Objectives:**
- Understand why layout detection and reading order matter for document intelligence
- Use PaddleOCR for text extraction with bounding boxes
- Apply LayoutReader (based on LayoutLMv3) to predict correct reading order
- Detect document structure using PaddleOCR's Layout Detection
- Build specialized VLM tools for chart and table analysis
- Create a LangChain agent that orchestrates OCR context with VLM tools

## Background

**The Challenge:**
Flattening documents to text loses critical structure—columns merge, tables become unordered text, captions separate from figures, and reading order is unpredictable.

**Layout Detection** identifies semantic regions (paragraphs, tables, figures, headers) and their locations.

**Reading Order** determines the correct sequence to read detected regions—critical for multi-column layouts and documents with floating elements.

**Vision-Language Models (VLMs)** can analyze visual content but may hallucinate and lack precise grounding to specific regions.

**The Solution:** Combine layout detection for deterministic structure with VLM reasoning for visual interpretation.

## Outline

- [1. Text Extraction with PaddleOCR + LayoutLM Ordering](#1)
  - [1.1. Running OCR on the Document](#1-1)
  - [1.2. Visualizing OCR Bounding Boxes](#1-2)
  - [1.3. Structuring OCR Results with a Dataclass](#1-3)
  - [1.4. LayoutLM Reading Order](#1-4)
  - [1.5. Visualizing the Reading Order](#1-5)
  - [1.6. Creating the Ordered Text Output](#1-6)
- [2. Layout Detection with PaddleOCR](#2)
  - [2.1. Processing Document Layout](#2-1)
  - [2.2. Structuring Layout Results](#2-2)
  - [2.3. Visualizing Layout Detection](#2-3)
  - [2.4. Cropping Regions for Agent Tools](#2-4)
- [3. Agent Tools](#3)
  - [3.1. VLM Helper and Prompts](#3-1)
  - [3.2. Creating the AnalyzeChart Tool](#3-2)
  - [3.3. Creating the AnalyzeTable Tool](#3-3)
  - [3.4. Testing the Tools](#3-4)
- [4. LangChain Agent](#4)
  - [4.1. Formatting Context for the Agent](#4-1)
  - [4.2. Creating the System Prompt](#4-2)
  - [4.3. Assembling the Agent](#4-3)
  - [4.4. Testing the Agent](#4-4)

[markdown] cell 1

## Setup

Load environment variables including the OpenAI API key for VLM tools and agent.

[code] cell 2

import os
from dotenv import load_dotenv

_ = load_dotenv(override=True)

[markdown] cell 3

Import essential libraries:
- **Pillow** for image loading and manipulation
- **cv2 (OpenCV)** for image processing and bounding box visualization
- **matplotlib** for result visualization
- **numpy** for numerical operations on arrays
- **dataclass** for structured data storage
- **typing** for type hints

[code] cell 4

from PIL import Image
from pathlib import Path
import cv2
import matplotlib.pyplot as plt
import numpy as np
from dataclasses import dataclass
from typing import List, Dict, Any

[markdown] cell 5

<a id="1"></a>

## 1. Text Extraction with PaddleOCR + LayoutLM Ordering

Extract text and determine reading order using PaddleOCR and LayoutLM.

PaddleOCR returns three components for each detected text region:
- **Recognized text** strings
- **Confidence scores**
- **Bounding box coordinates** (4-point polygons)

[code] cell 6

from paddleocr import PaddleOCR

# Initialize PaddleOCR 
ocr = PaddleOCR(lang='en')

# Load image
image_path = "report_original.png"
display(Image.open(image_path))

[markdown] cell 7

<a id="1-1"></a>

### 1.1. Running OCR on the Document

Run OCR on the document (the same economics report from previous lessons).

[code] cell 8

# Run OCR 
result = ocr.predict(image_path)
page = result[0]

texts = page['rec_texts']      # recognized text strings
scores = page['rec_scores']    # confidence scores
boxes = page['rec_polys']      # bounding box coordinates

print(f"Extracted {len(texts)} text regions")
print("\nFirst 10 regions:")
for text, score, box in list(zip(texts, scores, boxes))[:10]:
    coords = box.astype(int).tolist()
    print(f"{text:40} | {score:.3f} | {coords}")

[markdown] cell 9

<a id="1-2"></a>

### 1.2. Visualizing OCR Bounding Boxes

Draw bounding boxes to verify OCR detection. Each text line, table cell, and label gets its own box.

[code] cell 10

processed_img = page['doc_preprocessor_res']['output_img']
img_plot = processed_img.copy()
show_text= False

for text, box in zip(texts, boxes):
    pts = np.array(box, dtype=int)
    cv2.polylines(img_plot, [pts], True, (0, 255, 0), 2)
    x, y = pts[0]
    if show_text:
        cv2.putText(img_plot, text, (x, y - 5), 
                    cv2.FONT_HERSHEY_SIMPLEX, 0.6, (255, 0, 0), 2)

plt.figure(figsize=(8, 10))
plt.imshow(cv2.cvtColor(img_plot, cv2.COLOR_BGR2RGB))
plt.axis("off")
plt.title("Aligned Bounding Boxes (Processed Image)")
plt.show()

[markdown] cell 11

<a id="1-3"></a>

### 1.3. Structuring OCR Results with a Dataclass

Structure OCR output using an `OCRRegion` dataclass for cleaner code:
- Typed structure for each text region
- `bbox_xyxy` property converts 4-point polygons to `[x1, y1, x2, y2]` format

[code] cell 12

# Store OCR results in a structured format
@dataclass
class OCRRegion:
    text: str
    bbox: list  # [[x1,y1], [x2,y2], [x3,y3], [x4,y4]]
    confidence: float
    
    @property
    def bbox_xyxy(self):
        """Return bbox as [x1, y1, x2, y2] format."""
        x_coords = [p[0] for p in self.bbox]
        y_coords = [p[1] for p in self.bbox]
        return [min(x_coords), min(y_coords), max(x_coords), max(y_coords)]

ocr_regions: List[OCRRegion] = []
for text, score, box in zip(texts, scores, boxes):
    ocr_regions.append(OCRRegion(
        text=text, 
        bbox=box.astype(int).tolist(), 
        confidence=score
    ))

print(f"Stored {len(ocr_regions)} OCR regions")

[markdown] cell 13

<a id="1-4"></a>

### 1.4. LayoutLM Reading Order

Simple rule-based ordering (top-to-bottom, left-to-right) fails for complex layouts with columns or floating elements.

**LayoutReader** uses LayoutLMv3 trained on ReadingBank (500,000+ annotated pages) to predict correct reading order:
- Input: Bounding boxes normalized to 0-1000 range
- Output: Reading order position for each box
- Handles multi-column layouts and irregular flows beyond rule-based approaches

[code] cell 14

from transformers import LayoutLMv3ForTokenClassification
from layoutreader.v3.helpers import prepare_inputs, boxes2inputs, parse_logits

# Load LayoutReader model
print("Loading LayoutReader model...")
model_slug = "hantian/layoutreader"
layout_model = LayoutLMv3ForTokenClassification.from_pretrained(model_slug)
print("Model loaded successfully!")

[markdown] cell 15

Reading order detection pipeline:

1. **Calculate image dimensions** - Estimate size from bounding boxes with 10% padding
2. **Normalize coordinates** - Scale boxes to 0-1000 range for LayoutLM
3. **Prepare inputs** - Convert to transformer format
4. **Run inference** - Get model predictions
5. **Parse results** - Extract reading order from output logits

[code] cell 16

def get_reading_order(ocr_regions):
    """
    Use LayoutReader to determine reading order of OCR regions.
    Returns list of reading order positions for each region index.
    """
    # 1. Calculate image dimensions from bounding boxes (with padding)
    max_x = max_y = 0
    for region in ocr_regions:
        x1, y1, x2, y2 = region.bbox_xyxy
        max_x = max(max_x, x2)
        max_y = max(max_y, y2)

    image_width = max_x * 1.1   # Add 10% padding
    image_height = max_y * 1.1

    # 2. Convert bboxes to LayoutReader format (normalized to 0-1000)
    boxes = []
    for region in ocr_regions:
        x1, y1, x2, y2 = region.bbox_xyxy
        # Normalize to 0-1000 range
        left = int((x1 / image_width) * 1000)
        top = int((y1 / image_height) * 1000)
        right = int((x2 / image_width) * 1000)
        bottom = int((y2 / image_height) * 1000)
        boxes.append([left, top, right, bottom])

    # 3. Prepare inputs
    inputs = boxes2inputs(boxes)
    inputs = prepare_inputs(inputs, layout_model)
    
    # 4. Run inference
    logits = layout_model(**inputs).logits.cpu().squeeze(0)
    
    # 5. Parse the model's outputs to get reading order
    reading_order = parse_logits(logits, len(boxes))

    return reading_order

# Get reading order
reading_order = get_reading_order(ocr_regions)

print(f"Reading order determined for {len(reading_order)} regions")
print(f"First 20 positions: {reading_order[:20]}")

[markdown] cell 17

<a id="1-5"></a>

### 1.5. Visualizing the Reading Order

Visualize reading order with numbered overlays on each region. Numbers follow the predicted reading sequence.

> **Note:** The model may produce some non-sequential jumps. For complex documents, you may need to fine-tune a custom layout model.

[code] cell 18

import matplotlib.patches as patches

def visualize_reading_order(ocr_regions, image_array, reading_order, title="Reading Order"):
    """
    Visualize OCR regions with their reading order numbers using matplotlib.
    """
    
    fig, ax = plt.subplots(1, figsize=(10, 14))
    ax.imshow(cv2.cvtColor(image_array, cv2.COLOR_BGR2RGB))
    
    # Create order mapping: index -> reading order position
    order_map = {i: order for i, order in enumerate(reading_order)}
    
    for i, region in enumerate(ocr_regions):
        bbox = region.bbox
        if bbox and len(bbox) >= 4:
            # Draw polygon
            ax.add_patch(patches.Polygon(bbox, linewidth=2, 
                                         edgecolor='blue',
                                         facecolor='none', alpha=0.7))
            # Add reading order number at center
            xs = [p[0] for p in bbox]
            ys = [p[1] for p in bbox]
            ax.text(sum(xs)/len(xs), sum(ys)/len(ys), 
                    str(order_map.get(i, i)),
                    fontsize=13, color='red', 
                    ha='center', va='center', fontweight='bold')
    
    ax.set_title(title, fontsize=14)
    ax.axis('off')
    plt.tight_layout()
    plt.show()

visualize_reading_order(ocr_regions, processed_img, 
                        reading_order, "LayoutLM Reading Order")

[markdown] cell 19

<a id="1-6"></a>

### 1.6. Creating the Ordered Text Output

Combine OCR text with reading order:
1. Pair each region with its reading position
2. Sort by position
3. Return structured list with position, text, confidence, and bbox

This ordered text provides agent context for answering text-based questions without VLM calls.

[code] cell 20

# Create ordered text content
def get_ordered_text(ocr_regions, reading_order):
    """
    Return OCR regions sorted by reading order
    with their text and confidence.
    """
    # 1. Create (reading_position, index, region) tuples and sort
    indexed_regions = [(reading_order[i], 
                        i, 
                        ocr_regions[i]) for i in range(len(ocr_regions))]
    
    # 2. Sort by reading position
    indexed_regions.sort(key=lambda x: x[0])  
    
    # 3. Extract ordered text info
    ordered_text = []
    for position, original_idx, region in indexed_regions:
        ordered_text.append({
            "position": position,
            "text": region.text,
            "confidence": region.confidence,
            "bbox": region.bbox_xyxy
        })
    
    return ordered_text

ordered_text = get_ordered_text(ocr_regions, reading_order)

print("Text in reading order:")
print("=" * 70)
ordered_text[:5]

[markdown] cell 21

<a id="2"></a>

## 2. Layout Detection with PaddleOCR

Beyond text extraction, identify **content types** using layout detection.

PaddleOCR's `LayoutDetection` identifies document structure. Each region includes:
- **label**: Content type (text, table, chart, figure, etc.)
- **score**: Confidence score
- **bbox**: Bounding box in XYXY format

[code] cell 22

from paddleocr import LayoutDetection

# Initialize layout detection 
layout_engine = LayoutDetection()

[markdown] cell 23

<a id="2-1"></a>

### 2.1. Processing Document Layout

Run layout detection to identify content types (text blocks, charts, titles, tables, etc.).

[code] cell 24

# Process document layout 
def process_document(image_path):
    """Get layout regions from document."""
    layout_result = layout_engine.predict(image_path)
    
    regions = []
    for box in layout_result[0]['boxes']:
        regions.append({
            'label': box['label'],
            'score': box['score'],
            'bbox': box['coordinate'],  # [x1, y1, x2, y2]
        })
    
    # Sort by confidence
    regions = sorted(regions, key=lambda x: x['score'], reverse=True)
    return regions

layout_results = process_document(image_path)

print(f"Detected {len(layout_results)} layout regions:")
for r in layout_results:
    print(f"  {r['label']:20} score: {r['score']:.3f}  bbox: {[int(x) for x in r['bbox']]}")

[markdown] cell 25

Top five detected regions:

[code] cell 26

layout_results[0:5]

[markdown] cell 27

<a id="2-2"></a>

### 2.2. Structuring Layout Results

Create a `LayoutRegion` dataclass with unique IDs for tool references.

[code] cell 28

@dataclass
class LayoutRegion:
    region_id: int
    region_type: str
    bbox: list  # [x1, y1, x2, y2]
    confidence: float
    
# Store layout regions in structured format
layout_regions: List[LayoutRegion] = []
for i, r in enumerate(layout_results):
    layout_regions.append(LayoutRegion(
        region_id=i,
        region_type=r['label'],
        bbox=[int(x) for x in r['bbox']],
        confidence=r['score']
    ))

print(f"Stored {len(layout_regions)} layout regions")

[markdown] cell 29

<a id="2-3"></a>

### 2.3. Visualizing Layout Detection

Visualize layout regions with color-coded boxes showing region ID, type, and confidence.

[code] cell 30

# Visualize layout detection 
from matplotlib import colormaps

def visualize_layout(image_path, layout_regions, min_confidence=0.5, 
                     title="Layout Detection"):
    """
    Visualize layout detection results using cv2 (same pattern as L2).
    """
    img = cv2.imread(image_path)
    img_plot = img.copy()
    
    # Get unique labels and generate colors
    labels = list(set(r.region_type for r in layout_regions))
    cmap = colormaps.get_cmap('tab20')
    color_map = {}
    for i, label in enumerate(labels):
        rgba = cmap(i % 20)
        color_map[label] = (int(rgba[2]*255), int(rgba[1]*255), int(rgba[0]*255))
    
    for region in layout_regions:
        if region.confidence < min_confidence:
            continue
            
        color = color_map[region.region_type]
        x1, y1, x2, y2 = region.bbox
        
        # Draw rectangle
        pts = np.array([[x1, y1], [x2, y1], [x2, y2], [x1, y2]], dtype=int)
        cv2.polylines(img_plot, [pts], True, color, 2)
        
        # Add label
        text = f"{region.region_id}: {region.region_type} ({region.confidence:.2f})"
        cv2.putText(img_plot, text, (x1, y1-8), 
                    cv2.FONT_HERSHEY_SIMPLEX, 0.5, color, 2)
    
    plt.figure(figsize=(12, 16))
    plt.imshow(cv2.cvtColor(img_plot, cv2.COLOR_BGR2RGB))
    plt.axis("off")
    plt.title(title)
    plt.show()
    
    return img_plot

visualize_layout(image_path, layout_regions, 
                 min_confidence=0.5, title="PaddleOCR Layout Detection");

[markdown] cell 31

<a id="2-4"></a>

### 2.4. Cropping Regions for Agent Tools

Prepare cropped regions for VLM analysis:
- **Focused analysis** - VLM sees only relevant content
- **Reduced noise** - No surrounding text interference
- **Lower costs** - Smaller images reduce API costs

Images are base64-encoded for vision API compatibility.

[code] cell 32

import base64
from io import BytesIO

# Crop and save layout regions for agent tools
def crop_region(image, bbox, padding=10):
    """Crop a region from image with optional padding."""
    x1, y1, x2, y2 = bbox
    x1 = max(0, x1 - padding)
    y1 = max(0, y1 - padding)
    x2 = min(image.width, x2 + padding)
    y2 = min(image.height, y2 + padding)
    return image.crop((x1, y1, x2, y2))

def image_to_base64(img):
    """Convert PIL Image to base64 string."""
    buffer = BytesIO()
    img.save(buffer, format='PNG')
    return base64.b64encode(buffer.getvalue()).decode('utf-8')

# Load image for cropping
pil_image = Image.open(image_path)

# Store cropped regions in dictionary
region_images = {}
for region in layout_regions:
    cropped = crop_region(pil_image, region.bbox)
    region_images[region.region_id] = {
        'image': cropped,
        'base64': image_to_base64(cropped),
        'type': region.region_type,
        'bbox': region.bbox
    }

print(f"Cropped {len(region_images)} regions")

# Also store full image
full_image_base64 = image_to_base64(pil_image)

[markdown] cell 33

Display all cropped regions available to the agent:

[code] cell 34

# Show cropped regions
fig, axes = plt.subplots(5, 3, figsize=(15, 10))
axes = axes.flatten()

for i, (region_id, data) in enumerate(list(region_images.items())[:14]):
    axes[i].imshow(data['image'])
    axes[i].set_title(f"Region {region_id}: {data['type']}")
    axes[i].axis('off')

# Hide unused subplots
for j in range(i+1, len(axes)):
    axes[j].axis('off')

plt.tight_layout()
plt.show()

[markdown] cell 35

<a id="3"></a>

## 3. Agent Tools

Create two specialized VLM tools with optimized prompts:
- **AnalyzeChart**: Interpret charts and figures
- **AnalyzeTable**: Extract structured table data

Specialized tools enable content-specific prompts and structured JSON outputs.

[code] cell 36

from langchain.tools import tool
from langchain_openai import ChatOpenAI
from langchain.schema import HumanMessage

# Initialize VLM for tools
vlm = ChatOpenAI(model="gpt-4o-mini", temperature=0)

[markdown] cell 37

<a id="3-1"></a>

### 3.1. VLM Helper and Prompts

Prompts define structured VLM output with three components:
1. **Role definition** (e.g., "Chart Analysis specialist")
2. **Extraction fields** (chart type, axes, data points)
3. **JSON template** for consistent formatting

[code] cell 38

# Tool prompts
CHART_ANALYSIS_PROMPT = """You are a Chart Analysis specialist. 
Analyze this chart/figure image and extract:

1. **Chart Type**: (line, bar, scatter, pie, etc.)
2. **Title**: (if visible)
3. **Axes**: X-axis label, Y-axis label, and tick values
4. **Data Points**: Key values (peaks, troughs, endpoints)
5. **Trends**: Overall pattern description
6. **Legend**: (if present)

Return a JSON object with this structure:
```json
{{
  "chart_type": "...",
  "title": "...",
  "x_axis": {{"label": "...", "ticks": [...]}},
  "y_axis": {{"label": "...", "ticks": [...]}},
  "key_data_points": [...],
  "trends": "...",
  "legend": [...]
}}
```
"""

[code] cell 39

TABLE_ANALYSIS_PROMPT = """You are a Table Extraction specialist. 
Extract structured data from this table image.

1. **Identify Structure**: 
    - Column headers, row labels, data cells
2. **Extract All Data**: 
    - Preserve exact values and alignment
3. **Handle Special Cases**: 
    - Merged cells, empty cells (mark as null), multi-line headers

Return a JSON object with this structure:
```json
{{
  "table_title": "...",
  "column_headers": ["header1", "header2", ...],
  "rows": [
    {{"row_label": "...", "values": [val1, val2, ...]}},
    ...
  ],
  "notes": "any footnotes or source info"
}}
```
"""

[markdown] cell 40

Call VLM with multimodal messages containing prompt and base64-encoded image.

[code] cell 41

def call_vlm_with_image(image_base64: str, prompt: str) -> str:
    """Call VLM with an image and prompt."""
    message = HumanMessage(
        content=[
            {"type": "text", "text": prompt},
            {
                "type": "image_url",
                "image_url": {"url": f"data:image/png;base64,{image_base64}"}
            }
        ]
    )
    response = vlm.invoke([message])
    return response.content

[markdown] cell 42

<a id="3-2"></a>

### 3.2. Creating the AnalyzeChart Tool

The `@tool` decorator converts functions to agent-usable tools. This tool validates region existence, retrieves cropped images, and calls the VLM with the chart analysis prompt.

[code] cell 43

@tool
def AnalyzeChart(region_id: int) -> str:
    """Analyze a chart or figure region using VLM. 
    Use this tool when you need to extract data from charts, graphs, or figures.
    
    Args:
        region_id: The ID of the layout region to analyze (must be a chart/figure type)
    
    Returns:
        JSON string with chart type, axes, data points, and trends
    """
    if region_id not in region_images:
        return f"Error: Region {region_id} not found. Available regions: {list(region_images.keys())}"
    
    region_data = region_images[region_id]
    
    if region_data['type'] not in ['chart', 'figure']:
        return f"Warning: Region {region_id} is type '{region_data['type']}', not a chart/figure. Proceeding anyway."
    
    result = call_vlm_with_image(region_data['base64'], CHART_ANALYSIS_PROMPT)
    
    return result

print("AnalyzeChart tool defined")

[markdown] cell 44

<a id="3-3"></a>

### 3.3. Creating the AnalyzeTable Tool

Create the table extraction tool using the table-specific prompt for structured data with headers and rows.

[code] cell 45

@tool
def AnalyzeTable(region_id: int) -> str:
    """
    Extract structured data from a table region using VLM.
    Use this tool when you need to extract tabular data 
    with headers and rows.
    
    Args:
        region_id: The ID of the layout region to analyze (must be a table type)
    
    Returns:
        JSON string with table headers, rows, and any notes
    """
    if region_id not in region_images:
        return f"Error: Region {region_id} not found. Available regions: {list(region_images.keys())}"
    
    region_data = region_images[region_id]
    
    if region_data['type'] != 'table':
        return f"Warning: Region {region_id} is type '{region_data['type']}', not a table. Proceeding anyway."
    
    result = call_vlm_with_image(region_data['base64'], TABLE_ANALYSIS_PROMPT)
    return result

print("AnalyzeTable tool defined")

[markdown] cell 46

<a id="3-4"></a>

### 3.4. Testing the Tools

Test tools individually to verify VLM connection and prompt effectiveness.

Analyze the first chart region. Data points are approximate—VLMs have limitations in precise visual localization.

[code] cell 47

# Test the tools
print("Testing AnalyzeChart...")
chart_regions = [r for r in layout_regions if r.region_type in ['chart', 'figure']]
if chart_regions:
    test_result = AnalyzeChart.invoke({"region_id": chart_regions[0].region_id})
    print(f"Chart analysis result:\n{test_result[:500]}...")
else:
    print("No chart regions found")

[markdown] cell 48

Test the table tool. Works well for simple tables but struggles with complex layouts and may hallucinate.

[code] cell 49

# Test table tool
print("Testing AnalyzeTable...")
table_regions = [r for r in layout_regions if r.region_type == 'table']
if table_regions:
    test_result = AnalyzeTable.invoke({"region_id": table_regions[0].region_id})
    print(f"Table analysis result:\n{test_result[:500]}...")
else:
    print("No table regions found")

[markdown] cell 50

<a id="4"></a>

## 4. LangChain Agent

Build the agent to orchestrate all components:
1. Receive question about document
2. Read system prompt with OCR text and layout info
3. Decide whether to answer from text or use tools
4. Call appropriate tools for visual content
5. Combine information into coherent response

[markdown] cell 51

Verify data structures: ordered text (OCR + LayoutLM) and layout regions (layout detection).

[code] cell 52

ordered_text[0]

[code] cell 53

layout_regions[0]

[markdown] cell 54

<a id="4-1"></a>

### 4.1. Formatting Context for the Agent

Convert data structures to readable text for the system prompt—the agent's "memory" of the document.

[code] cell 55

#Prepare context for the agent
def format_ordered_text(ordered_text, max_items=50):
    """Format ordered text for the system prompt."""
    lines = []
    for item in ordered_text[:max_items]:
        lines.append(f"[{item['position']}] {item['text']}")
    
    if len(ordered_text) > max_items:
        lines.append(f"... and {len(ordered_text) - max_items} more text regions")
    
    return "\n".join(lines)

def format_layout_regions(layout_regions):
    """Format layout regions for the system prompt."""
    lines = []
    for region in layout_regions:
        lines.append(f"  - Region {region.region_id}: {region.region_type} (confidence: {region.confidence:.3f})")
    return "\n".join(lines)

# Create the formatted strings
ordered_text_str = format_ordered_text(ordered_text)
layout_regions_str = format_layout_regions(layout_regions)

print("Formatted context for agent:")
print(f"- Ordered text: {len(ordered_text_str)} chars")
print(f"- Layout regions: {len(layout_regions_str)} chars")

[markdown] cell 56

<a id="4-2"></a>

### 4.2. Creating the System Prompt

Construct the system prompt with:
- **Role definition**: Document Intelligence Agent
- **Document context**: OCR text in reading order
- **Layout information**: Region types and IDs
- **Tool descriptions**: When to use each tool
- **Instructions**: How to handle different content types

[code] cell 57

# System prompt for the agent
SYSTEM_PROMPT = f"""You are a Document Intelligence Agent. 
You analyze documents by combining OCR text with visual analysis tools.

## Document Text (in reading order)
The following text was extracted using OCR and ordered using LayoutLM.

{ordered_text_str}

## Document Layout Regions
The following regions were detected in the document:

{layout_regions_str}

## Your Tools
- **AnalyzeChart(region_id)**: 
    - Use for chart/figure regions to extract data points, axes, and trends
- **AnalyzeTable(region_id)**: 
    - Use for table regions to extract structured tabular data

## Instructions
1. For TEXT regions: 
    - Use the OCR text provided above (it's already extracted)
2. For TABLE regions: 
    - Use the AnalyzeTable tool to get structured data
3. For CHART/FIGURE regions: 
    - Use the AnalyzeChart tool to extract visual data

When answering questions about the document, 
use the appropriate tools to get accurate information.
"""

print("System prompt created")
print(f"Total length: {len(SYSTEM_PROMPT)} characters")

[markdown] cell 58

<a id="4-3"></a>

### 4.3. Assembling the Agent

Assemble the agent using `create_tool_calling_agent`:
- **Tools**: AnalyzeChart and AnalyzeTable
- **LLM**: GPT-4o-mini for cost efficiency
- **Prompt**: System context + user input + agent scratchpad
- **Verbose mode**: Shows agent reasoning process

[code] cell 59

# Initialize the agent (using LangChain 0.1.x API)
tools = [AnalyzeChart, AnalyzeTable]

# LLM for the agent 
agent_llm = ChatOpenAI(model="gpt-4o-mini", temperature=0)

from langchain_core.prompts import ChatPromptTemplate, MessagesPlaceholder
from langchain.agents import create_tool_calling_agent
from langchain.agents import AgentExecutor

prompt = ChatPromptTemplate.from_messages(
    [
        ("system",SYSTEM_PROMPT),
        ("user", "{input}"),
        MessagesPlaceholder(variable_name="agent_scratchpad"),
    ]
)


# 4. Create the tool-calling agent
agent = create_tool_calling_agent(agent_llm, tools, prompt)

# 5. Set up the AgentExecutor to run the tool-enabled loop
agent_executor = AgentExecutor(agent=agent, tools=tools, verbose=True)

[markdown] cell 60

<a id="4-4"></a>

### 4.4. Testing the Agent

Test the agent with three question types.

[markdown] cell 61

<p style="background-color:#f7fff8; padding:15px; border-width:3px; border-color:#e0f0e0; border-style:solid; border-radius:6px"> 🚨
&nbsp; <b>Different Run Results:</b> The output generated by AI chat models can vary with each execution due to their dynamic, probabilistic nature. Don't be surprised if your results differ from those shown in the video.</p>

[markdown] cell 62

**Test 1: Document Overview**

Ask a general question answerable from OCR text alone (no tool calls needed).

[code] cell 63

# Test the agent with a simple question
response = agent_executor.invoke({
    "input": "What types of content are in this document?"
              "List the main sections.",
})
print("\n" + "="*60)
print("Agent Response:")
print("="*60)
print(response["output"])

[markdown] cell 64

**Test 2: Table Data Extraction**

Extract table data by calling the `AnalyzeTable` tool. Verbose output shows reasoning.

[code] cell 65

# Test with table extraction
response = agent_executor.invoke({
    "input": "Extract the data from the table in this document." 
             "Return it in a structured format."})
print("\n" + "="*60)
print("Agent Response:")
print("="*60)
print(response["output"])

[markdown] cell 66

**Test 3: Chart Analysis**

Analyze the chart using the `AnalyzeChart` tool to extract visual information unavailable from OCR text.

[code] cell 67

# Test with chart analysis
response = agent_executor.invoke({
    "input": "Analyze the chart/figure in this document." 
    "What trends does it show?"})
print("\n" + "="*60)
print("Agent Response:")
print("="*60)
print(response["output"])

[markdown] cell 68

## Summary

Built a complete agentic document intelligence pipeline combining multiple AI technologies.

**Pipeline Components:**

| Component | Purpose | Output |
|-----------|---------|--------|
| **PaddleOCR** | Text extraction | Text + bounding boxes + confidence |
| **LayoutReader** | Reading order prediction | Ordered sequence of text regions |
| **Layout Detection** | Document structure analysis | Region types (table, chart, text) |
| **VLM Tools** | Visual content analysis | Structured JSON from charts/tables |
| **LangChain Agent** | Orchestration | Coherent answers combining all sources |

**Key Insights:**
- **Hybrid system** understands complex documents through combined layout detection (deterministic grounding) and VLMs (visual reasoning)
- Agent intelligently chooses between OCR text and specialized tools

**Limitations:**
- Multi-component pipelines become brittle with document diversity
- Manual tuning, monitoring, and orchestration required
- VLMs hallucinate and lack precise localization

**Next Lesson:** LandingAI's **Agentic Document Extraction (ADE)** unifies layout analysis, text extraction, reading order, multimodal reasoning, and schema-based extraction into a single coordinated workflow.

---

## Lesson 9: Lab 4: Document Understanding with Agentic Document Extraction — works/L8/L8.ipynb


[markdown] cell 0

# Lab 4: Document Understanding with Agentic Document Extraction

In this lab, you'll use LandingAI's **Agentic Document Extraction (ADE)** framework to parse documents and extract key-value pairs using a single API. ADE unifies OCR, layout detection, and vision models into one solution.

**Learning Objectives:**
- Use the **Parse API** to convert documents into structured markdown with visual grounding
- Define **JSON schemas** to extract specific fields from documents
- Use the **Extract API** to pull key-value pairs with source location references
- Explore ADE performance on charts, complex tables, handwriting, and stamps

## Background

ADE is built on three pillars:
- **Vision-First**: Documents are visual objects where meaning is encoded in layout, structure, and spatial relationships
- **Data-Centric**: Models are trained on high-quality, curated data
- **Agentic**: The system plans, decides, acts, and verifies until responses meet quality thresholds

The foundation is the **Document Pre-trained Transformer (DPT)** family, which provides layout detection, text recognition, reading order detection, and figure captioning. On the DocVQA benchmark, ADE achieves 99.15% accuracy, exceeding human performance.

## Outline

- [1. Setup and Authentication](#1)
- [2. Helper Functions](#2)
- [3. Exercise 1: Extract Key-Value Pairs from a Utility Bill](#3)
  - [3.1 Preview the Document](#3-1)
  - [3.2 Parse the Document](#3-2)
  - [3.3 Explore the Output from Parse](#3-3)
  - [3.4 Extract Key-Value Pairs](#3-4)
  - [3.5 Explore the Output from Extract](#3-5)
- [4. Exercise 2: ADE on Difficult Documents](#4)
  - [4.1 Charts and Flowcharts](#4-1)
  - [4.2 Tables with Missing Gridlines](#4-2)
  - [4.3 Handwritten Forms](#4-3)
  - [4.4 Handwritten Calculus](#4-4)
  - [4.5 Illustrations and Infographics](#4-5)
  - [4.6 Stamps and Signatures](#4-6)
- [5. Summary](#5)

[markdown] cell 1

<a id="1"></a>

## 1. Setup and Authentication

Import the required libraries. Key imports from LandingAI:
- `LandingAIADE`: Client for making API calls
- `ParseResponse`: Type for document parsing results
- `ExtractResponse`: Type for field extraction results

[code] cell 2

# General imports

import os
import json
import pymupdf
import pandas as pd
from pathlib import Path
from dotenv import load_dotenv
from IPython.display import display, IFrame, Markdown, HTML
from IPython.display import Image as DisplayImage
from PIL import Image as PILImage, ImageDraw

[code] cell 3

# Imports specific to Agentic Document Extraction

from landingai_ade import LandingAIADE
from landingai_ade.types import ParseResponse, ExtractResponse

[code] cell 4

# Load environment variables from .env
_ = load_dotenv(override=True)

[markdown] cell 5

Initialize the ADE client. The API key is loaded automatically from the environment variable `VISION_AGENT_API_KEY`.

> **Note:** To use ADE outside this course, you can generate a free API key at [va.landing.ai](https://va.landing.ai).

[code] cell 6

# Initialize the client
client = LandingAIADE()
print("Authenticated client initialized")

[markdown] cell 7

<a id="2"></a>

## 2. Helper Functions

Import visualization functions from `helper.py` to display documents and draw bounding boxes around detected chunks.

[code] cell 8

from helper import print_document, draw_bounding_boxes, draw_bounding_boxes_2
from helper import create_cropped_chunk_images

[markdown] cell 9

<a id="3"></a>

## 3. Exercise 1: Extract Key-Value Pairs from a Utility Bill

Parse a utility bill and extract specific fields like current charges, gas usage, and electric usage. The workflow:
1. **Preview** the document
2. **Parse** with DPT-2 to get structured markdown and chunks
3. **Extract** key-value pairs using a JSON schema

[markdown] cell 10

<a id="3-1"></a>

### 3.1 Preview the Document

A combined gas and electric bill from a San Diego utility with monthly billing period, separate charges, and usage history charts.

[code] cell 11

print_document("utility_example/utility_bill.pdf")

[markdown] cell 12

<a id="3-2"></a>

### 3.2 Parse the Document

The **Parse API** converts the document into structured markdown with:
- **Chunks**: Semantic regions (text, tables, figures, logos, marginalia)
- **Bounding boxes**: Coordinates for each chunk
- **Markdown**: Text representation with embedded chunk IDs

Using `dpt-2-latest` provides the most current version of the DPT-2 model.

[code] cell 13

# Specify the file path to the document
document_path = Path("utility_example/utility_bill.pdf")

print("⚡ Calling API to parse document...")

# Parse the document using the Parse() API
parse_result: ParseResponse = client.parse(
    document=document_path,
    model="dpt-2-latest"
)

print(f"Parsing completed.")
print(f"job_id: {parse_result.metadata.job_id}")
print(f"Filename: {parse_result.metadata.filename}")
print(f"Total time (ms): {parse_result.metadata.duration_ms}")
print(f"Total pages: {len(parse_result.splits)}")
print(f"Total markdown characters: {len(parse_result.markdown)}")
print(f"Total chunks: {len(parse_result.chunks)}")

[markdown] cell 14

<a id="3-3"></a>

### 3.3 Explore the Output from Parse

The parse result contains the document structure. Visualize the detected chunks with bounding boxes.

[code] cell 15

# Create and view an annotated version
draw_bounding_boxes(parse_result, document_path)

[markdown] cell 16

Each chunk has a unique ID, type, page number, and bounding box coordinates. Chunk types include: `logo`, `text`, `table`, `figure`, and `marginalia`.

[code] cell 17

# Inspect the first 5 chunks
parse_result.chunks[0:5]

[code] cell 18

print(f"The first chunk has an id: {parse_result.chunks[0].id}")
print(f"The first chunk is type: {parse_result.chunks[0].type}")
print(f"The first chunk is on page: {parse_result.chunks[0].grounding.page}")
print(f"The first chunk is at box coordinates: {parse_result.chunks[0].grounding.box}")

[code] cell 19

# How many chunks of each type?
counts = {}

for chunk in parse_result.model_dump()["chunks"]:
    t = chunk["type"]
    counts[t] = counts.get(t, 0) + 1

print(counts)

[markdown] cell 20

The top-level markdown contains the full document content with embedded chunk IDs. These IDs enable **visual grounding** - tracing extracted values to their source location.

[code] cell 21

print("TOP-LEVEL MARKDOWN CONTENTS")
print(f"{parse_result.markdown[0:500]}")

[markdown] cell 22

Tables are rendered as HTML with unique IDs for each cell. This enables extraction to reference specific table cells.

[code] cell 23

# Chunk-level markdown rendered
display(HTML(parse_result.chunks[9].markdown))

[code] cell 24

print(" ")
print("CHUNK-LEVEL MARKDOWN CONTENTS")
print(f"{parse_result.chunks[9].markdown}")

[markdown] cell 25

<a id="3-4"></a>

### 3.4 Extract Key-Value Pairs from the Document

Define a JSON schema specifying the fields to extract. The schema supports:
- **Nested objects** (e.g., `account_summary` with sub-fields)
- **Multiple types**: `number`, `string`, `boolean`
- **Rich descriptions**: Guide the extraction model

More descriptive field definitions improve extraction accuracy.

[code] cell 26

schema_dict = {
    "type": "object",
    "title": "Utility Bill Field Extraction Schema",
    "properties": {
    "account_summary": {
      "type": "object",
      "title": "Account Summary",
      "properties": {
        "current_charges": {
          "type": "number",
          "description": "The charges incurred during the current billing "
            "period."
        },
        "total_amount_due": {
          "type": "number",
          "description": "The total amount currently due."
        }
      }
    },
    "gas_summary": {
      "type": "object",
      "title": "Gas Usage Summary",
      "properties": {
        "total_therms_used": {
          "type": "number",
          "description": "Total therms of gas used in the billing period."
        },
        "gas_current_charges": {
          "type": "number",
          "description": "The gas charges incurred during the current "
            "billing period."
        },
        "gas_usage_chart": {
          "type": "boolean",
          "description": "Does the document contain a chart of historical "
            "gas usage?"
        },
        "gas_max_month": {
          "type": "string",
          "description": "Which month has the highest historical gas usage? "
            "Return month name only."
        }
      }
    },
    "electric_summary": {
      "type": "object",
      "title": "Electric Usage Summary",
      "properties": {
        "total_kwh_used": {
          "type": "number",
          "description": "Total kilowatt hours of electricity used in the "
            "billing period."
        },
        "electric_current_charges": {
          "type": "number",
          "description": "The gas charges incurred during the current "
            "billing period."
        },
        "electric_usage_chart": {
          "type": "boolean",
          "description": "Does the document contain a chart of historical "
            "electric usage?"
        },
        "electric_max_month": {
          "type": "string",
          "description": "Which month has the highest historical electric "
            "usage? Return month name only."
        }
      }
    }
  }
}

# Convert the dictionary into a JSON-formatted string
schema_json = json.dumps(schema_dict)

[markdown] cell 27

Call the **Extract API** with the schema and markdown from the parse step. The extraction model uses the structured markdown to find and extract the requested fields.

[code] cell 28

print("⚡ Calling API to extract from the document...")

# Using the Extract() API to extract structured data using the schema
extraction_result: ExtractResponse = client.extract(
            schema=schema_json,
            markdown=parse_result.markdown, # Notice that the input used is the top-level markdown from the parse step
            model="extract-latest"
)

print(f"Extraction completed.")

[markdown] cell 29

<a id="3-5"></a>

### 3.5 Explore the Output from Extract

The extraction result contains:
- **extraction**: The extracted values matching your schema
- **extraction_metadata**: References to source chunk/cell IDs for each value

[code] cell 30

# View all extracted values
extraction_result.extraction

[markdown] cell 31

The metadata provides **visual grounding**. Short IDs like `0-a` refer to table cells, while longer UUIDs refer to figure or text chunks. This enables verification UIs that highlight the exact source of each extracted value.

[code] cell 32

# View all metadata for extracted values
extraction_result.extraction_metadata

[markdown] cell 33

<a id="4"></a>

## 4. Exercise 2: ADE Performance on Difficult-to-Parse Documents

See how ADE handles document types that are challenging for traditional OCR and VLM approaches:
- Charts and flowcharts with complex spatial relationships
- Tables with missing gridlines and merged cells
- Handwritten forms with checkboxes and circles
- Illustrations without text
- Official stamps and signatures

The same API and DPT model handles all of these without additional configuration.

[code] cell 34

def parse_document(parse_filename: str, model = "dpt-2-latest", 
                   display_option = "HTML") -> ParseResponse:
    """
    Parse a document with ADE and display the result in the desired format.

    Args:
        parse_filename: Path to the document to parse.
        display_option: One of:
            - "Raw Markdown" : print the markdown as plain text
            - "HTML"         : render the markdown as HTML in the notebook

    Returns:
        ParseResponse: The full parse response object.
    """

    document_path = Path(parse_filename)
    
    print("⚡ Calling API to parse document...")
    
    full_parse_result: ParseResponse = client.parse(  
        #send document to Parse API
        document=document_path, 
        model=model
    )

    _ = draw_bounding_boxes(full_parse_result, document_path=document_path)

    print(f"Parsing completed.")
    print(f"job_id: {full_parse_result.metadata.job_id}")
    print(f"Total pages: {len(full_parse_result.splits)}")
    print(f"Total time (ms): {full_parse_result.metadata.duration_ms}")
    print(f"Total markdown characters: {len(full_parse_result.markdown)}")
    print(f"Number of chunks: {len(full_parse_result.chunks)}")
    print(f" ")
    print("Complete Markdown:")

    if display_option == "Raw Markdown":
        print("Complete Markdown (raw):")
        print(full_parse_result.markdown)

    elif display_option == "HTML":
        print("Rendering markdown as HTML...")
        display(HTML(full_parse_result.markdown))

    else:
        print(
            f"[Unknown display_option '{display_option}'; "
            "valid options are 'Raw Markdown' or 'HTML'. "
            "Defaulting to HTML.]"
        )
        display(HTML(full_parse_result.markdown))

[markdown] cell 35

<a id="4-1"></a>

### 4.1 Charts and Flowcharts

Charts encode meaning through bars, lines, and spatial relationships. Flowcharts use arrows to show connections that don't follow standard reading order.

[code] cell 36

print_document("difficult_examples/Investor_Presentation_pg7.png")

[code] cell 37

parse_document("difficult_examples/Investor_Presentation_pg7.png", 
               display_option = "Raw Markdown")

[markdown] cell 38

This HR flowchart has arrows pointing in multiple directions. Traditional OCR would fail because "Select candidate" appears *above* "Good reference" on the page, but logically follows it in the workflow.

[code] cell 39

print_document("difficult_examples/hr_process_flowchart.png")

[code] cell 40

parse_document("difficult_examples/hr_process_flowchart.png", 
               display_option = "HTML")

[markdown] cell 41

<a id="4-2"></a>

### 4.2 Tables with Many Cells, Missing Gridlines, and Merged Cells

Real-world tables often lack clear gridlines, have merged header cells, or contain blank cells. ADE handles these by understanding the visual structure.

[code] cell 42

print_document("difficult_examples/virology_pg2.pdf")

[code] cell 43

parse_document("difficult_examples/virology_pg2.pdf", 
               display_option = "HTML")

[markdown] cell 44

This "mega table" has over 1,000 cells with merged rows and columns. LLMs typically hallucinate on large tables because they can't hold all the numbers in context. The agentic approach processes tables visually, avoiding this limitation.

[code] cell 45

print_document("difficult_examples/sales_volume.png")

[code] cell 46

parse_document("difficult_examples/sales_volume.png", 
               display_option = "HTML")

[markdown] cell 47

<a id="4-3"></a>

### 4.3 Handwritten Form with Checkboxes and Circles

This patient intake form combines handwriting, checkboxes, and circled selections. ADE detects these interaction patterns and converts them to structured markdown.

[code] cell 48

print_document("difficult_examples/patient_intake.pdf")

[code] cell 49

parse_document("difficult_examples/patient_intake.pdf", 
               display_option = "Raw Markdown")

[markdown] cell 50

<a id="4-4"></a>

### 4.4 Handwritten Calculus Answer Sheet

Mathematical notation like integrals, square roots, and fractions requires understanding visual symbols. ADE can parse handwritten math into structured representations.

[code] cell 51

print_document("difficult_examples/calculus_BC_answer_sheet.jpg")

[code] cell 52

parse_document("difficult_examples/calculus_BC_answer_sheet.jpg", display_option = "HTML")

[markdown] cell 53

<a id="4-5"></a>

### 4.5 Illustrations and Infographics

Some documents contain no text - only illustrations. For these, use `dpt-1-latest` which provides more detailed figure descriptions.

[code] cell 54

print_document("difficult_examples/ikea-assembly.pdf")

[code] cell 55

parse_document("difficult_examples/ikea-assembly.pdf", 
               model = "dpt-1-latest", 
               display_option = "Raw Markdown")

[code] cell 56

print_document("difficult_examples/ikea_infographic.jpg")

[code] cell 57

parse_document("difficult_examples/ikea_infographic.jpg", 
               display_option = "Raw Markdown")

[markdown] cell 58

<a id="4-6"></a>

### 4.6 Certificate of Origin with Stamps and Signatures

Official documents often contain stamps with curved text and handwritten signatures. ADE detects these as `attestation` chunk types and extracts their content.

[code] cell 59

print_document("difficult_examples/certificate_of_origin.pdf")

[code] cell 60

parse_document("difficult_examples/certificate_of_origin.pdf", 
               display_option = "HTML")

[markdown] cell 61

<a id="5"></a>

## 5. Summary

In this lab, you learned how to use LandingAI's Agentic Document Extraction:

| Concept | Description |
|---------|-------------|
| **Parse API** | Converts documents to structured markdown with chunks, bounding boxes, and unique IDs |
| **Extract API** | Pulls key-value pairs using JSON schemas with references for visual grounding |
| **DPT Models** | Document Pre-trained Transformers (DPT-1, DPT-2) that understand documents visually |
| **Chunk Types** | `logo`, `text`, `table`, `figure`, `marginalia`, `attestation` |
| **Visual Grounding** | Each extracted value references its source chunk or table cell ID |

Key takeaways:
- **Single API**: ADE replaces the need to combine OCR, layout detection, and VLM approaches
- **Agentic approach**: The system handles document complexity without user configuration
- **Visual grounding**: Every extracted value can be traced to its source location
- **Robust handling**: Charts, tables, handwriting, stamps processed by the same API

In the next lab (L4c), you'll build a complete document processing pipeline for loan automation using Pydantic schemas and document categorization.

---

## Lesson 10: Lab 4: Document Understanding with Agentic Document Extraction II — works/L9/L9.ipynb


[markdown] cell 0

# Lab 4: Document Understanding with Agentic Document Extraction II

In this lab, you'll build a **complete document processing pipeline** for loan automation. You'll process multiple documents with unknown types, categorize them automatically, extract type-specific fields, and run validation logic.

**Learning Objectives:**
- Use **Pydantic schemas** for defining extraction schemas with type validation
- Build **document categorization** to identify document types automatically
- Create **document-specific extraction schemas** for different financial documents
- Implement **validation logic** to verify extracted data across documents

## Background

Banks receive loan application documents with arbitrary filenames ("uploadA.pdf", "image456.jpg"). The pipeline must:
1. Identify each document type (pay stub, W2, bank statement, etc.)
2. Extract the relevant fields based on document type
3. Validate that all documents belong to the same applicant

## Outline

- [1. Setup and Authentication](#1)
- [2. Helper Functions](#2)
- [3. Full Document Processing Pipeline](#3)
  - [3.1 Preview User-Supplied Documents](#3-1)
  - [3.2 Document Categorization Schema](#3-2)
  - [3.3 Document-Specific Extraction Schemas](#3-3)
  - [3.4 Parse and Categorize Documents](#3-4)
  - [3.5 Extract Financial Data](#3-5)
  - [3.6 Visualize Parsing Results](#3-6)
  - [3.7 Visualize Extracted Fields Only](#3-7)
  - [3.8 Create a Final Dataframe](#3-8)
  - [3.9 Validation Logic](#3-9)
- [4. Summary](#4)

[markdown] cell 1

<a id="1"></a>

## 1. Setup and Authentication

Import the required libraries and initialize the ADE client. This setup is identical to the previous lab.

[code] cell 2

# General imports
import os
import json
import pymupdf
import pandas as pd
from pathlib import Path
from dotenv import load_dotenv
from IPython.display import display, IFrame, Markdown, HTML
from IPython.display import Image as DisplayImage
from PIL import Image as PILImage, ImageDraw

[code] cell 3

# Imports specific to Agentic Document Extraction
from landingai_ade import LandingAIADE
from landingai_ade.types import ParseResponse, ExtractResponse

[code] cell 4

# Load environment variables from .env
_ = load_dotenv(override=True)

[code] cell 5

# Initialize the client
client = LandingAIADE()
print("Authenticated client initialized")

[markdown] cell 6

<a id="2"></a>

## 2. Helper Functions

Import visualization helpers for displaying documents and bounding boxes.

[code] cell 7

from helper import print_document, draw_bounding_boxes, draw_bounding_boxes_2
from helper import create_cropped_chunk_images

[markdown] cell 8

<a id="3"></a>

## 3. Full Document Processing Pipeline: Loan Automation

Imagine you work at a bank reviewing loan applications. Applicants upload various financial documents with arbitrary names. Your pipeline needs to:

1. **Parse** all documents to understand their content
2. **Categorize** each document (Is it a pay stub? Bank statement? ID?)
3. **Extract** the relevant fields based on document type
4. **Validate** that all documents belong to the same person

[markdown] cell 9

<a id="3-1"></a>

### 3.1 Preview the User-Supplied Documents

Preview all documents in the input folder. These are sample documents from different people (for demonstration purposes).

[code] cell 10

def display_directory(directory_path: str):
    """
    Displays all supported documents (PDFs and images) in a directory.

    Args:
        directory_path: Path to the directory containing the documents.
    """
    directory = Path(directory_path)

    if not directory.exists() or not directory.is_dir():
        print(f"Directory not found: {directory_path}")
        return

    # Supported extensions
    supported = {".png", ".jpg", ".jpeg", ".pdf"}

    # Get all matching files
    files = sorted([f for f in directory.iterdir()
                    if f.suffix.lower() in supported])

    if not files:
        print("No supported documents found.")
        return

    # Display each document using your existing helper
    for f in files:
        print(f"\n--- Displaying: {f.name} ---\n")
        print_document(str(f))

[code] cell 11

display_directory("input_folder")

[markdown] cell 12

<a id="3-2"></a>

### 3.2 Document Categorization Schema

This lab uses **Pydantic** instead of JSON to define schemas. Pydantic provides type validation, rich descriptions via `Field()`, and enum support for constrained values.

ADE accepts both JSON and Pydantic schemas, converting Pydantic to JSON before sending to the API.

[code] cell 13

# Import Pydantic for schema definition
# ADE accepts pydantic and JSON schemas.
# Exercise 1 used JSON. Exercise 3 uses pydantic.

from enum import Enum
from pydantic import BaseModel, Field
from landingai_ade.lib import pydantic_to_json_schema

class DocumentType(str, Enum):
    ID = "ID"
    W2 = "W2"
    pay_stub = "pay_stub"
    bank_statement = "bank_statement"
    investment_statement = "investment_statement"

    # Descriptions for each value
    def describe(self) -> str:
        descriptions = {
            "ID": "An official government identification such as a "
            "passport or driver's license.",
            "W2": "A year-end W-2 form reporting annual taxable wages "
            "and withholdings.",
            "pay_stub": "A periodic employee earnings statement.",
            "bank_statement": "A checking or savings account statement "
            "with balances and transactions.",
            "investment_statement": "A brokerage or investment account "
            "statement showing holdings, value, and transactions.",
        }
        return descriptions[self.value]

class DocType(BaseModel):
    type: DocumentType = Field(
        description="The type of document being analyzed.",
        title="Document Type",
    )

[markdown] cell 14

<a id="3-3"></a>

### 3.3 Define Document-Specific Extraction Schemas

Each document type has different fields of interest. Define separate Pydantic schemas for:
- **ID**: Name, issuer, issue date, identifier
- **W2**: Employee/employer names, year, wages (Box 1)
- **Pay Stub**: Employee/employer names, pay period, gross/net pay
- **Bank Statement**: Account owner, bank name, account number, balance
- **Investment Statement**: Account owner, institution, year, total value

[code] cell 15

# ---------------------------------------------------------
# Schema for ID
# ---------------------------------------------------------
class IDSchema(BaseModel):
    name: str = Field(description="Full name of the person", 
                      title="Full Name")
    issuer: str = Field(description="The state or country issuing the "
                        "identification.", title="Issuer")
    issue_date: str = Field(description="The issue date for the "
                            "identification.", title="Issue Date")
    identifier: str = Field(description="The unique identifier such as a "
                            "drivers license number or passport number", 
                            title="Identifier")

# ---------------------------------------------------------
# Schema for W2
# ---------------------------------------------------------
class W2Schema(BaseModel):
    employee_name: str = Field(description="The name of the employee.", 
                               title="Employee Name")
    employer_name: str = Field(description="The name of the employer "
                               "organization issuing the W2.", 
                               title="Employer Name")
    w2_year: int = Field(description="The year of the W2 form.", 
                         title="W2 Year")
    wages_box_1: float = Field(description="The total wages shown in box 1 "
                               "of the form", title="Box 1")

# ---------------------------------------------------------
# Schema for Pay Stubs
# ---------------------------------------------------------
class PaymentStubSchema(BaseModel):
    employee_name: str = Field(description="The name of the employee.", 
                               title="Employee Name")
    employer_name: str = Field(description="The name of the employer "
                               "organization.", title="Employer Name")
    pay_period: str = Field(description="The pay period for the stub.",
                            title="Pay Period")
    gross_pay: float = Field(description="The gross pay amount.",
                             title="Gross Pay")
    net_pay: float = Field(description="The net pay amount after "
                           "deductions.", title="Net Pay")
    
# ---------------------------------------------------------
# Schema for Bank Statements
# ---------------------------------------------------------
class BankStatementSchema(BaseModel):
    account_owner: str = Field(description="The name of the account "
                               "owner(s).", title="Account Owner")
    bank_name: str = Field(description="The name of the bank.", 
                           title="Bank Name")
    account_number: str = Field(description="The bank account number.", 
                                title="Account Number")
    end_date: str = Field(description="The ending date for the statement.", 
                          title="End Date")
    balance: float = Field(description="The current balance of the bank "
                           "account.", title="Bank Balance")

# ---------------------------------------------------------
# Schema for Investment Statements
# ---------------------------------------------------------
class InvestmentStatementSchema(BaseModel):
    account_owner: str = Field(description="The name of the account owner(s)."
                               , title="Account Owner")
    institution_name: str = Field(description="The name of the financial "
                                  "institution.", title="Institution Name")
    investment_year: int = Field(description="The year of the investment "
                                 "statement.", title="Investment Year")
    investment_value: float = Field(description="The total value of the "
                                    "account as of the statement end date.", 
                                    title="Investment Balance")

# ---------------------------------------------------------
# Map document types to their corresponding schemas
# ---------------------------------------------------------
schema_per_doc_type = {
    "bank_statement": BankStatementSchema,
    "investment_statement": InvestmentStatementSchema,
    "pay_stub": PaymentStubSchema,
    "ID": IDSchema,
    "W2": W2Schema,
}

[code] cell 16

# Convert the document type schema to JSON format for API calls
doc_type_json_schema = pydantic_to_json_schema(DocType)

[markdown] cell 17

<a id="3-4"></a>

### 3.4 Parse and Categorize Documents

For each document:
1. **Parse** to extract content (using `split="page"` for per-page markdown)
2. **Categorize** using only the first page (sufficient for identification)

[code] cell 18

input_folder = Path("input_folder")

# Dictionary to store document types and parse results
document_types = {}

# Process each document in the folder
for document in input_folder.iterdir():

    # 🔥 Skip directories so ADE doesn't try to parse them
    if document.is_dir():
        continue
        
    print(f"Processing document: {document.name}")

    # Step 1: Parse the document to extract layout and content
    parse_result: ParseResponse = client.parse(
        document=document,
        split="page",  #Notice that each document is being split by page.
        model="dpt-2-latest"
    )
    print("Parsing completed.")
    print(" ")
    
    # Notice that we only use the first page to determine the document type
    first_page_markdown = parse_result.splits[0].markdown  
    
    # Step 2: Extract document type using the categorization schema
    print("Extracting Document Type...")
    extraction_result: ExtractResponse = client.extract(
        schema=doc_type_json_schema,
        markdown=first_page_markdown
    )
    doc_type = extraction_result.extraction["type"]
    print(f"Document Type Extraction: {doc_type}\n")
    print("       ----------         ")
    print(" ")
    
    # Store results for later use
    document_types[document] = {
        "document_type": doc_type,
        "parse_result": parse_result
    }

[markdown] cell 19

<a id="3-5"></a>

### 3.5 Extract Financial Data Based on Document Type

Now that we know each document's type, we apply the appropriate schema to extract the relevant fields. The schema mapping (`schema_per_doc_type`) ensures each document gets the correct extraction template.

[code] cell 20

# Dictionary to store extraction results
document_extractions = {}

# Extract financial data from each document using its specific schema
for document, extraction in document_types.items():
    print(f"Processing document: {document.name}")

    # Get the appropriate schema for this document type
    json_schema = pydantic_to_json_schema(
        schema_per_doc_type[extraction["document_type"]]
    )

    # Extract structured data using the schema
    extraction_result: ExtractResponse = client.extract(
        schema=json_schema,
        markdown=extraction["parse_result"].markdown
    )
    print("Detailed Extraction:", extraction_result.extraction)

    # Store extraction results
    document_extractions[document] = {
        "extraction": extraction_result.extraction,
        "extraction_metadata": extraction_result.extraction_metadata,
    }

print(document_extractions)

[markdown] cell 21

<a id="3-6"></a>

### 3.6 Visualize Parsing Results with Bounding Boxes

Visualize all detected chunks for each document to verify parsing quality.

[code] cell 22

from helper import draw_bounding_boxes_2

# Combine all extraction data
final_extractions = {}

for document, extraction in document_extractions.items():
    final_extractions[document] = {
        **extraction,
        **document_types[document],
    }

# Visualize all parsed chunks for each document
for document, extraction in final_extractions.items():
    print(f"Visualizing document: {document.name}")
    base_path = f"results/{document.stem}"
    os.makedirs(base_path, exist_ok=True)
    draw_bounding_boxes_2(
        extraction["parse_result"].grounding,
        document,
        base_path=base_path
    )

[code] cell 23

PILImage.open(f"results/uploadC/page_1_annotated.png")

[code] cell 24

PILImage.open(f"results/uploadE/page_1_annotated.png")

[markdown] cell 25

<a id="3-7"></a>

### 3.7 Visualize Extracted Fields Only

For human-in-the-loop systems, highlight only the extracted fields to show reviewers where values originated.

[code] cell 26

for document, extraction in final_extractions.items():
    print(f"Visualizing extracted fields for: {document.name}")
    base_path = f"results_extracted/{document.stem}"

    parse_result = extraction["parse_result"]
    document_grounds = {}

    for label, metadata_value in extraction["extraction_metadata"].items():
        chunk_id = metadata_value["references"][0]
        grounding = parse_result.grounding[chunk_id]
        document_grounds[chunk_id] = grounding

    draw_bounding_boxes_2(
        document_grounds,  # dict of chunk_id -> grounding
        document,
        base_path=base_path
    )

[code] cell 27

PILImage.open(f"results_extracted/uploadC/page_1_annotated.png")

[markdown] cell 28

<a id="3-8"></a>

### 3.8 Create a Final Dataframe

Consolidate all extracted fields into a summary dataframe for a complete view of applicant information.

[code] cell 29

import pandas as pd

# Collect all the fields into a summary dataframe
rows = []

for document, info in document_extractions.items():
    extraction = info["extraction"]
    doc_type = document_types[document]["document_type"]  # from your classification step

    input_folder = document.parent.name
    document_name = document.name

    for field, value in extraction.items():
        rows.append({
            "applicant_folder": input_folder,
            "document_name": document_name,
            "document_type": doc_type,
            "field": field,
            "value": value,
        })

df = pd.DataFrame(rows)

df

[markdown] cell 30

<a id="3-9"></a>

### 3.9 Validation Logic

Apply business logic to validate the submission:
- **Name matching**: Verify all documents belong to the same person
- **Year verification**: Check all documents are from recent years
- **Asset totals**: Calculate the applicant's total net worth

[markdown] cell 31

**Check 1: Name Matching**

Verify that all name fields across documents match to catch mismatched submissions.

[code] cell 32

# Logic check to determine whether the five name fields extracted 
# from five documents match each other.

name_fields = {"account_owner", "employee_name", "name"}
df_names = df[df["field"].isin(name_fields)].copy()
all_names_match = df_names["value"].nunique() == 1

if all_names_match:
    print("✅ All 5 name fields match!")
else:
    print("❌ The name fields do NOT match.")
    print("Values found:")
    print(df_names[["document_name", "field", "value"]])

[markdown] cell 33

**Check 2: Document Year**

Loan applications require recent documents. Extract and verify the year from each document.

[code] cell 34

# Logic to extract and check the year associated with each document

import re

# 1. Fields that may contain a year
year_fields = {
    "w2_year",
    "investment_year",
    "issue_date",
    "end_date",
    "pay_period",
}

# 2. Helper to pull a 4-digit year out of a string/number
def extract_year(value):
    """
    Return a 4-digit year (1900–2099) from a value, or None if none found.
    """
    if value is None:
        return None
    match = re.search(r"\b(19|20)\d{2}\b", str(value))
    return int(match.group(0)) if match else None


# 3. Build a table of years per document
year_rows = []

for doc_name in df["document_name"].unique():
    doc_df = df[df["document_name"] == doc_name]

    # Only rows whose field is one of our year-related fields
    doc_year_fields = doc_df[doc_df["field"].isin(year_fields)]

    for _, row in doc_year_fields.iterrows():
        year_value = extract_year(row["value"])
        year_rows.append({
            "document_name": doc_name,
            "field": row["field"],
            "value": row["value"],
            "year_extracted": year_value,
        })

df_years = pd.DataFrame(year_rows)

print("Per-document year info:")
print(df_years)

[markdown] cell 35

**Check 3: Total Assets**

Sum all bank and investment balances to determine loan eligibility.

[code] cell 36

# Logic to sum all bank balances and all investment balances from your extraction

# Define fields
bank_balance_field = "balance"
investment_balance_field = "investment_value"

# Filter rows
df_bank = df[df["field"] == bank_balance_field].copy()
df_invest = df[df["field"] == investment_balance_field].copy()

# Ensure numeric
df_bank["value"] = pd.to_numeric(df_bank["value"], errors="coerce")
df_invest["value"] = pd.to_numeric(df_invest["value"], errors="coerce")

# Compute totals
total_bank = df_bank["value"].sum()
total_investments = df_invest["value"].sum()
total_assets = total_bank + total_investments

# Print
print(f"Total Bank Balances: ${total_bank:,.2f}")
print(f"Total Investment Balances: ${total_investments:,.2f}")
print(f"Total Assets: ${total_assets:,.2f}")

[markdown] cell 37

<a id="4"></a>

## 4. Summary

In this lab, you built a complete document processing pipeline for loan automation:

| Step | Description |
|------|-------------|
| **Parse** | Convert documents to structured markdown with chunks and grounding |
| **Categorize** | Identify document types using the first page and a categorization schema |
| **Extract** | Apply document-specific Pydantic schemas to extract relevant fields |
| **Visualize** | Display bounding boxes for all chunks or only extracted fields |
| **Validate** | Apply business logic (name matching, year checks, asset totals) |

**Key takeaways:**
- **Pydantic schemas** provide type safety and rich field descriptions
- **Document categorization** enables routing to the correct extraction schema
- **Page splitting** (`split="page"`) efficiently processes multi-page documents
- **Visual grounding** traces every extracted value to its source location
- **Validation logic** catches errors like mismatched names or outdated documents

This pattern applies to many document processing scenarios: insurance claims, healthcare intake, legal review, and invoice processing.

In the next lesson, you'll use ADE for RAG (Retrieval-Augmented Generation) applications.

---
## Lesson 12: Lab 5: Agentic Document Extraction for RAG — works/L11/L11.ipynb


[markdown] cell 0

# Lab 5: Agentic Document Extraction for RAG

In this lab, you'll build a **Retrieval-Augmented Generation (RAG)** pipeline using ADE-parsed documents. RAG enables LLMs to answer questions about documents by retrieving relevant chunks and generating answers grounded in that context.

**Learning Objectives:**
- Understand the three phases of RAG: **Preprocess**, **Retrieve**, and **Generate**
- Load pre-computed ADE parsing results (markdown + chunks with metadata)
- Set up a **ChromaDB** vector database with OpenAI embeddings
- Query the database using **semantic similarity search**
- Implement **hybrid search** with metadata filtering
- Build a **LangChain RAG chain** for question-answering

[markdown] cell 1

## Background

Traditional keyword search fails when questions don't match exact document wording. For example, asking *"What's the operating income for Japan?"* won't find text that says *"Operating Income for Japan segment was $11.8 billion."*

RAG solves this through three phases:
1. **Preprocess**: Parse documents into chunks, embed as vectors, store in database
2. **Retrieve**: Convert query to vector, find semantically similar chunks
3. **Generate**: Pass retrieved chunks as context to LLM for grounded answers

You'll work with **Apple's 10-K SEC filing** (74 pages, 453 chunks) pre-parsed using ADE. Each chunk includes text, bounding box coordinates, page number, and chunk type (text, table, figure) - enabling **visual grounding** for verification.

[markdown] cell 2

## Outline

- [1. Import Libraries](#1)
- [2. Loading ADE-Parsed Data](#2)
- [3. Setting up the Vector Database](#3)
- [4. Querying the Database](#4)
- [5. Hybrid Search](#5)
- [6. RAG with LangChain](#6)

[markdown] cell 3

<a id="1"></a>

## 1. Import Libraries

Key libraries:
- **openai**: Generate vector embeddings (`text-embedding-3-small`)
- **chromadb**: Vector database for storing and querying embeddings
- **langchain**: Framework for building RAG chains

[code] cell 4

import os
import json
import re
from pathlib import Path
from dotenv import load_dotenv

from IPython.display import display, Image, IFrame, Markdown, JSON 

import helper

# OpenAI & ChromaDB - Embedding + Vector Store
import openai
import chromadb

# Langchain 
from langchain.chains import create_retrieval_chain
from langchain_core.prompts import ChatPromptTemplate
from langchain_openai import ChatOpenAI, OpenAIEmbeddings
from langchain_community.vectorstores import Chroma

# Load environment variables from .env
_ = load_dotenv(override=True)

[markdown] cell 5

<div style="background-color:#fff6ff; padding:13px; border-width:3px; border-color:#efe6ef; border-style:solid; border-radius:6px">
<p> 💻 &nbsp; <b>Access <code>requirements.txt</code> and <code>helper.py</code> files:</b> 1) click on the <em>"File"</em> option on the top menu of the notebook and then 2) click on <em>"Open"</em>.

<p> ⬇ &nbsp; <b>Download Notebooks:</b> 1) click on the <em>"File"</em> option on the top menu of the notebook and then 2) click on <em>"Download as"</em> and select <em>"Notebook (.ipynb)"</em>.</p>

<p> 📒 &nbsp; For more help, please see the <em>"Appendix – Tips, Help, and Download"</em> Lesson.</p>

</div>

[markdown] cell 6

<a id="2"></a>

## 2. Loading ADE-Parsed Data

The Apple 10-K document has been pre-parsed using ADE. The output includes:
- **Markdown file**: Full document converted to structured markdown with anchor IDs
- **JSON chunks**: Individual content chunks with metadata (bounding boxes, page numbers, chunk types)

This pre-computed output lets you focus on the RAG pipeline. In production, you would call the ADE Parse API directly.

[code] cell 7

DOC_PATH = Path("apple_10k.pdf")
helper.print_document(DOC_PATH)

[markdown] cell 8

Set up paths to the pre-computed ADE outputs:

[code] cell 9

# Setting Directories and Paths
OUTPUT_DIR = Path("./ade_outputs")
ADE_JSON_PATH = OUTPUT_DIR / "apple_10k_chunks.json"  
ADE_MD_PATH = OUTPUT_DIR / "apple_10k.md"

[markdown] cell 10

Preview the parsed markdown. Notice the anchor IDs - these enable **visual grounding** by linking extracted data back to source locations:

[code] cell 11

# Load and display markdown preview
print("\n Parsed Output (Page 1):")
with open(ADE_MD_PATH, "r", encoding="utf-8") as f:
    markdown_content = f.read()
    # Find first page content (up to first page break or 500 chars)
    first_page = markdown_content[:500]
    print(first_page + "...")

[markdown] cell 12

Load the JSON chunks. Each chunk contains:
- `chunk_id`: Unique identifier (matches anchor IDs in markdown)
- `chunk_type`: "text", "table", or "figure"
- `text`: The actual content
- `bbox`: Bounding box coordinates `[x0, y0, x1, y1]` (normalized 0-1)
- `page`: Page number (0-indexed)

[code] cell 13

# Load the existing JSON chunks
with open(ADE_JSON_PATH, "r", encoding="utf-8") as f:
    loaded_chunks = json.load(f)

print(f"Loaded {len(loaded_chunks)} saved chunks.")

# Show first chunk structure
print(f"\n Sample chunk structure:")
print(json.dumps(loaded_chunks[0], indent=2)[:400] + "...")

print("\n Ready to query!")

[markdown] cell 14

<a id="3"></a>

## 3. Setting up the Vector Database

Set up **ChromaDB** to store vector embeddings. ChromaDB is a lightweight, persistent vector database that supports:
- **HNSW indexing**: Fast approximate nearest neighbor search
- **Metadata filtering**: Query by chunk type, page number, etc.
- **Persistence**: Data survives kernel restarts

You'll use OpenAI's `text-embedding-3-small` to convert text into 1536-dimensional vectors.

[code] cell 15

# Setting Directory and Collectioon name
CHROMA_DB_PATH = Path("./chroma_db")
COLLECTION_NAME = "ade_documents"

# embeding model for vector database 
EMBEDDING_MODEL = "text-embedding-3-small"

# Instantiate the Chroma Client
chroma_client = chromadb.PersistentClient(path=CHROMA_DB_PATH)

# Create or Load ADE Collection
collection = chroma_client.get_or_create_collection(name=COLLECTION_NAME)

[markdown] cell 16

Check if chunks are already in the database from a previous run:

[code] cell 17

print(f"Checking for existing chunks in Chroma...")

# Get all existing chunk IDs from the collection
existing_result = collection.get(
                    ids=[chunk["chunk_id"] for chunk in loaded_chunks])
existing_ids = set(existing_result.get('ids', []))
print(f"Found {len(existing_ids)} existing chunks in collection")

[markdown] cell 18

For each new chunk, generate an embedding and store it with metadata:
- `chunk_type`: Filter by content type (text vs. table)
- `page`: Filter by page number
- `bbox_*`: Bounding box coordinates for visual grounding

[code] cell 19

print(f"Inserting new chunks into Chroma...")

added_count = 0
for i, chunk in enumerate(loaded_chunks):
    chunk_id = chunk["chunk_id"]
    
    # Add chunk if it does not exist
    if chunk_id not in existing_ids:
        text = chunk.get("text", "")
        
        # Skip empty chunks
        if not text or not text.strip():
            continue

        # Generate Embeddings for chunk text with OpenAI
        emb = openai.embeddings.create(
            input=text,
            model=EMBEDDING_MODEL
        ).data[0].embedding
        
        # Flatten Metadata (Simple Types Only)
        metadata = {
            "chunk_type": chunk.get("chunk_type", "unknown"),
            "page": chunk.get("page", 0)
        }
        
        # Add bbox coordinates to metadata
        bbox = chunk.get("bbox")
        if bbox and len(bbox) == 4:
            metadata["bbox_x0"] = float(bbox[0])
            metadata["bbox_y0"] = float(bbox[1])
            metadata["bbox_x1"] = float(bbox[2])
            metadata["bbox_y1"] = float(bbox[3])
        
        # Store in Chroma
        collection.add(
            documents=[text],
            ids=[chunk_id],
            metadatas=[metadata],
            embeddings=[emb]
        )
        
        added_count += 1
        
        # Progress indicator
        if (added_count) % 20 == 0:
            print(f"   Processed {added_count} new chunks...")

print(f"\n✓ Added {added_count} new chunks, skipped existing chunks")

[markdown] cell 20

<a id="4"></a>

## 4. Querying the Database

Create a function to query the vector database:
1. **Embed the query**: Convert question to vector
2. **Similarity search**: Find chunks closest to query vector
3. **Filter by threshold**: Return only results above minimum similarity
4. **Visual grounding**: Display cropped images of source chunks

Similarity score is `1 - distance`, where distance is the L2 (Euclidean) distance between vectors.

[code] cell 21

def rag_query(question, top_k=3, threshold=0.25, show_images=True):
    """
    Query the ADE Chroma index with a natural language question.
    Dynamically extracts and displays JUST the relevant chunk from 
    the PDF.
    
    Args:
        question (str): User query
        top_k (int): Max results to return
        threshold (float): Minimum similarity (1 - distance)
        show_images (bool): Display chunk-level grounding visualizations
    """
    # 1. Embed Query
    q_embed = openai.embeddings.create(
        model=EMBEDDING_MODEL,
        input=question
    ).data[0].embedding

    # 2. Query Chroma
    results = collection.query(
        query_embeddings=[q_embed],
        n_results=top_k,
        include=["documents", "metadatas", "distances"]
    )

    print(f"\n Query: {question}\n")
    print("=" * 80)

    # 3. Parse Results
    retrieved_docs = results["documents"][0]
    retrieved_meta = results["metadatas"][0]
    retrieved_dists = results["distances"][0]
    retrieved_ids = results["ids"][0]

    found_any = False
    for i, (text, meta, dist, cid) in enumerate(zip(
        retrieved_docs, retrieved_meta, retrieved_dists, retrieved_ids
    )):
        similarity = 1 - dist
         # Skip Weak Matches
        if similarity >= threshold:
            
            found_any = True
            page_num = meta.get('page', 0)
            chunk_type = meta.get('chunk_type', 'unknown')
            
            print(f"\n  Result {i+1} (similarity={similarity:.3f}):")
            print(f"   Chunk ID: {cid}")
            print(f"   Type: {chunk_type}, Page: {page_num}" )
            print(f"   Text preview: {text[:200]}...")
            
            # Display chunk-level grounding image
            if show_images:
                # Extract bbox from metadata if available
                bbox = None
                if all(k in meta for k in ['bbox_x0', 'bbox_y0', 'bbox_x1', 'bbox_y1']):
                    bbox = [
                        meta['bbox_x0'],
                        meta['bbox_y0'],
                        meta['bbox_x1'],
                        meta['bbox_y1']
                    ]
                
                # Dynamically extract chunk image from PDF
                print(f"\n Dynamically extracting chunk from PDF...")
                chunk_img = helper.extract_chunk_image(
                    pdf_path=DOC_PATH,
                    page_num=page_num,
                    bbox=bbox,
                    highlight=True,
                    padding=10
                )
                
                if chunk_img:
                    print(f"{chunk_type.title()} chunk (cropped):")
                    display(Image(data=chunk_img))
                else:
                    print(f"Could not extract chunk image")
          
        
        print("-" * 80)

    if not found_any:
        print("No results above similarity threshold.")
    
    return results


print("RAG query function defined with dynamic chunk extraction")

[markdown] cell 22

Test the query function. Visual grounding images verify the retrieved chunks contain relevant information:

[code] cell 23

# Pass in Question in Natural Language, Top_K, and Threshold/L2 Distance
rag_query("What was Apple’s net sales in 2023?", 
          top_k=5, 
          threshold=0.32)

[markdown] cell 24

<a id="5"></a>

## 5. Hybrid Search

Pure semantic search retrieves chunks based on meaning similarity. **Hybrid search** adds metadata filtering using the `where` parameter.

For example, when asking about revenue figures, search **only tables** since financial data is typically tabular. This avoids retrieving narrative text that mentions revenue in passing.

[code] cell 25

q_embed = openai.embeddings.create(
    model=EMBEDDING_MODEL,
    input="What was Apple’s total revenue in 2023?",
).data[0].embedding

results = collection.query(
    query_embeddings=[q_embed],
    n_results=5,
    include=["documents", "metadatas", "distances"],
    where = {"chunk_type": "table"},
)

results["documents"]

[markdown] cell 26

<a id="6"></a>

## 6. RAG with LangChain

Combine retrieval with generation using **LangChain**. The `create_retrieval_chain` builds a pipeline that:
1. Takes a user question
2. Retrieves relevant chunks from the vector store
3. Formats them as context for the LLM
4. Generates a grounded answer

This abstracts the manual embedding and querying steps into a reusable chain.

[markdown] cell 27

First, wrap the ChromaDB collection with LangChain's `Chroma` class to get a retriever interface:

[code] cell 28

vectordb = Chroma(
    collection_name=COLLECTION_NAME,
    embedding_function=OpenAIEmbeddings(model = EMBEDDING_MODEL),
    persist_directory=str(CHROMA_DB_PATH)
)

retriever = vectordb.as_retriever()

[markdown] cell 29

Create the RAG chain with a prompt template. The `{context}` placeholder will be filled with retrieved chunks:

<p style="background-color:#f7fff8; padding:15px; border-width:3px; border-color:#e0f0e0; border-style:solid; border-radius:6px"> 🚨
&nbsp; <b>Different Run Results:</b> The output generated by AI chat models can vary with each execution due to their dynamic, probabilistic nature. Don't be surprised if your results differ from those shown in the video.</p>

[code] cell 30

# Define prompt template
system_prompt = (
    "Use the following pieces of retrieved context to answer the "
    "user's question. "
    "If you don't know the answer, say that you don't know."
    "\n\n"
    "{context}"
)
prompt = ChatPromptTemplate.from_messages(
    [
        ("system", system_prompt),
        ("human", "{input}"),
    ]
)

# Initialize LLM
llm = ChatOpenAI(model="gpt-5-mini", temperature = 1)

# Create the RAG chain
rag_chain = create_retrieval_chain(retriever, prompt | llm)

# Invoke the chain (conceptual)
response = rag_chain.invoke({"input": 
                             "What were Apple net sales in 2023"})
print(response["answer"])

[markdown] cell 31

Try a question requiring understanding trends across years:

[code] cell 32

# Invoke the chain (conceptual)
response = rag_chain.invoke({
    "input": "How did total revenue trend between 2023 and 2022" 
                                       "for iPhone sales?"})
print(response["answer"])

[markdown] cell 33

## Summary

You built a complete RAG pipeline using ADE-parsed documents:

| Step | Component | Purpose |
|------|-----------|--------|
| **Preprocess** | ADE Parse API | Convert PDF to structured chunks with metadata |
| **Embed** | OpenAI `text-embedding-3-small` | Convert text to 1536-dim vectors |
| **Store** | ChromaDB | Persist vectors with metadata for fast retrieval |
| **Retrieve** | Similarity Search | Find chunks semantically similar to query |
| **Filter** | Hybrid Search | Narrow results by chunk type, page, etc. |
| **Generate** | LangChain RAG Chain | Ground LLM answers in retrieved context |
| **Verify** | Visual Grounding | Display source chunks for verification |

**Key Takeaways:**
- RAG enables LLMs to answer questions about documents
- ADE chunk metadata (bbox, page, type) enables visual grounding
- Hybrid search combines semantic similarity with metadata filtering
- LangChain abstracts the RAG pipeline into reusable components

---


## Helper Module Context

_Extracted from: works/L11/helper.py, works/L8/helper.py, works/L9/helper.py, works/helper.py._

_Top-level functions and classes, de-duplicated across helper files. Module-level constants are not included._

```python
def print_document(file_path: str):
    """
    Displays a PDF or image file in the notebook.

    Args:
        file_path: The path to the document file.
    """
    path = Path(file_path)
    if path.exists():
        if path.suffix.lower() in ['.png', '.jpg', '.jpeg']:
            display(DisplayImage(filename=str(path)))
        elif path.suffix.lower() == '.pdf':
            display(IFrame(src=str(path), width=800, height=600))
        else:
            print(f"Unsupported file type: {path.suffix}")
    else:
        print(f"File not found: {file_path}")
```

```python
def draw_bounding_boxes_2(groundings, document_path, base_path="."):
    """
    Draw bounding boxes on document images to visualize parsed chunks.

    Args:
        groundings: Dictionary of grounding objects with chunk locations
        document_path: Path to the original document
        base_path: Directory to save annotated images
    """
    def create_annotated_image(image, groundings, page_num=0):
        """Create an annotated image with grounding boxes and labels."""
        annotated_img = image.copy()
        draw = ImageDraw.Draw(annotated_img)

        img_width, img_height = image.size

        groundings_found = 0
        for gid, grounding in groundings.items():
            # Check if grounding belongs to this page (for multi-page PDFs)
            if grounding.page != page_num:
                continue

            groundings_found += 1
            box = grounding.box

            # Extract normalized coordinates from box
            left, top, right, bottom = box.left, box.top, box.right, box.bottom

            # Convert normalized coordinates to pixel coordinates
            x1 = int(left * img_width)
            y1 = int(top * img_height)
            x2 = int(right * img_width)
            y2 = int(bottom * img_height)

            # Draw bounding box with color based on chunk type
            color = CHUNK_TYPE_COLORS.get(grounding.type, (128, 128, 128))
            draw.rectangle([x1, y1, x2, y2], outline=color, width=3)

            # Draw label background and text
            label = f"{grounding.type}:{gid}"
            label_y = max(0, y1 - 20)
            draw.rectangle([x1, label_y, x1 + len(label) * 8, y1], fill=color)
            draw.text((x1 + 2, label_y + 2), label, fill=(255, 255, 255))

        if groundings_found == 0:
            return None
        return annotated_img

    # Handle PDF documents
    if document_path.suffix.lower() == '.pdf':
        pdf = pymupdf.open(document_path)
        total_pages = len(pdf)

        for page_num in range(total_pages):
            page = pdf[page_num]
            pix = page.get_pixmap(matrix=pymupdf.Matrix(2, 2))  # 2x scaling
            img = PILImage.frombytes("RGB", [pix.width, pix.height], pix.samples)

            # Create and save annotated image for this page
            annotated_img = create_annotated_image(img, groundings, page_num)
            if annotated_img is not None:
                annotated_path = f"{base_path}/page_{page_num + 1}_annotated.png"
                annotated_img.save(annotated_path)
                print(f"Annotated image saved to: {annotated_path}")

        pdf.close()
    else:
        # Handle image files directly
        img = PILImage.open(document_path)
        if img.mode != "RGB":
            img = img.convert("RGB")

        # Create and save annotated image
        annotated_img = create_annotated_image(img, groundings)
        annotated_path = "page_annotated.png"
        annotated_img.save(annotated_path)
        print(f"Annotated image saved to: {annotated_path}")

    return img
```

```python
def draw_bounding_boxes(parse_response, document_path):
    """
    Draw bounding boxes for all grounded chunks on the given document.

    Args:
        parse_response: ADE ParseResponse containing grounding info.
        document_path: Path to the original PDF or image.

    Returns:
        The last annotated PIL Image object (for single-page docs,
        this is the only page).
    """
    
    document_path = Path(document_path)
    
    def create_annotated_image(image, groundings, page_num=0):
        """Create an annotated image with grounding boxes and labels."""
        
        annotated_img = image.copy()
        draw = ImageDraw.Draw(annotated_img)

        img_width, img_height = image.size

        for gid, grounding in groundings.items():
            # Check if grounding belongs to this page (for PDFs)
            if grounding.page != page_num:
                continue

            box = grounding.box

            # Extract coordinates from box
            left, top, right, bottom = box.left, box.top, box.right, box.bottom

            # Convert to pixel coordinates
            x1 = int(left * img_width)
            y1 = int(top * img_height)
            x2 = int(right * img_width)
            y2 = int(bottom * img_height)

            # Draw bounding box
            color = CHUNK_TYPE_COLORS.get(grounding.type, (128, 128, 128))  # Default to gray
            draw.rectangle([x1, y1, x2, y2], outline=color, width=3)

            # Draw label background and text
            label = f"{grounding.type}:{gid}"
            label_y = max(0, y1 - 20)
            draw.rectangle([x1, label_y, x1 + len(label) * 8, y1], fill=color)
            draw.text((x1 + 2, label_y + 2), label, fill=(255, 255, 255))
        
        return annotated_img

    if document_path.suffix.lower() == '.pdf':
        pdf = pymupdf.open(document_path)
        total_pages = len(pdf)
        base_name = document_path.stem

        for page_num in range(total_pages):
            page = pdf[page_num]
            pix = page.get_pixmap(matrix=pymupdf.Matrix(2, 2))  # 2x scaling
            img = PILImage.frombytes("RGB", [pix.width, pix.height], pix.samples)

            # Create and save annotated image
            annotated_img = create_annotated_image(img, parse_response.grounding, page_num)
            annotated_path = f"page_{page_num + 1}_annotated.png"
            # annotated_img.save(annotated_path) #uncomment if you want to save the output
            # print(f"Annotated image saved to: {annotated_path}") #uncomment if you want to save the output

        pdf.close()
    else:
        # Load image file directly
        img = PILImage.open(document_path)
        if img.mode != "RGB":
            img = img.convert("RGB")

        # Create and save annotated image
        annotated_img = create_annotated_image(img, parse_response.grounding)
        annotated_path = "page_annotated.png"
        # annotated_img.save(annotated_path) #uncomment if you want to save the output
        # print(f"Annotated image saved to: {annotated_path}")
        
    display(annotated_img)
```

```python
def create_cropped_chunk_images(parse_result, extraction_metadata, document_path, first_page, doc_name):
    """
    Create cropped images of individual chunks and full page with chunks outlined.

    Returns dict mapping field_name -> {"crop": Image, "outlined": Image}
    """
    pdf = pymupdf.open(document_path)
    page = pdf[first_page]
    pix = page.get_pixmap(matrix=pymupdf.Matrix(2, 2))
    full_page_img = PILImage.frombytes("RGB", [pix.width, pix.height], pix.samples)
    pdf.close()

    img_width, img_height = full_page_img.size
    field_images = {}

    for field_name, metadata in extraction_metadata.items():
        # Get the first chunk reference
        chunk_id = metadata['references'][0]

        if chunk_id not in parse_result.grounding:
            continue

        grounding = parse_result.grounding[chunk_id]

        # Only process if it's on the first page
        if grounding.page != first_page:
            continue

        box = grounding.box
        left, top, right, bottom = box.left, box.top, box.right, box.bottom

        # Convert normalized coordinates to pixels
        x1 = int(left * img_width)
        y1 = int(top * img_height)
        x2 = int(right * img_width)
        y2 = int(bottom * img_height)

        # Add padding for better visibility
        padding = 10
        x1_crop = max(0, x1 - padding)
        y1_crop = max(0, y1 - padding)
        x2_crop = min(img_width, x2 + padding)
        y2_crop = min(img_height, y2 + padding)

        # Create cropped image
        cropped = full_page_img.crop((x1_crop, y1_crop, x2_crop, y2_crop))

        # Create outlined version (full page with just this chunk highlighted)
        outlined = full_page_img.copy()
        draw = ImageDraw.Draw(outlined)
        color = (231, 76, 60)  # Red
        draw.rectangle([x1, y1, x2, y2], outline=color, width=5)

        # Add label
        label = field_name
        label_y = max(0, y1 - 25)
        draw.rectangle([x1, label_y, x1 + len(label) * 10, y1], fill=color)
        draw.text((x1 + 5, label_y + 5), label, fill=(255, 255, 255))

        field_images[field_name] = {
            "crop": cropped,
            "outlined": outlined
        }

    return field_images
```

```python
def get_pdf_page_cached(pdf_path_str, page_num, dpi=150):
    """
    Cache PDF pages for faster repeated access.
    """
    doc = fitz.open(pdf_path_str)
    page = doc[page_num]
    pix = page.get_pixmap(dpi=dpi)
    img = PILImage.frombytes("RGB", [pix.width, pix.height], pix.samples)
    page_width, page_height = page.rect.width, page.rect.height
    doc.close()
    return img, page_width, page_height
```

```python
def extract_chunk_image(pdf_path, page_num, bbox=None, highlight=True, padding=10):
    """
    Dynamically extract and crop a specific chunk from PDF.
    
    Args:
        pdf_path: Path to PDF
        page_num: Page number (0-indexed)
        bbox: [x0, y0, x1, y1] in NORMALIZED coordinates (0-1 range) or 
        None for full page
        highlight: Add red border around chunk
        padding: Extra pixels around bbox (default 10)
    
    Returns:
        PNG image bytes or None
    """
    
    # Get cached page
    img, page_width, page_height = get_pdf_page_cached(str(pdf_path), page_num)
    
    if img is None:
        return None
    
    # If no bbox, return full page
    if not bbox or len(bbox) != 4:
        img_bytes = io.BytesIO()
        img.save(img_bytes, format='PNG')
        img_bytes.seek(0)
        return img_bytes.getvalue()
    
    # Extract normalized bbox coordinates (0-1 range)
    norm_x0, norm_y0, norm_x1, norm_y1 = bbox
    
    # Convert normalized coordinates to PDF points
    pdf_x0 = norm_x0 * page_width
    pdf_y0 = norm_y0 * page_height
    pdf_x1 = norm_x1 * page_width
    pdf_y1 = norm_y1 * page_height
    
    # Scale PDF points to image pixels
    scale_x = img.width / page_width
    scale_y = img.height / page_height
    
    # Apply scaling and padding
    crop_x0 = max(0, int(pdf_x0 * scale_x) - padding)
    crop_y0 = max(0, int(pdf_y0 * scale_y) - padding)
    crop_x1 = min(img.width, int(pdf_x1 * scale_x) + padding)
    crop_y1 = min(img.height, int(pdf_y1 * scale_y) + padding)
    
    # Crop to chunk region
    chunk_img = img.crop((crop_x0, crop_y0, crop_x1, crop_y1))
    
    # Add red border highlight
    if highlight:
        draw = ImageDraw.Draw(chunk_img)
        draw.rectangle(
            [padding, padding, 
             chunk_img.width - padding - 1, 
             chunk_img.height - padding - 1],
            outline="red",
            width=3
        )
    
    # Convert to PNG bytes
    img_bytes = io.BytesIO()
    chunk_img.save(img_bytes, format='PNG')
    img_bytes.seek(0)
    return img_bytes.getvalue()
```
