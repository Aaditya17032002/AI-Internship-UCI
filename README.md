# AI-Internship-UCI

# AI Developer Intern Technical Assignment

**Total Time Allotted: 2 Hours**  
**This test contains 2 parts. Please read carefully.**

---

## Part 1: All Compulsory

### 1. Social Media Content Generator
**Question:**  
How would you design a system that takes a blog article and uses an LLM to create 5 platform-specific social media posts (Twitter, LinkedIn, Instagram captions, etc.)?

**Skills Tested:**  
- Output formatting  
- Multi-prompt workflows  
- Content adaptation

---

### 2. Website/POC Generator Flow
**Question:**  
You need to build a flow where a user gives a one-line business idea and the system generates a basic website scaffold using LLM + templating. Explain the architecture and where you'd use AI vs traditional code.

**Skills Tested:**  
- AI system design thinking  
- Architectural reasoning

---

### 3. HTML SEO Optimizer  
**Question:**  
The user will upload an HTML file, and the LLM should make it SEO-friendly by adding appropriate tags, meta descriptions, and other optimizations. The system should then return the SEO-optimized HTML file.

**Skills Tested:**  
- Prompt design  
- HTML parsing and modification  
- SEO optimization techniques  

---

## Part 2: PDF Compliance Analyzer (Compulsory)

### Task: PDF Compliance Analyzer

#### Objective:
Design and implement a document analyzer that validates uploaded PDF files against a set of predefined formatting and content rules.

#### Background:
Organizations often receive proposal documents in PDF format that must adhere to strict formatting guidelines. This task simulates an internal tool designed to verify these rules automatically.

#### Requirements:

##### A. File Format Validation:
- Uploaded file must be in `.pdf` format
- Reject any file that is not a valid PDF

##### B. Formatting Validation (OCR or metadata-based):
- Font Size must be exactly **12px**
- Font Family must be **Times New Roman**
- Margin on all sides must be **1 inch**
- Use PDF parsers (like `pdfplumber`, `PyMuPDF`, `pdfminer.six`) or OCR tools (`Tesseract`) depending on file type

##### C. Content Section Validation:
- Ensure the following sections exist and are within the allowed page limits:

| Section Name           | Max Pages |
|------------------------|-----------|
| Technical Requirements | 8 pages   |
| Budget                 | 4 pages   |
| Qualification          | 4 pages   |

- Detect sections using keywords or LLMs (optional)
- Count the number of pages each section spans
- Flag sections that exceed the limits

##### D. Output:
Generate a JSON or plain text report summarizing the validation results.

**Example Output:**
```json
{
  "format": {
    "file_type": "pass",
    "font_size": "fail",
    "font_family": "pass",
    "margin": "pass"
  },
  "content": {
    "technical_requirements_pages": 9,
    "technical_requirements": "fail",
    "budget_pages": 3,
    "budget": "pass",
    "qualification_pages": 4,
    "qualification": "pass"
  }
}
```

#### Constraints:
- Use **Python**
- **Recommended libraries**: `pdfminer.six`, `PyMuPDF (fitz)`, `pdfplumber`, `PyPDF2`, `pytesseract`
- **Optional**: Use an LLM (e.g., OpenAI, Cohere, or local models) for fuzzy section detection

---

### Bonus (Optional Enhancements)

- Minimal web interface using **Streamlit** or **FastAPI** for file upload
- Option to **download the compliance report**
- Highlight **violations on document pages** (annotated view)

---

## Submission Guidelines

### Code Requirements
- Provide **complete source code** with setup instructions
- Include a **sample PDF** with known formatting violations
- Add a **README** with:
  - Tool usage instructions  
  - Any assumptions made

### Submission Structure

#### Folder Naming and Structure

Create a main folder with your **full name**.

Inside it, include:

- `EDA/` → for Part 1  
- `Q1/`, `Q2/`, etc. → only for the selected question from Part 2  
- `PDFAnalyzer/` → for Part 3

#### Example:
```
Aditya/
├── EDA/
│   └── nyc_taxi_eda.ipynb
├── Q3/
│   └── website_skeleton_architecture.md
├── PDFAnalyzer/
│   ├── pdf_checker.py
│   ├── sample_invalid.pdf
│   └── README.md
└── README.md
```

---

## Git Submission Requirements

### Pull Request Creation
- **After completing your code**, create a **Pull Request (PR)** to submit your solution
- Ensure your PR includes all required files and follows the folder structure mentioned above
- Add a clear PR title and description summarizing your work

### Important Note on Git Knowledge
- **We expect candidates to have basic Git knowledge** and will **NOT provide support for Git-related issues**
- This includes but is not limited to: cloning repositories, creating branches, committing changes, pushing code, and creating pull requests
- If you encounter Git problems, please resolve them independently as this is considered a fundamental skill for the role

---

**Note:** If you face any issue during the test (excluding Git-related problems), please reach out to the coordinator immediately.
