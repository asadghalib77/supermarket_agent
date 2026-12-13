# Campus Mart - AI Customer Assistant

## Student Details
- Name: Syed Asad Ullah Ghalib
- Batch: 02

## Project Overview
An AI-powered supermarket customer assistant using
Retrieval-Augmented Generation (RAG) and Model Context
Protocol (MCP).

## Features
- Store policy retrieval using RAG.
- Stock availability and price checking using MCP.
- Automatic tool selection.
- Grounded answers and out-of-scope question handling.

## Technologies
- Python
- LangChain
- FastMCP
- Gemini 3.5 Flash-Lite
- Google Gemini Embeddings
- InMemoryVectorStore
- NumPy

## Setup
1. Clone the repository.
2. Run `uv sync`.
3. Create a `.env` file containing:
   `GOOGLE_API_KEY=your_api_key_here`
4. Run `uv run agent.py`.

## Testing
Five test questions demonstrate RAG, MCP,
combined tool usage and out-of-scope handling.

Output screenshots are available in the screenshots folder.
