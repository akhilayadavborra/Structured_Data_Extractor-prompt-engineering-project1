# Strict Schema Data Extractor

An LLM-powered information extraction project that converts unstructured internship descriptions into structured, validated JSON using **Google Gemini API, Prompt Engineering, and Pydantic**.

## Overview

Internship descriptions often contain important information in paragraphs of unstructured text. Manually extracting details can be time-consuming and inconsistent.

This project uses an LLM to identify relevant information from job descriptions and return it in a predefined JSON structure. Pydantic validates the generated output, while an automated evaluation pipeline measures extraction performance across multiple test cases.

## Features

- **Structured Data Extraction:** Extracts internship information from unstructured text.
- **Schema Definition:** Uses Pydantic to define the expected output structure.
- **Few-Shot Prompting:** Provides examples to guide the model's responses.
- **JSON Output:** Requests structured JSON responses from Gemini.
- **Data Validation:** Validates generated JSON using Pydantic.
- **Automated Testing:** Evaluates the extractor using 20 test cases.
- **Ground-Truth Evaluation:** Compares extracted fields against manually defined expected values.
- **Prompt Optimization:** Compares two prompt versions (V1 and V2).
- **Hallucination Testing:** Checks whether the model invents information that is absent from the source.
- **Prompt Injection Testing:** Tests whether instructions embedded in the source text can manipulate extraction results.

## Technology Stack

- Python
- Google Gemini API (`google-genai`)
- Pydantic
- Pandas
- Google Colab

## Extracted Information

The extractor identifies the following fields:

| Field | Description |
|---|---|
| `company_name` | Company offering the internship |
| `job_role` | Internship position |
| `eligible_graduation_years` | Eligible graduation years |
| `required_skills` | Required technical skills |
| `location` | Internship location |
| `stipend` | Internship stipend |
| `application_deadline` | Application deadline |

Missing individual values are represented as `null`, while missing list values are represented as empty lists.

## Project Workflow

1. Install the required Python libraries.
2. Connect to the Gemini API.
3. Define the expected output schema using Pydantic.
4. Prepare unstructured internship descriptions.
5. Design a system prompt with extraction rules and few-shot examples.
6. Generate structured JSON using Gemini.
7. Validate the generated response using Pydantic.
8. Run multiple test cases.
9. Compare model outputs against manually prepared ground-truth data.
10. Evaluate field-level accuracy and potential hallucinations.
11. Optimize the prompt and compare V1 against V2.

## Setup and Execution

This project is implemented in Google Colab.

### 1. Install dependencies

```python
!pip install -q google-genai pydantic pandas
```

### 2. Configure Gemini API

Create an API key through [Google AI Studio](https://aistudio.google.com/apikey).

In Google Colab:

1. Open the Secrets panel.
2. Add a secret named `GEMINI_API_KEY`.
3. Store your API key as its value.
4. Enable notebook access to the secret.

Never upload your API key to GitHub.

### 3. Initialize the Gemini client

```python
from google import genai
from google.colab import userdata

api_key = userdata.get("GEMINI_API_KEY")
client = genai.Client(api_key=api_key)
```

### 4. Run the notebook

Open `02_Structured_Data_Extractor.ipynb` in Google Colab and execute the cells sequentially.

The notebook includes schema creation, prompt engineering, extraction, validation, automated testing, evaluation, and prompt optimization.

## Evaluation

The project evaluates the extractor using 20 test cases.

The evaluation covers:

- Schema validation success rate
- Field-level extraction accuracy
- Incorrect or missing field values
- Potential hallucinations
- Prompt V1 versus Prompt V2 performance

**Note:** Schema validation and factual extraction accuracy are different measurements. A response can be valid JSON while still containing incorrect information. Ground-truth comparisons are used to assess extraction correctness.

## Prompt Optimization

Two prompt versions are evaluated:

- **V1:** Initial extraction prompt with instructions and few-shot examples.
- **V2:** Improved prompt with stricter extraction rules, missing-value handling, date normalization, and protection against instructions embedded in source text.

Both versions are evaluated against the same ground-truth test cases to compare performance.

## Key Learning Outcomes

Through this project, I explored:

- Prompt engineering fundamentals
- Few-shot prompting
- Structured LLM outputs
- JSON schema-based generation
- Pydantic data validation
- Automated evaluation of LLM outputs
- Hallucination detection
- Prompt injection awareness
- Iterative prompt optimization

## Cost and API Usage

The project uses the Google Gemini API through its available free-tier quota. API availability and usage limits are subject to Google's current policies.

No API key or billing credentials should be committed to this repository.

## Future Improvements

- Expand the test dataset with more diverse internship descriptions.
- Improve extraction accuracy for ambiguous information.
- Add more adversarial and edge-case tests.
- Explore automated prompt evaluation.
- Build a simple interface for uploading and extracting job descriptions.

---

**Project:** Strict Schema Data Extractor  
**Category:** Generative AI | LLMs | Prompt Engineering | Structured Outputs
