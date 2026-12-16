# Voyage Cancellations Agent

An agentic AI workflow that uses retrieval-augmented generation (RAG), LangGraph, and tool calling to evaluate flight-cancellation requests against an official travel policy.

The project demonstrates how to evolve a basic policy-question-answering pipeline into an agent capable of retrieving policy information, applying business rules, and executing a simulated cancellation workflow.

## Project Overview

The Voyage Cancellations Agent is designed to:

1. Retrieve relevant cancellation and refund rules.
2. Identify the customer’s fare type.
3. Determine whether the ticket is refundable.
4. Apply timing and eligibility conditions.
5. Refuse ineligible cancellation requests.
6. Execute eligible cancellations using a simulated cancellation tool.
7. Maintain conversation history across multiple interactions.

## Technologies Used

- Python
- LangChain
- LangGraph
- OpenAI GPT-4o-mini
- OpenAI text-embedding-3-small
- Chroma vector database
- Retrieval-Augmented Generation (RAG)
- ReAct agent pattern
- Tool calling
- Persistent conversation memory
- Jupyter Notebook

## Project Files

```text
.
├── agent-cancellations.ipynb
├── travel_policy.txt
└── README.md
```
#How It Works

The agent follows this workflow:
Customer Request
        ↓
Agent interprets the request
        ↓
Policy retrieval tool searches travel_policy.txt
        ↓
Agent evaluates fare type and timing conditions
        ↓
Agent determines eligibility
        ↓
Eligible request → cancellation tool is called
Ineligible request → cancellation is refused

#Key Components
Policy Retrieval
The project rebuilds a Chroma vector database from travel_policy.txt. The policy is split into sections using Markdown headers and embedded with OpenAI embeddings.

The retriever returns the most relevant policy excerpts for the customer’s request.

##Policy Lookup Tool
The lookup_policy tool allows the agent to search the official Voyage cancellation policy.

The tool is designed to retrieve information based on:
- Fare type
- Cancellation or refund request
- Timing conditions
- Departure window

The tool also returns policy metadata, including:

- Policy title
- Section
- Subsection
- Relevant policy text
Cancellation Tool
The cancel_ticket tool simulates an API request to a booking system.

In this notebook, the tool returns a simulated success message:
SUCCESS: Ticket #9999 has been cancelled.

In a production application, this function would connect to an actual reservation or booking system.
# Agent Instructions
The agent follows strict rules:
- It must verify the cancellation policy before taking action.
- It cannot cancel non-refundable tickets.
- It must evaluate timing requirements.
- It can call the cancellation tool only when the request is eligible.
- It communicates decisions in a professional and direct manner.

# Persistent Memory
LangGraph’s MemorySaver provides conversation memory using separate thread_id values.

This allows the agent to:
- Remember previous messages.
- Handle follow-up questions.
- Keep conversations isolated between users.
- Maintain context across multiple interactions.

# Example Scenarios
Non-Refundable Saver Ticket
User:
I want to cancel my Saver Ticket #12345.

Agent:
The ticket is non-refundable, so the cancellation cannot be processed.

Refundable Main Cabin Ticket
User:
I want to cancel my Main Cabin Ticket #9999. It is for next week.

Agent:
The ticket is eligible for a full refund because the cancellation is more than 48 hours before departure.

Eligible Cancellation
User:
I want to cancel my Standard Ticket #9999. It is for next week.

Agent:
The policy is verified, and the cancellation tool processes the eligible request.

#Installation
Install the required Python packages:
```pip install \
  langchain-core==0.3.59 \
  langchain==0.3.25 \
  langchain-community \
  langchain-text-splitters \
  langgraph==0.4.3 \
  langchain-openai==0.3.16 \
  langchain-experimental==0.3.4 \
  langgraph-supervisor==0.0.21 \
  chromadb
```

# Environment Setup
The notebook requires an OpenAI API key.

Set the key as an environment variable before running the notebook:
export ``` OPENAI_API_KEY="your-api-key" ```

On Windows PowerShell:
``` $env:OPENAI_API_KEY="your-api-key" ```

Never commit API keys or other credentials to GitHub.
Running the Notebook
1. Clone the repository:
git clone https://github.com/your-username/your-repository-name.git

2. Navigate to the project folder:
cd your-repository-name

3. Confirm that both files are in the same directory:
agent-cancellations.ipynb
travel_policy.txt

4. Open the notebook in Jupyter, VS Code, or Google Colab.
5. Run the notebook cells from top to bottom.

# Learning Objectives
This project demonstrates how to:
- Convert a RAG pipeline into an agentic workflow.
- Compare lightweight agent prototyping with structured orchestration.
- Create tools with LangChain’s @tool decorator.
- Use tool docstrings to guide agent behavior.
- Build a Chroma vector store.
- Retrieve policy information using semantic search.
- Preserve document section metadata during retrieval.
- Implement a ReAct reasoning loop.
- Apply business rules through system prompts.
- Control when an agent is allowed to take an action.
- Add persistent memory using LangGraph.
- Separate user conversations using thread IDs.
- Simulate API actions through Python tools.
Important Design Lesson
A basic RAG pipeline can answer questions, but it does not inherently perform actions.

An agent extends the pipeline by allowing a language model to:
1. Interpret the user’s request.
2. Select the appropriate tool.
3. Review the tool’s output.
4. Make a decision.
5. Call another tool when appropriate.
6. Return a final response.
This project illustrates the transition from information retrieval to controlled workflow automation.
Limitations
This is an educational prototype and is not connected to a real booking system.

# Current limitations include:
- The cancellation tool is simulated.
- Ticket information is not retrieved from a live database.
- The agent does not authenticate users.
- The system does not validate ownership of a ticket.
- Policy interpretation depends on the language model and retrieved text.
- No production logging, monitoring, or human approval workflow is included.
- The policy document is a local text file rather than a managed knowledge source.

# Potential Enhancements
Future improvements could include:
- Connect to a real booking API.
- Add customer authentication.
- Retrieve ticket details automatically.
- Add human approval before cancellation.
- Include structured refund calculations.
- Add automated testing for policy scenarios.
- Add error handling for unavailable systems.
- Implement audit logging.
- Add guardrails for duplicate cancellations.
- Create a web interface or chatbot.
- Add evaluation datasets for measuring agent accuracy.
- Replace simulated tools with secure production integrations.

# Skills Demonstrated
- Agentic AI development
- Retrieval-Augmented Generation
- LangChain
- LangGraph
- Semantic search
- Vector databases
- Prompt engineering
- Tool calling
- Workflow orchestration
- Business-rule enforcement
- Conversation memory
- Python development
- AI application prototyping

# Disclaimer
This repository is an educational demonstration of agentic AI, retrieval, and tool-use patterns. The cancellation workflow is simulated and should not be used to process real customer bookings.
