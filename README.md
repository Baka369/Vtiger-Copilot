# Vtiger Copilot

## Problem Statement

Being a Vtiger administrator comes with its own set of
challenges. As someone new to CRM administration, I frequently
encounter questions from employees regarding process
simplification and the feasibility of certain requirements.

While minor customizations are relatively easy to handle,
unfamiliar requirements often involve extensive research,
brainstorming, and troubleshooting. Resolving these issues
can take several hours, whereas approaching Vtiger support
may involve waiting a day or two for a solution.

General-purpose LLMs also have limited knowledge of Vtiger's
specific interface and functionalities. Providing context
through screenshots, module descriptions, workflows, and
existing configurations repeatedly becomes time-consuming.

This highlights the need for a dedicated knowledge assistant
that understands Vtiger CRM and provides relevant, actionable
guidance.

## Proposed Solution

Vtiger provides a publicly accessible knowledge base containing
numerous help articles covering its functionalities,
configuration procedures, and troubleshooting methods.
However, manually searching through these articles to find
answers to specific problems can be inefficient.

Vtiger Copilot proposes a conversational chatbot using
Retrieval-Augmented Generation (RAG).

The system will retrieve relevant information from indexed
Vtiger help articles based on the user's question and provide
it to an LLM as additional context. The LLM will then generate
human-readable, context-aware answers grounded in the
documentation.

The chatbot will also maintain conversational context,
support follow-up questions, and provide references to the
original documentation.

## Project Objectives

- Provide accurate answers grounded in official documentation.
- Reduce manual research and troubleshooting time.
- Support natural language questions and follow-up queries.
- Provide references to official documentation.

## Development Roadmap

### V1: Core RAG

- [ ] Article scraping and preprocessing
- [ ] SQLite database
- [ ] Text chunking and embeddings
- [ ] Vector retrieval using ChromaDB
- [ ] Gemini API integration
- [ ] Basic question-answering and retrieval testing