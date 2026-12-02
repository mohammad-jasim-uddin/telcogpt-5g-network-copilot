# TelcoGPT – 5G Network Operations Copilot

TelcoGPT is a portfolio-ready AI project for telecom network operations.  
It uses Hugging Face embeddings, FAISS vector search, LangChain, and Streamlit to answer LTE/5G troubleshooting questions from telecom documents.

This project connects directly with:

- MSc in Mobile & Personal Communications
- BSc in Computer Science & Engineering
- Generative AI / Hugging Face skills
- Telecom / Network Operations domain knowledge
- AI Engineer, GenAI Engineer, Data/AI and MLOps job applications

## Features

- Telecom-focused RAG assistant
- Hugging Face sentence-transformer embeddings
- FAISS vector database
- Streamlit chatbot interface
- Source-grounded answers
- Supports `.txt` and `.pdf` files
- Includes sample LTE/5G knowledge base
- Local fallback LLM mode
- Hugging Face endpoint mode
- Clean GitHub-ready structure

# TelcoGPT – 5G Network Operations Copilot
TelcoGPT is a Hugging Face-powered RAG chatbot for telecom network operations. It helps engineers search telecom documents, explain alarms, troubleshoot LTE/5G issues, and generate incident support responses.

## Features
- Upload telecom knowledge documents
- Hugging Face sentence embeddings
- FAISS semantic search
- Mistral-based answer generation
- Streamlit chatbot interface
- Source-based answers

## Skills Demonstrated
- Generative AI
- Hugging Face
- RAG
- LangChain
- FAISS Vector Database
- Telecom Domain Knowledge
- Prompt Engineering
- Python Application Development



## Architecture

```text
Telecom Documents
        |
        v
Document Loader
        |
        v
Text Chunking
        |
        v
Hugging Face Embeddings
        |
        v
FAISS Vector Database
        |
        v
Retriever
        |
        v
LLM Answer Generator
        |
        v
Streamlit Chatbot
```

## Folder Structure

```text
telcogpt-5g-network-copilot/
│
├── app.py
├── ingest.py
├── rag_pipeline.py
├── config.py
├── requirements.txt
├── README.md
├── .env.example
│
├── data/
│   └── sample_telecom_knowledge.txt
│
├── vectorstore/
├── screenshots/
├── src/
│   ├── document_loader.py
│   ├── prompts.py
│   └── utils.py
│
└── tests/
    └── test_project_structure.py
```

## Installation

```bash
cd telcogpt-5g-network-copilot

python -m venv venv
```

Activate virtual environment:

Windows:
```bash
venv\Scripts\activate
```

Mac/Linux:
```bash
source venv/bin/activate
```

Install dependencies:
```bash
pip install -r requirements.txt
```

## Environment Setup

Copy `.env.example` to `.env`.

Windows:
```bash
copy .env.example .env
```
Mac/Linux:
```bash
cp .env.example .env
```

Default mode is local:
```env
TELCOGPT_LLM_MODE=local
```
For Hugging Face endpoint mode:
```env
TELCOGPT_LLM_MODE=endpoint
HUGGINGFACEHUB_API_TOKEN=your_token_here
```

## Build Vector Database

```bash
python ingest.py
```

## Run the App
```bash
streamlit run app.py
```

## Example Questions
```text
What causes RRC connection failure?
How do I troubleshoot high packet loss in an LTE site?
What is the eNodeB reset procedure?
Why does handover failure happen?
Generate an incident summary for a 5G site outage.
```

## Add Your Own Telecom Documents

Put your telecom `.txt` or `.pdf` files inside the `data/` folder, then rebuild the vector database:

```bash
python ingest.py
```




## Syetem Architecture
I designed TelcoGPT using a modular Retrieval-Augmented Generation architecture consisting of two main pipelines: document ingestion and query inference.
During ingestion, telecom documents are loaded, divided into overlapping chunks and converted into 384-dimensional embeddings using a Hugging Face sentence-transformer model. These embeddings are stored in a FAISS vector database.
During inference, a network engineer submits a question through Streamlit. The system retrieves the four most relevant document chunks using semantic similarity search. LangChain combines the retrieved context, user question and telecom-specific prompt before passing them to a Hugging Face language model.
The application supports local and hosted model configurations and displays generated answers alongside retrieved source documents.
The architecture separates presentation, configuration, document processing, vector storage and AI inference, making the application easier to maintain, test and extend.

## Portfolio CV Description

**TelcoGPT – 5G Network Operations Copilot**  
Built a Hugging Face-powered Retrieval-Augmented Generation chatbot for telecom network operations. The system uses sentence-transformer embeddings, FAISS vector search, LangChain, and an LLM pipeline to answer LTE/5G troubleshooting questions from technical documents. Demonstrated practical skills in Generative AI, Hugging Face, RAG, vector databases, prompt engineering, Python, Streamlit, and telecom domain problem-solving.


## LinkedIn Post

Introducing TelcoGPT – 5G Network Operations Copilot

I'm excited to share my AI engineering portfolio TelcoGPT – a 5G Network Operations Copilot using Hugging Face, LangChain, FAISS, and Streamlit.

The project helps telecom engineers:
- Explain LTE/5G alarms
- Troubleshoot RRC connection failures
- Analyse packet loss issues
- Search telecom documents using RAG
- Generate incident support answers

This project combines my MSc in Mobile & Personal Communications with modern Generative AI engineering.

#Tech Stack:
Python | Hugging Face | LangChain | FAISS | Streamlit | RAG | LLMs

#GenerativeAI #HuggingFace #Telecom #RAG #LangChain #AIEngineer #MLOps

🔗 GitHub Repository: \[https://github.com/mohammad-jasim-uddin/telcogpt-5g-network-copilot\]

I would welcome feedback, suggestions and collaboration from AI engineers, data scientists and telecommunications professionals.

If you find this project useful, please consider giving it a ⭐ on GitHub.

**Notes**

The first run may take time because Hugging Face models are downloaded locally.
For low-resource computers, endpoint mode is recommended.

</> Bash
git clone https://github.com/mohammad-jasim-uddin/telcogpt-5g-network-copilot.git
cd telcogpt-5g-network-copilot
pip install -r requirements.txt
python ingest.py
streamlit run app.py

**Support the project**
If TelcoGPT is useful to you, consider giving the repository a ⭐.

****To Improve Next:** **
- Upload PDF from Streamlit UI
- Alarm log analyser
- Severity classifier
- LangGraph multi-agent workflow
- Incident report PDF export
- Login system
- Docker deployment
- GitHub Actions testing
- Hugging Face Spaces deployment

# TelcoGPT – 5G Network Operations Copilot

TelcoGPT is a portfolio-ready AI project for telecom network operations.  
It uses Hugging Face embeddings, FAISS vector search, LangChain, and Streamlit to answer LTE/5G troubleshooting questions from telecom documents.

## Why This Project Is Strong

This project connects directly with:

- MSc in Mobile & Personal Communications
- BSc in Computer Science & Engineering
- Generative AI / Hugging Face skills
- Telecom / Network Operations domain knowledge
- AI Engineer, GenAI Engineer, Data/AI and MLOps job applications

## Features

- Telecom-focused RAG assistant
- Hugging Face sentence-transformer embeddings
- FAISS vector database
- Streamlit chatbot interface
- Source-grounded answers
- Supports `.txt` and `.pdf` files
- Includes sample LTE/5G knowledge base
- Local fallback LLM mode
- Hugging Face endpoint mode
- Clean GitHub-ready structure

## Architecture and diagram in the docs folder

- System Architecture 
- Software-diagram 
- architecture_diagram 

## Architecture

```text
Telecom Documents
        |
        v
Document Loader
        |
        v
Text Chunking
        |
        v
Hugging Face Embeddings
        |
        v
FAISS Vector Database
        |
        v
Retriever
        |
        v
LLM Answer Generator
        |
        v
Streamlit Chatbot
```

## Folder Structure

```text
telcogpt-5g-network-copilot/
│
├── app.py
├── ingest.py
├── rag_pipeline.py
├── config.py
├── requirements.txt
├── README.md
├── .env.example
│
├── data/
│   └── sample_telecom_knowledge.txt
│
├── vectorstore/
├── screenshots/
├── src/
│   ├── document_loader.py
│   ├── prompts.py
│   └── utils.py
│
└── tests/
    └── test_project_structure.py
```

## Installation process 

```bash
cd telcogpt-5g-network-copilot

python --version
Install Python 3.11:
winget install --id Python.Python.3.11 -e

# python -m venv .venv
py -3.11 -m venv .venv
```
Activate virtual environment:

Windows:

```bash
.venv\Scripts\activate
```

Mac/Linux:
```bash
source venv/bin/activate
```

Install dependencies:
python.exe -m pip install --upgrade pip

```bash
pip install -r requirements.txt
```

## Environment Setup

Copy `.env.example` to `.env`.

Windows:
```bash
copy .env.example .env
```

Mac/Linux:
```bash
cp .env.example .env
```

Default mode is local:
```env
TELCOGPT_LLM_MODE=local
```

For Hugging Face endpoint mode:
```env
TELCOGPT_LLM_MODE=endpoint
HUGGINGFACEHUB_API_TOKEN=your_token_here
```

## Build Vector Database

## dependencies are defined in pyproject.toml, run:
python -m pip install -e .

```bash
python ingest.py
```

## Run the App

```bash
streamlit run app.py
```
## Install the missing packages
python -m pip install langchain-text-splitters
python -m pip install langchain-huggingface sentence-transformers
python -m pip show langchain
python -m pip install langchain-classic
python -m pip install "transformers>=4.41,<5"
python -c "import transformers; print(transformers.__version__)"
python -m pip check


## Example Questions

```text
What causes RRC connection failure?
How do I troubleshoot high packet loss in an LTE site?
What is the eNodeB reset procedure?
Why does handover failure happen?
Generate an incident summary for a 5G site outage.
```

## Add Your Own Telecom Documents

Put your telecom `.txt` or `.pdf` files inside the `data/` folder, then rebuild the vector database:

```bash
python ingest.py
```
## Portfolio CV Description

**TelcoGPT – 5G Network Operations Copilot**  
Built a Hugging Face-powered Retrieval-Augmented Generation chatbot for telecom network operations. The system uses sentence-transformer embeddings, FAISS vector search, LangChain, and an LLM pipeline to answer LTE/5G troubleshooting questions from technical documents. Demonstrated practical skills in Generative AI, Hugging Face, RAG, vector databases, prompt engineering, Python, Streamlit, and telecom domain problem-solving.

## LinkedIn Post

🚀 Introducing TelcoGPT – 5G Network Operations Copilot

I'm excited to share my AI engineering portfolio project, combining telecommunications expertise with Generative AI, Machine Learning and Agentic AI.

The project explores how artificial intelligence can support modern telecommunications network operations.

Key capabilities:

🔹 Retrieval-Augmented Generation (RAG)
🔹 5G network KPI analysis
🔹 Machine learning-based fault classification
🔹 Network anomaly detection
🔹 Explainable AI using SHAP
🔹 Multi-agent incident management
🔹 Interactive Streamlit dashboards

Technology stack: Python, LangChain, LangGraph, FAISS, Scikit-learn, XGBoost and Streamlit.

This project demonstrates my interest in applying AI to real-world telecommunications and network operations challenges.

🔗 GitHub Repository: \[https://github.com/mohammad-jasim-uddin/telcogpt-5g-network-copilot\]

I would welcome feedback, suggestions and collaboration from AI engineers, data scientists and telecommunications professionals.

If you find this project useful, please consider giving it a ⭐ on GitHub.

#ArtificialIntelligence #MachineLearning #GenerativeAI #AgenticAI #Telecommunications #5G #Python #DataScience #OpenSource #GitHub


## Notes

The first run may take time because Hugging Face models are downloaded locally.
For low-resource computers, endpoint mode is recommended.


## ⭐ Support This Project

If you find this project useful, please consider
giving it a star on GitHub.

Your support helps others discover this project
and encourages further development.

Contributions, feedback and suggestions are welcome!