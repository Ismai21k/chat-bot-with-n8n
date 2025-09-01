# FAQ Chatbot Workflow

This document provides an overview of the FAQ Chatbot workflow, designed to answer user questions based on a predefined set of frequently asked questions (FAQs) and a more general knowledge base powered by a Large Language Model (LLM).

## Workflow

The chatbot workflow is triggered by a user's question submitted via a webhook. The system first attempts to find a direct match in a predefined list of FAQs. If a match is found, the corresponding answer is returned immediately.

If the user's question does not match any of the predefined FAQs, the query is passed to a Large Language Model (LLM). The LLM, equipped with a broader knowledge base, generates a relevant response.

This two-tiered approach ensures quick and efficient responses for common questions while providing the flexibility to address a wider range of user inquiries.

### Visual Representation of the Workflow

The following diagram illustrates the flow of the chatbot logic:

![Workflow](workflows.png)

## Chatbot Interface

The chatbot is accessible through a simple and intuitive web interface. Users can type their questions and receive responses in real-time.

![Chatbot Interface](FAQ%20chatbot.png)

## Core Components

### 1. FAQ Matching

The initial step involves matching the user's question against a list of predefined FAQs. This is a quick and efficient way to handle common queries.

### 2. LLM-based Response Generation

If no FAQ match is found, the user's question is forwarded to a Large Language Model (LLM). The LLM leverages a knowledge base to generate a comprehensive answer.

![LLM](LLM.png)

## HTML Interface

The frontend of the chatbot is a simple HTML page that allows users to interact with the workflow.

