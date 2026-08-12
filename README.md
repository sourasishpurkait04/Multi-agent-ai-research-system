# Multi-agent-ai-research-system

A **Multi-Agent Research Assistant** that uses multiple AI agents to research a topic, understand information from different sources, write a detailed report, and review the final result.

Instead of depending on a single AI response, this project divides the research process into multiple specialized agents. Each agent has a specific responsibility, and they work together through a shared workflow.

## What It Does

You give the system a topic or research question, and the agents handle the rest:

**Search → Read → Write → Review**

* 🔎 **Search Agent** finds relevant and recent information from the internet.
* 📖 **Reader Agent** reads the collected sources and extracts useful information.
* ✍️ **Writer Agent** uses the gathered information to create a structured research report.
* 🧐 **Critic Agent** reviews the report, checks its quality, and provides feedback.

The goal is to make the research process more automated, organized, and reliable.

## How the Agents Work

### 1. Search Agent

The Search Agent searches the live web for relevant sources related to the user's topic.

It focuses on finding:

* Recent information
* Relevant articles
* Reliable sources
* Useful research material

### 2. Reader Agent

The Reader Agent takes the sources found by the Search Agent and goes deeper into them.

It extracts the important information instead of simply passing the entire webpage to the next agent.

### 3. Writer Agent

The Writer Agent receives the useful information collected by the Reader Agent and turns it into a proper research report.

The report can include:

* Introduction
* Main findings
* Detailed explanations
* Important facts
* Comparisons
* Conclusions
* Sources

### 4. Critic Agent

The Critic Agent acts like a senior researcher reviewing someone else's work.

It checks the generated report and provides feedback based on factors such as:

* Quality of research
* Relevance
* Structure
* Clarity
* Completeness
* Overall reliability

This feedback can then be used to improve the final report.

## Architecture

```text
                 User
                   |
                   v
          Research Question
                   |
                   v
            Search Agent
                   |
                   v
             Web Sources
                   |
                   v
             Reader Agent
                   |
                   v
          Extracted Information
                   |
                   v
             Writer Agent
                   |
                   v
           Research Report
                   |
                   v
             Critic Agent
                   |
                   v
          Final Reviewed Report
```

## Tech Stack

| Technology            | Purpose                                |
| --------------------- | -------------------------------------- |
| Python                | Main development language              |
| LangChain             | Building and connecting AI agents      |
| LangChain LCEL        | Creating agent pipelines and workflows |
| Large Language Models | Reasoning, analysis and generation     |
| Web Search            | Finding current online information     |
| Web Scraping          | Extracting information from sources    |
| Shared Memory         | Sharing information between agents     |

## Key Features

* Multi-agent AI architecture
* Automated web research
* Source reading and information extraction
* AI-generated research reports
* Automated report review
* Shared memory between agents
* Modular agent design
* Research workflow automation
* Can be adapted to different LLM providers

## Why Multi-Agent?

A normal chatbot usually tries to answer a question using a single model response.

This project takes a different approach.

Each agent is responsible for one part of the research process. This makes the system easier to extend and allows every stage to focus on its own task.

For example:

```text
Search Agent  → Find information
Reader Agent  → Understand information
Writer Agent  → Create the report
Critic Agent  → Review the report
```

Together, these agents behave more like a small research team than a traditional chatbot.

## Example

Suppose the user asks:

> "What are the latest applications of AI in healthcare?"

The system can:

1. Search the web for recent information.
2. Collect relevant sources.
3. Read and extract important findings.
4. Organize the information.
5. Generate a detailed research report.
6. Review the report using the Critic Agent.
7. Produce the final improved result.

## Project Goal

The main goal of this project is to demonstrate how **agentic AI systems** can be designed to perform complex tasks by dividing them into smaller responsibilities.

It is not intended to be just another chatbot. The focus is on building a practical multi-agent workflow where AI agents can **search, understand, write, and review information together**.

## Future Improvements

Some possible improvements include:

* Adding more specialized agents
* Better source credibility checking
* Citation and reference management
* Automatic fact checking
* Report export to PDF
* Web-based user interface
* Support for multiple LLM providers
* Long-term research memory
* Parallel research agents
* Better error handling and retry mechanisms

## Conclusion

The Multi-Agent Research Assistant demonstrates how multiple specialized AI agents can collaborate to automate a complete research workflow.

By combining web search, information extraction, report generation, and AI-based review, the project provides a foundation for building more capable and autonomous research systems.
