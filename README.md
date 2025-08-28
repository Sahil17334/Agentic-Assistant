# Agentic-Assistant
# Sidekick: Your Personal Co-Worker AI Agent

This is an agentic AI assistant built with **Langgraph**, **LangChain**, and **Gradio**. It can:

- **Google Calendar Integration**: Create and list events via the Calendar API.
- **Multi-Agent Orchestration**:
  - **PlannerAgent**: Decomposes tasks into subtasks.
  - **ResearchAgent**: Performs web searches & fetches summaries.
  - **CodeAgent**: Writes and debugs code.
- **Evaluator Loop**: Ensures responses meet success criteria or asks clarifying questions.
- **Push Notifications**: (Optional) Send reminders via Pushover.

---

## 🛠️ Prerequisites

- **Python 3.8+**
- **Google Cloud Project** with Calendar API enabled
- **OAuth 2.0 Client Credentials** (`credentials.json`)
- **Pushover** account & tokens (optional)
- **Virtualenv** or Conda environment

---
Dependencies
   pip install --upgrade pip
   pip install \
     python-dotenv \
     gradio \
     playwright \
     google-api-python-client \
     google-auth-httplib2 \
     google-auth-oauthlib \
     langchain \
     langchain-community \
     langchain-experimental \
     langchain-openai \
     langgraph \
     pydantic \
     requests
   playwright install chromium
   ```

