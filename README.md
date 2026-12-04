# AI Engineering Course Practicals (Complete Units 1 to 5)

Complete, hands-on Jupyter Notebook project generated from the Fireblaze AI School **AI Engineering Course** HTML curriculum notes across **all 5 Units (30 executable `.ipynb` notebooks)**. Standardized on **100% free and open-source libraries** plus **Groq Cloud Free Tier** (`https://api.groq.com/openai/v1`, model `openai/gpt-oss-20b`).

## Complete Project Structure
```text
AI_Engineering_Course_Practicals/
├── README.md
├── requirements.txt
├── .env.example
├── Unit_01_AI_Engineering_Foundations/
│   ├── Topic_01_Large_Language_Model_Fundamentals.ipynb
│   ├── Topic_02_Prompt_Engineering.ipynb
│   ├── Topic_03_Structured_Outputs_and_Data_Validation.ipynb
│   ├── Topic_04_Tool_and_Function_Calling.ipynb
│   └── Topic_05_Building_AI_Applications_with_Python.ipynb
├── Unit_02_AI_Assisted_Development_Tools/
│   ├── Topic_01_AI_Coding_Assistant_Landscape.ipynb
│   ├── Topic_02_Effective_AI_Assisted_Development_Workflows.ipynb
│   ├── Topic_03_Spec_Driven_Development.ipynb
│   ├── Topic_04_AI_for_Refactoring_Testing_Review_and_Documentation.ipynb
│   └── Topic_05_Rolling_Out_AI_Tools_in_a_Team.ipynb
├── Unit_03_RAG_and_Vector_Databases/
│   ├── Topic_01_Introduction_to_Retrieval_Augmented_Generation_RAG.ipynb
│   ├── Topic_02_Document_Ingestion_and_Chunking.ipynb
│   ├── Topic_03_Embeddings_and_Vector_Databases.ipynb
│   ├── Topic_04_Retrieval_Quality_and_Optimization.ipynb
│   ├── Topic_05_RAG_Frameworks.ipynb
│   ├── Topic_06_Enterprise_RAG_Applications.ipynb
│   └── Topic_07_RAG_Evaluation_Fundamentals.ipynb
├── Unit_04_AI_Agents_MCP_and_Multi_Agent_Orchestration/
│   ├── Topic_01_Fundamentals_of_AI_Agents.ipynb
│   ├── Topic_02_Agent_Workflows_with_LangChain_and_LangGraph.ipynb
│   ├── Topic_03_Model_Context_Protocol_MCP.ipynb
│   ├── Topic_04_Multi_Agent_Systems_and_Orchestration.ipynb
│   ├── Topic_05_Agentic_Software_Development_Lifecycle_SDLC.ipynb
│   └── Topic_06_Reliability_and_Human_in_the_Loop_Systems.ipynb
└── Unit_05_AI_Engineering_Hands_on_Labs_and_Projects/
    ├── Topic_01_LLM_and_Prompt_Engineering_Practical.ipynb
    ├── Topic_02_Structured_Outputs_and_Function_Calling_Lab.ipynb
    ├── Topic_03_AI_Assisted_Application_Development.ipynb
    ├── Topic_04_RAG_Application_Development_Lab.ipynb
    ├── Topic_05_Advanced_RAG_Implementation.ipynb
    ├── Topic_06_AI_Agent_and_Multi_Agent_Development_Lab.ipynb
    └── Topic_07_MCP_Integration_and_Final_Mini_Project.ipynb
```

## Setup Instructions (Windows PowerShell)
1. **Python Version:** Python 3.11+ is recommended.
2. **Create & Activate Virtual Environment:**
   ```powershell
   python -m venv course_env
   .\course_env\Scripts\Activate.ps1
   ```
3. **Install Dependencies & Jupyter:**
   ```powershell
   python -m pip install --upgrade pip
   python -m pip install -r requirements.txt
   python -m pip install jupyter ipykernel
   ```
4. **Configure Environment Variables:**
   Copy `.env.example` to `.env` and set your free-tier `GROQ_API_KEY`:
   ```powershell
   Copy-Item .env.example .env
   $env:GROQ_API_KEY="your_groq_api_key_here"
   $env:GROQ_BASE_URL="https://api.groq.com/openai/v1"
   $env:GROQ_MODEL="openai/gpt-oss-20b"
   ```
5. **Launch Jupyter Notebook:**
   ```powershell
   jupyter notebook
   ```

## Required External Services & Free Stack Notes
- **Groq Cloud Free Tier:** Used for live LLM inference (`GROQ_API_KEY` + `https://api.groq.com/openai/v1`). Every notebook includes verified offline/local execution paths so all 30 notebooks run cleanly even before configuring a live API key.
- **Local Vector Embeddings & Storage:** Uses deterministic L2-normalized local embeddings (`blake2b`) and `ChromaDB` (`chromadb>=0.5.0`) so zero paid embedding APIs are needed.
- **Public No-Key REST APIs:** Uses Open-Meteo (`api.open-meteo.com`) and Frankfurter (`api.frankfurter.app`) with offline fallbacks.

## Troubleshooting
- **Missing `GROQ_API_KEY`:** Notebooks safely run offline demonstrations when `GROQ_API_KEY` is unset; set `$env:GROQ_API_KEY` in PowerShell or `.env` to run live Groq requests.
- **Jupyter Kernel Not Listed:** Activate `course_env` and run `python -m ipykernel install --user --name=course_env`.
