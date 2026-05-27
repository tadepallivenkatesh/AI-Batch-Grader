# RAG-Based Augmented Grading System

An automated batch grading system that leverages Vision Language Models and Retrieval-Augmented Generation (RAG) to evaluate handwritten subjective answer sheets with customizable grading rubrics. Designed for execution in Google Colab environments.

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [System Architecture](#system-architecture)
- [Google Colab Setup](#google-colab-setup)
- [Configuration](#configuration)
- [Usage](#usage)
- [Output Format](#output-format)
- [Customization](#customization)
- [Limitations](#limitations)
- [License](#license)

## Overview

This application automates the grading of subjective examination answers by combining optical character recognition (OCR) capabilities of Vision LLMs with semantic search and retrieval techniques. The system processes scanned question papers, answer keys, and student answer sheets to produce detailed evaluation reports with constructive feedback.

The grading pipeline employs a RAG architecture where answer key content is chunked, embedded, and stored in a FAISS vector database. During evaluation, relevant answer segments are retrieved and used as context for the grading model, ensuring accurate and consistent assessment across all submissions.

## Features

- **Vision-Based Document Processing**: Transcribes both handwritten and printed documents using Meta's Llama 4 Maverick Vision model
- **Batch Processing**: Evaluates multiple student submissions in a single execution
- **Customizable Rubrics**: Supports user-defined grading criteria with weighted scoring
- **RAG-Powered Evaluation**: Implements FAISS vector database with text chunking for precise answer retrieval and comparison
- **Comprehensive Feedback**: Generates detailed feedback including strengths, areas for improvement, and rubric-wise breakdown
- **Export Functionality**: Produces Excel reports containing grading details and retrieval logs
- **Transparency Features**: Provides access to transcription outputs and retrieval logs for audit purposes

## System Architecture

```
+-------------------------------------------------------------------+
|                        INPUT DOCUMENTS                             |
+------------------+------------------+------------------------------+
| Question Paper   |   Answer Key     |  Student Sheets (Multiple)   |
|     (PDF)        |     (PDF)        |         (PDFs)               |
+--------+---------+--------+---------+-------------+----------------+
         |                  |                       |
         v                  v                       v
+-------------------------------------------------------------------+
|              VISION LLM (Llama 4 Maverick 17B)                     |
|                    OCR and Transcription                           |
+--------+---------+--------+---------+-------------+----------------+
         |                  |                       |
         v                  v                       v
+-------------------------------------------------------------------+
|                    STRUCTURED JSON PARSING                         |
|              (GPT-OSS-120B for Data Structuring)                   |
+--------+---------+--------+---------+-------------+----------------+
         |                  |                       |
         v                  v                       v
    Questions          +----------+            Student
       Data            | CHUNKING |            Answers
         |             |  FAISS   |                |
         |             | INDEXING |                |
         |             +----+-----+                |
         |                  |                      |
         |                  v                      |
         |         +----------------+              |
         |         | RAG RETRIEVER  |<-------------+
         |         | (Top-K Search) |
         |         +-------+--------+
         |                 |
         v                 v
+-------------------------------------------------------------------+
|                      GRADING ENGINE                                |
|         (Custom Rubrics + Retrieved Context + LLM)                 |
+----------------------------------+--------------------------------+
                                   |
                                   v
+-------------------------------------------------------------------+
|                           OUTPUT                                   |
+------------------+------------------+------------------------------+
|  Score Summary   | Detailed Report  |       Excel Export           |
|  (Per Student)   | (Per Question)   |    (With RAG Logs)           |
+------------------+------------------+------------------------------+
```

## Google Colab Setup

### Step 1: Open in Google Colab

Click the badge below or manually upload the notebook to Google Colab:

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Harshakrapa8006/RAG-based-Augmented-Grading-System/blob/main/final.ipynb)

### Step 2: Install Dependencies

Run the following cell at the beginning of your notebook:

```python
!pip install -q gradio langchain langchain-groq langchain-community faiss-cpu sentence-transformers pdf2image pandas openpyxl Pillow
!apt-get install -q poppler-utils
```

### Step 3: Configure API Key

Store your Groq API key in Google Colab's Secrets Manager:

1. Click the key icon in the left sidebar of Colab
2. Click "Add a new secret"
3. Set the name as `GROQ_API_KEY`
4. Paste your Groq API key as the value
5. Toggle the "Notebook access" switch to enable access

Alternatively, set the key directly in a code cell (not recommended for shared notebooks):

```python
import os
os.environ["GROQ_API_KEY"] = "your-groq-api-key-here"
```

### Step 4: Run the Application

Execute all cells in the notebook. The final cell will launch the Gradio interface:

```python
demo.launch(share=True, debug=True)
```

A public URL will be generated that can be accessed from any browser.

## Configuration

### Model Configuration

The following models are configured by default:

| Purpose | Model ID |
|---------|----------|
| Vision/OCR | `meta-llama/llama-4-maverick-17b-128e-instruct` |
| Grading/Parsing | `openai/gpt-oss-120b` |
| Embeddings | `all-MiniLM-L6-v2` |

### RAG Parameters

| Parameter | Default Value | Description |
|-----------|---------------|-------------|
| `chunk_size` | 300 | Number of words per chunk |
| `overlap` | 50 | Overlapping words between chunks |
| `top_k` | 3 | Number of chunks retrieved per query |

## Usage

### Grading Workflow

1. **Enter Exam Metadata**
   - Exam Name (e.g., "Final Examination 2024")
   - Subject Name (e.g., "Physics")

2. **Configure Grading Rubrics**
   
   Define evaluation criteria with weights summing to 100%:
   
   | Criterion | Weight (%) | Description |
   |-----------|------------|-------------|
   | Correctness | 60 | Accuracy of information and concepts |
   | Completeness | 25 | Coverage of all key points and steps |
   | Clarity | 15 | Organization and expression quality |

3. **Upload Documents**
   - Question Paper (single PDF)
   - Answer Key (single PDF)
   - Student Answer Sheets (multiple PDFs)

4. **Execute Grading**
   
   Click "Start Batch Grading" to begin processing.

5. **Review Results**
   - View class summary with aggregate statistics
   - Examine student-wise score breakdown
   - Access detailed question-wise feedback
   - Download comprehensive Excel report

### Downloading Results in Colab

The Excel report is saved to `/content/` directory. To download:

```python
from google.colab import files
files.download('/content/Grading_Results_ExamName_Subject_timestamp.xlsx')
```

Or access files through the file browser in the left sidebar.

## Output Format

### Excel Report Structure

| Sheet | Contents |
|-------|----------|
| Summary | Student names, total scores, percentages, rankings |
| Detailed Report | Question-wise breakdown with scores, feedback, and rubric analysis |
| RAG Retrieval Logs | Retrieved chunks and similarity scores for transparency |
| Metadata | Exam information, generation timestamp, and configuration details |

### Grading Response Schema

```json
{
  "score": 4,
  "feedback": "Demonstrates understanding of core concepts with minor omissions in the derivation steps.",
  "strengths": "Correct application of the fundamental formula with clear working.",
  "improvements": "Include intermediate steps and verify dimensional consistency.",
  "rubric_scores": {
    "Correctness": "35/60",
    "Completeness": "20/25",
    "Clarity": "12/15"
  }
}
```

## Customization

### Rubric Templates

**Science and Mathematics:**

| Criterion | Weight | Description |
|-----------|--------|-------------|
| Methodology | 40% | Correct problem-solving approach |
| Calculations | 35% | Accurate computations with proper steps |
| Final Answer | 15% | Correct result with appropriate units |
| Presentation | 10% | Clear working and organization |

**Essays and Humanities:**

| Criterion | Weight | Description |
|-----------|--------|-------------|
| Content | 50% | Quality and depth of arguments |
| Evidence | 25% | Use of supporting examples and citations |
| Structure | 15% | Logical flow and organization |
| Language | 10% | Grammar, syntax, and vocabulary |

### Modifying Models

To use different models, update the model IDs in the configuration section:

```python
VISION_MODEL_ID = "your-preferred-vision-model"
GRADING_MODEL_ID = "your-preferred-grading-model"
```

## Troubleshooting

### Common Issues in Google Colab

| Issue | Solution |
|-------|----------|
| API Key not found | Verify the secret is named exactly `GROQ_API_KEY` and notebook access is enabled |
| PDF conversion fails | Ensure poppler-utils is installed: `!apt-get install -q poppler-utils` |
| Memory errors | Reduce batch size or restart runtime with high-RAM option |
| Gradio link not working | Re-run the launch cell; ensure `share=True` is set |
| Session timeout | Colab sessions disconnect after idle period; re-run cells as needed |

### Runtime Recommendations

- Use GPU runtime for faster embedding generation: Runtime > Change runtime type > GPU
- Enable high-RAM runtime for large batches: Runtime > Change runtime type > High-RAM
- Keep the browser tab active to prevent session disconnection

## Limitations

- **Handwriting Recognition**: OCR accuracy is dependent on handwriting legibility and document quality
- **Document Quality**: Low-resolution scans or poor image quality may affect transcription accuracy
- **API Dependency**: Requires active Groq API access and sufficient quota
- **Processing Time**: Large batches with many pages may require significant processing time
- **Language Support**: Currently optimized for English language documents
- **Colab Session Limits**: Free Colab sessions have usage limits and may disconnect after extended periods

## Privacy Considerations

- Document processing occurs via API calls to Groq's infrastructure
- Uploaded files are stored temporarily in Colab's runtime environment
- Files are deleted when the runtime is disconnected
- Users should ensure compliance with applicable data protection regulations when processing student information

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## Acknowledgments

- [Groq](https://groq.com/) - LLM API infrastructure
- [LangChain](https://langchain.com/) - RAG framework
- [Gradio](https://gradio.app/) - Web interface framework
- [FAISS](https://github.com/facebookresearch/faiss) - Vector similarity search
- [Hugging Face](https://huggingface.co/) - Embedding models

## Support

For bug reports or feature requests, please open an issue on the [GitHub repository](https://github.com/Harshakrapa8006/RAG-based-Augmented-Grading-System).
