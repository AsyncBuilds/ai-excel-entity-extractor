---
title: AI Excel Entity Extractor
emoji: 🔍
colorFrom: blue
colorTo: indigo
sdk: streamlit
sdk_version: 1.45.0
app_file: app.py
pinned: false
license: mit
---

# 🔍 AI Excel Entity Extractor

An AI-powered Streamlit app that extracts structured entities (names, emails, dates, companies, and more) from any Excel spreadsheet. No training data or labeling required.

Built with [GLiNER2](https://github.com/fastino-ai/GLiNER2), a state-of-the-art Named Entity Recognition model that works out of the box on any domain.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue?logo=python)
![Streamlit](https://img.shields.io/badge/Streamlit-1.45%2B-ff4b4b?logo=streamlit)
![License](https://img.shields.io/badge/License-MIT-green)
![HuggingFace](https://img.shields.io/badge/🤗%20HuggingFace-Spaces-yellow)

---

## ✨ Features

- **Zero-shot extraction** - no model fine-tuning or labeled data needed
- **30+ predefined entity types** across personal, professional, and business domains
- **Custom entities** - define your own fields like `Case Number`, `Part ID`, or any domain-specific term
- **Preview extracted** fields before downloading
- **One-click download** of the enriched Excel file with extracted columns appended

---

## 🚀 How It Works
1. **Prepare** an Excel (`.xlsx`) file containing a column of free-form text
![Input Excel](./screenshots/input.png)

2. **Upload** the Excel file in UI
![Upload Excel](./screenshots/upload.png)

3. **Configure** which entities to extract. 
Choose a source field from the Excel, and pick the required fields to extract
![Configure Required Fields](./screenshots/configure-fields.png)

4. **Extract** - the AI reads every row and writes results into new columns
![View Extracted Results](./screenshots/preview-results.png)

5. **Download** the enriched file
![Output Excel](./screenshots/output.png)

---

## 🏷️ Supported Entity Types

| Category | Fields |
|---|---|
| **Personal** | Person Name, Email Address, Phone Number, Street Address, City, Country, Date of Birth |
| **Professional** | Company Name, Department, Job Title, Office Location, Employee ID, Skills, University |
| **Business** | Counterparty, Contract Value, Effective Date, Jurisdiction, Governing Law, Invoice Number, Product Name, Project Name |
| **Custom** | Any entity you define - unlimited |

---

## 🛠️ Local Development

### Prerequisites

- Python 3.10+
- pip

### Installation

```bash
git clone https://github.com/AsyncBuilds/ai-excel-entity-extractor
cd ai-excel-entity-extractor
pip install -r requirements.txt
```

### Run

```bash
streamlit run app.py
```

### Requirements

```
streamlit
pandas
openpyxl
gliner2
```

---

## 🤗 Deploying to Hugging Face Spaces

This repo is configured for direct deployment to Hugging Face Spaces using the Streamlit SDK.

1. Create a new Space at [huggingface.co/spaces](https://huggingface.co/spaces)
2. Select **Docker** -> **Streamlit** as the SDK
3. Push this repository - the Space will build and launch automatically

The YAML front matter at the top of this README is read by Hugging Face to configure the Space metadata automatically.

---

## 🧠 Model

This app uses **[GLiNER2 Base v1](https://huggingface.co/fastino/gliner2-base-v1)** by [Fastino AI](https://github.com/fastino-ai/GLiNER2).

GLiNER2 is a generalist NER model based on a bidirectional transformer encoder. It accepts arbitrary entity labels at inference time, making it ideal for zero-shot extraction across diverse domains without any retraining.

The model is cached after the first load so subsequent extractions are fast.

---

## 📁 Project Structure

```
├── src       
├   ├── app.py          # Main Streamlit application
├── .streamlit       
├   ├── config.toml     # HuggingFace config
├── README.md
├── Dockerfile          # HuggingFace Dockerfile
└── requirements.txt    # Python dependencies
```

---

## 📄 License

This project is licensed under the [MIT License](LICENSE).

---

## 🙏 Acknowledgements

- [GLiNER2](https://github.com/fastino-ai/GLiNER2) by Fastino AI for the NER model
- [Streamlit](https://streamlit.io) for the app framework
- [Hugging Face](https://huggingface.co) for model hosting and Spaces