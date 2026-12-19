 
# AI-Driven PDF PII Redaction System

**Author:** Esrom Ghebreweldi  
**Date:** December 13, 2025

---

##  Project Overview

This project implements an automated, end-to-end pipeline for detecting and redacting Personally Identifiable Information (PII) from PDF documents. It utilizes a **hybrid detection strategy** designed to achieve high recall and precision across both digital and scanned documents.

### Key Features

- **Hybrid Detection:** Combines **Regex** (for rigid patterns such as emails, SSNs, and phone numbers) with a **Fine-Tuned DistilBERT NER Model** (for contextual entities such as names and addresses).
- **OCR Support:** Integrates **Tesseract OCR** to handle scanned (image-based) PDF documents.
- **Secure Redaction:** Uses **Text Replacement** to regenerate PDFs, aiming to permanently remove detected sensitive data rather than simply hiding it visually.
- **Interactive UI:** Includes a **Streamlit Web Interface** for easy drag-and-drop testing.
- **Model Evaluation:** Provides performance metrics, training loss curves, and confusion matrices.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| Python | Core programming language |
| DistilBERT | Named Entity Recognition (NER) |
| Regex | Pattern-based PII detection |
| Tesseract OCR | Scanned document text extraction |
| Streamlit | Interactive web application |
| AI4Privacy | Model training and evaluation dataset |

---

## 📂 Repository Structure

```text
PDF_PII_Redaction_System/
│
├── README.md                   # Project documentation
├── requirements.txt            # Python dependencies
│
├── data/
│   ├── pdf/                    # Input PDF documents
│   ├── pdf_redacted/           # Redacted PDF documents
│   └── processed/              # Tokenized dataset
│
├── models/
│   └── pii_ner/                # Saved DistilBERT model
│
├── plots/                      # Evaluation graphs
│
└── src/
    ├── app.py                  # Streamlit web application
    ├── prepare_dataset.py      # Tokenizes AI4Privacy dataset
    ├── train_ner.py            # Fine-tunes DistilBERT
    ├── evaluate_and_plot.py    # Confusion matrix and loss curve
    ├── redactor.py             # Hybrid PII detection logic
    ├── pdf_utils.py            # PDF extraction and OCR logic
    └── tokenization.py         # Label alignment utilities
```

---

## ⚙️ Installation & Setup

### 1. Install Python Dependencies

Run the following command from the project root directory to install the required libraries:

```bash
pip install -r requirements.txt
```

### 2. Install Tesseract OCR

Tesseract OCR must be installed on your system to process scanned PDF documents.

**macOS:**

```bash
brew install tesseract
```

**Ubuntu / Debian:**

```bash
sudo apt update
sudo apt install tesseract-ocr
```

Verify the installation:

```bash
tesseract --version
```

---

## 🚀 Usage Instructions

### Phase 1: Model Training

Before running the redaction system, prepare the dataset and train the Named Entity Recognition (NER) model.

#### Step 1: Prepare the Dataset

Downloads the AI4Privacy PII Masking dataset, filters English-language samples, and aligns BIO tags.

```bash
python src/prepare_dataset.py
```

#### Step 2: Train the Model

Fine-tunes the DistilBERT model for 4 epochs and saves the trained model artifacts to `models/pii_ner/`.

```bash
python src/train_ner.py
```

> **Note:** Training may take approximately 5–10 minutes or longer, depending on the available hardware (CPU vs. GPU).

### Phase 2: Model Evaluation

Generate performance metrics, a training loss curve, and a confusion matrix.

```bash
python src/evaluate_and_plot.py
```

The generated evaluation graphs are saved in the `plots/` directory.

### Phase 3: Running the Application

The easiest way to demonstrate the project is through the Streamlit web interface.

#### Step 1: Navigate to the Source Directory

```bash
cd src
```

#### Step 2: Launch the Application

```bash
streamlit run app.py
```

#### Step 3: Access the Web Interface

Open your browser and navigate to:

[http://localhost:8501](http://localhost:8501)

Upload a PDF document using the drag-and-drop interface to test the PII redaction system.

---

## 🔄 System Workflow

```mermaid
flowchart TD
    A[Upload PDF Document] --> B{PDF Type}
    B -->|Digital PDF| C[Text Extraction]
    B -->|Scanned PDF| D[Tesseract OCR]
    C --> E[Extracted Text]
    D --> E
    E --> F[Regex Detection]
    E --> G[DistilBERT NER Detection]
    F --> H[Combine Detected PII]
    G --> H
    H --> I[Redact Sensitive Information]
    I --> J[Generate Redacted PDF]
    J --> K[Download Redacted PDF]
```

---

## 📊 Performance Results

The model was evaluated on a held-out test set (20% split) of the AI4Privacy dataset.

| Metric | Score | Description |
|--------|------:|-------------|
| Precision | 78.91% | Measures the accuracy of positive PII predictions. |
| Recall | 84.52% | Measures how much of the actual PII was detected. |
| F1-Score | 81.62% | Measures the balance between precision and recall. |

Recall is particularly important for privacy-focused applications because undetected PII may expose sensitive information.

Detailed training loss curves and confusion matrices can be found in the [`plots/`](plots/) directory.

---

## ⚠️ Limitations

- **OCR Dependence:** Redaction quality for scanned documents depends heavily on image clarity. If Tesseract misreads a character (e.g., `5` as `S`), PII detection may fail.

- **Processing Speed:** Enabling OCR significantly increases processing time per page compared to native PDF text extraction.

- **GPU Recommendation:** Although the system runs on a CPU, a GPU is recommended for faster model training and batched inference.

- **Detection Accuracy:** The model may miss certain PII entities or incorrectly redact non-sensitive information.

- **Privacy Assurance:** Redacted documents should be manually reviewed before sharing, particularly in high-risk or regulated environments.

---

## 🔮 Future Improvements

- Improve PII detection accuracy through additional model fine-tuning.
- Extend support for multilingual PDF documents.
- Optimize OCR processing and inference speed.
- Expand support for additional PII categories.
- Preserve original PDF formatting and document layout.
- Implement additional verification for residual sensitive information.

---

## 📚 References

- [AI4Privacy](https://huggingface.co/ai4privacy)
- [DistilBERT](https://huggingface.co/distilbert/distilbert-base-uncased)
- [Hugging Face Transformers](https://huggingface.co/docs/transformers/)
- [Tesseract OCR](https://github.com/tesseract-ocr/tesseract)
- [Streamlit](https://streamlit.io/)
- [Python](https://www.python.org/)

---

## 👨‍💻 Author

**Esrom Ghebreweldi**

Project completed on December 13, 2025.

---

*AI-Driven PDF PII Redaction System — Combining NLP, Machine Learning, and OCR for automated document privacy protection.*

    
  
