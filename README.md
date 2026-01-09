# Udaplay – RAG Pipeline & Stateful Agent System

This project implements an **Offline Retrieval-Augmented Generation (RAG) pipeline** and a **stateful conversational agent** for querying video game information.  
The system processes a local dataset of video games, stores it in a vector database, and uses an agent with tool-based reasoning to answer user queries.

The implementation follows the Udaplay project rubric and is organized into two Jupyter notebooks.

---

## 📁 Project Structure

```text
.
├── Udaplay_01_starter_project.ipynb   # Offline RAG & vector database creation
├── Udaplay_02_starter_project.ipynb   # Stateful agent & tool orchestration
├ games/                     # Local video game JSON dataset
└── README.md

```
## 🧠 Part 1: Offline RAG & Vector Database

Notebook: Udaplay_01_starter_project.ipynb

## Purpose

Prepare and process a local dataset of video game information and store it in a persistent vector database for semantic retrieval.

What This Notebook Does

Loads video game data from local JSON files.

Converts each game file into a document suitable for embeddings.

Cleans and formats game metadata (e.g., name, release date, platforms, publisher).

Generates embeddings for each document.

Stores embeddings in a persistent ChromaDB vector store.

Demonstrates semantic search over the vector database.

## Key Technologies

ChromaDB (persistent vector database)

Embedding model for semantic similarity search

Local JSON dataset (offline RAG)

## Outcome

The dataset is fully indexed in a vector database.

The vector store persists across runs.

Semantic queries return relevant game information.

## 🤖 Part 2: Stateful Agent & Tool-Based Workflow

Notebook: Udaplay_02_starter_project.ipynb

## Purpose

Build a stateful intelligent agent that answers questions using internal retrieval first, evaluates the result, and falls back to web search when necessary.

## 🛠️ Implemented Agent Tools

The agent includes three required tools, each implemented and integrated into the workflow:

1. retrieve_game

Queries the ChromaDB vector store.

Retrieves semantically relevant game documents.

Used as the agent’s first source of truth.

2. evaluate_retrieval

Evaluates the relevance and quality of retrieved documents.

Determines whether internal knowledge is sufficient.

Controls whether a fallback is required.

3. game_web_search

Performs a web search using an external API.

Triggered only when internal retrieval fails evaluation.

Provides external information as a fallback.

## 🔄 Agent Workflow

The agent follows a structured, state-driven process:

Receive user query

Attempt retrieval from the internal vector database

Evaluate the retrieved results

Fall back to web search if needed

Produce a final structured answer with citations (when applicable)

This workflow is implemented using a state machine–style design, with an explicit AgentState used to manage:

Conversation history

Tool outputs

Intermediate decisions

Final responses

## 🧩 Stateful Conversation Handling

The agent maintains conversation state across multiple turns.

Previous queries and answers influence future responses.

The agent can handle multiple questions in a single session without losing context.

## 📊 Demonstration & Results

The notebook demonstrates the agent with multiple example queries, such as:

Video game release dates

Supported platforms

Publishers or developers

For Each Query, the Output Includes:

Agent reasoning and decision flow

Tools invoked (retrieval, evaluation, web search)
