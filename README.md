# Deep Research Agent System

This project implements an autonomous multi-agent research system capable of planning research tasks, executing web searches, synthesizing findings into a detailed report, and emailing the results to a user. It utilizes a modular agentic architecture orchestrated by a central manager.

## 🚀 Features

-   **Intelligent Planning**: Break down complex queries into targeted search strategies.
-   **Automated Web Research**: Perform multiple parallel web searches and summarize results.
-   **Report Synthesis**: Compile gathered information into a cohesive, professional Markdown report.
-   **Email Delivery**: Automatically send the final report via email.
-   **Interactive UI**: Simple web interface built with Gradio.

## 📂 Project Structure

The core logic resides in the `deep_research` directory:

-   `deep_research.py`: Entry point for the application. Launches the Gradio UI.
-   `research_manager.py`: Orchestrator that manages the lifecycle of the research process.
-   `planner_agent.py`: Agent responsible for creating a list of search queries based on the user's topic.
-   `search_agent.py`: Agent that executes web searches and extracts key information.
-   `writer_agent.py`: Agent that synthesizes the search summaries into a final detailed report.
-   `email_agent.py`: Agent capable of sending emails using SendGrid.

## 🤖 Agents

1.  **PlannerAgent**: Analyzes the user's query and generates a `WebSearchPlan` containing 5 targeted search terms.
2.  **SearchAgent**: Uses a web search tool to find information and acts as a summarizer to condense findings into key points.
3.  **WriterAgent**: Takes the original query and the summarized search results to write a 5-10 page markdown report.
4.  **EmailAgent**: Takes the HTML formatted report and sends it to the configured recipient.

## 🛠️ Setup

### Prerequisites

-   Python 3.8+
-   OpenAI API Key
-   SendGrid API Key

### Installation

1.  Clone the repository.
2.  Install the required dependencies (ensure you have the `agents` library installed, along with other requirements):

    ```bash
    pip install gradio python-dotenv sendgrid pydantic
    # Note: 'agents' library is required. Ensure it is installed or available in your path.
    ```

3.  Create a `.env` file in the root directory with your API keys:

    ```ini
    OPENAI_API_KEY=sk-...
    SENDGRID_API_KEY=SG...
    ```

### Configuration

-   **Email Settings**: Update `email_agent.py` to set the valid `from_email` (verified in SendGrid) and the target `to_email`.

## ▶️ Usage

Run the main script to start the Gradio interface:

```bash
python deep_research/deep_research.py
```

The application will launch in your default web browser. Enter a research topic (e.g., "The future of quantum computing") and click **Run**.

The system will:
1.  Plan searches.
2.  Execute searches and display progress.
3.  Write the report.
4.  Email the final report to you.
5.  Display the report in the browser.

## 🧩 Architecture Flow

```mermaid
graph TD
    User[User via Gradio] -->|Query| Manager[Research Manager]
    Manager -->|Query| Planner[Planner Agent]
    Planner -->|Search Plan| Manager
    Manager -->|Search Items| Search[Search Agent]
    Search -->|Summaries| Manager
    Manager -->|Summaries + Query| Writer[Writer Agent]
    Writer -->|Report| Manager
    Manager -->|Report| Email[Email Agent]
    Email -->|Send| Recipient
    Manager -->|Report| User
```
