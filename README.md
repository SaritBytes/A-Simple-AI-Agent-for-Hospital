# Medical Triage AI Agent | LangGraph & Gemini 1.5 Flash

## 🏥 Project Overview
This project implements an intelligent **Medical Triage Agent** designed to automate patient intake and department routing. Built using **LangGraph**, the agent follows a state-driven workflow to collect symptoms, classify their severity, and provide immediate guidance.

## 🚀 Key Features
* **State-Driven Orchestration:** Utilizes `StateGraph` to manage transitions between symptom collection, LLM classification, and departmental routing.
* **Intelligent Triage:** Leverages **Gemini 1.5 Flash** to categorize patient inputs into "General," "Emergency," or "Mental Health" based on clinical severity.
* **Conditional Logic:** Implemented a custom **Symptom Router** to ensure high-risk cases (e.g., accidents or chest pain) are immediately flagged for emergency care.
* **Interactive Interface:** Designed a human-in-the-loop node to accept real-time symptom data and provide context-aware responses.

## 🛠️ Technical Stack
* **Framework:** LangGraph (for agentic workflows)
* **LLM:** Google Gemini 1.5 Flash (via `langchain-google-genai`)
* **Tools:** Python, LangChain, Google Colab

## 📊 Workflow Logic
1.  **Input:** User enters a symptom (e.g., "I have a fever" or "I had an accident").
2.  **Classify:** The LLM analyzes the text and identifies the urgency level.
3.  **Route:** The `symptom_router` directs the state to the corresponding node (General/Emergency/Mental Health).
4.  **Output:** The agent returns a tailored instruction, such as directing the user to a general ward or seeking immediate help.

## 📖 How to Use
1. Clone the repository.
2. Install dependencies: `pip install -qU langgraph langchain-google-genai`.
3. Provide your `GOOGLE_API_KEY`.
4. Run the `.ipynb` notebook to start the interactive triage session.
