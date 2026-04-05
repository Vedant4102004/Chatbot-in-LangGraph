<h1 align="center">🤖 Chatbot-in-LangGraph</h1>
 
<p align="center">
  <img src="[https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white](https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white)" />
  <img src="[https://img.shields.io/badge/LangGraph-Stateful_AI-000000?style=for-the-badge&logo=chainlink&logoColor=white](https://img.shields.io/badge/LangGraph-Stateful_AI-000000?style=for-the-badge&logo=chainlink&logoColor=white)" />
  <img src="[https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=Streamlit&logoColor=white](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=Streamlit&logoColor=white)" />
  <img src="[https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white](https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white)" />
</p>

<p align="center">
  <b>A sophisticated, state-managed conversational agent powered by LangGraph and Streamlit.</b>
  <br />
  <i>Seamlessly bridging the gap between complex graph-based LLM logic and intuitive user interfaces.</i>
</p>

---

## 🌟 Key Features

| 🧠 **Graph Orchestration** | 💾 **Persistent Memory** | 🌐 **Streamlit UI** |
| :--- | :--- | :--- |
| Uses **LangGraph** to manage complex agentic workflows and tool-calling logic. | Leverages `SqliteSaver` for long-term conversation retention and thread management. | A clean, modern frontend designed for real-time interaction and history tracking. |

* **Thread-Specific Conversations:** Continue any past chat session using unique Thread IDs.
* **Modular Backend:** Clean separation between the LangGraph logic and the UI layer.
* **Error-Resilient:** Built-in handling for tool execution and state transitions.

---

## 🛠️ Tech Stack

* **Logic Engine:** [LangGraph](https://github.com/langchain-ai/langgraph) (Custom State Graph)
* **Framework:** [LangChain](https://github.com/langchain-ai/langchain)
* **Persistence:** SQLite via `langgraph-checkpoint-sqlite`
* **Frontend:** [Streamlit](https://streamlit.io/)
* **Environment:** Linux (Ubuntu/Debian based)

---

## 🚀 Getting Started

### 1. Clone & Navigate
```bash
git clone https://github.com/Vedant4102004/Chatbot-in-LangGraph.git
cd Chatbot-in-LangGraph
```

### 2. Environment Setup
```bash
python3 -m venv venv
source venv/bin/activate
pip install langgraph langgraph-checkpoint-sqlite streamlit langchain-openai
```

### 3. Run the Application
```bash
streamlit run streamlit_frontend_threading.py
```

---

## 📂 Project Architecture

```text
Chatbot-in-LangGraph/
├── streamlit_frontend_threading.py  # Primary UI Controller
├── langgraph_database_backend.py    # SQLite & State Management
├── langgraph_tool_backend.py        # Agent Tools & Graph Logic
└── venv/                            # Virtual Environment
```

---

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/Vedant4102004/Chatbot-in-LangGraph/issues).

---

<p align="center">
  Developed by <a href="[https://github.com/Vedant4102004](https://github.com/Vedant4102004)">Vedant</a>
</p>

---


