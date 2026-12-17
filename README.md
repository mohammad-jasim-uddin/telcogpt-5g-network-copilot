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

##Add professional badges

![Python](https://img.shields.io/badge/Python-3.11-blue)
![LangChain](https://img.shields.io/badge/LangChain-RAG-green)
![Hugging Face](https://img.shields.io/badge/HuggingFace-Transformers-yellow)
![FAISS](https://img.shields.io/badge/VectorDB-FAISS-blue)
![Streamlit](https://img.shields.io/badge/UI-Streamlit-red)
![License](https://img.shields.io/badge/License-MIT-green)

Project overview:
An AI-powered network operations assistant designed to support LTE and 5G troubleshooting through retrieval-augmented generation.

## System Architecture

![TelcoGPT Architecture](docs/architecture.svg)

**Software module architecture
**
![TelcoGPT Architecture](docs/software-diagram.png)

## Architecture and diagram in the docs folder

- System Architecture 
- Software-diagram 
- architecture_diagram 

##Future enterprise architecture
![TelcoGPT Architecture](docs/architecture_diagram.png)

## Skills Demonstrated
- Generative AI
- Hugging Face
- RAG
- LangChain
- FAISS Vector Database
- Telecom Domain Knowledge
- Prompt Engineering
- Python Application Development


## Syetem Architecture
I designed TelcoGPT using a modular Retrieval-Augmented Generation architecture consisting of two main pipelines: document ingestion and query inference.
During ingestion, telecom documents are loaded, divided into overlapping chunks and converted into 384-dimensional embeddings using a Hugging Face sentence-transformer model. These embeddings are stored in a FAISS vector database.
During inference, a network engineer submits a question through Streamlit. The system retrieves the four most relevant document chunks using semantic similarity search. LangChain combines the retrieved context, user question and telecom-specific prompt before passing them to a Hugging Face language model.
The application supports local and hosted model configurations and displays generated answers alongside retrieved source documents.
The architecture separates presentation, configuration, document processing, vector storage and AI inference, making the application easier to maintain, test and extend.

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
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── data/
│   ├── documents/
│   ├── sample_alarms/
│   └── sample_kpis/
│
├── docs/
│   ├── architecture.svg
│   ├── architecture.md
│   ├── user_guide.md
│   └── PORTFOLIO.md
│
├── screenshots/
│   ├── dashboard.png
│   ├── rag_chatbot.png
│   ├── fault_analysis.png
│   └── incident_commander.png
│
├── src/
│   ├── rag/
│   ├── agents/
│   ├── ml/
│   ├── analytics/
│   ├── api/
│   └── utils/
│
├── tests/
│   ├── test_rag.py
│   ├── test_ingestion.py
│   ├── test_ml.py
│   └── test_agents.py
│
├── notebooks/
├── vectorstore/
│   └── .gitkeep
│
├── app.py
├── ingest.py
├── config.py
├── requirements.txt
├── pyproject.toml
├── Dockerfile
├── docker-compose.yml
├── .env.example
├── .gitignore
├── LICENSE
├── CHANGELOG.md
├── CONTRIBUTING.md
└── README.md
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

## Install the missing packages
python -m pip install langchain-text-splitters
python -m pip install langchain-huggingface sentence-transformers
python -m pip show langchain
python -m pip install langchain-classic
python -m pip install "transformers>=4.41,<5"
python -c "import transformers; print(transformers.__version__)"
python -m pip check

## Live Demo button to GitHub

#(https://telcogpt-5g-network-copilot-rstm3tca7kyaxqb6fpekne.streamlit.app/)

[![Live Demo](https://img.shields.io/badge/Streamlit-Live_Demo-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://telcogpt-5g-network-copilot-hvp2zxwt8wpg4pykrm7wdf.streamlit.app/)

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

 # MIT License
 [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
