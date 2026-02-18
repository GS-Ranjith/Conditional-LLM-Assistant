🤖 IntentFlow AI – Conditional LLM Router Using Gemini & LangChain

IntentFlow AI is a Generative AI project that classifies user queries and dynamically routes them to different response chains based on intent.
It uses Gemini (gemini-2.5-flash) and LangChain to build an intelligent conditional workflow.

The system detects whether a user query is:

Technical

General

Greeting

and responds appropriately using separate prompt pipelines.

🚀 Project Overview

This project demonstrates how to:

Build an LLM-based intent classifier

Route queries conditionally using LangChain

Maintain original user context

Design multiple prompt chains

Orchestrate GenAI workflows using RunnableLambda

It showcases a real-world GenAI routing architecture.

🧠 Architecture
User Question
      ↓
LLM Intent Classifier
(technical | general | greeting)
      ↓
Context Router
      ↓
┌────────────┬────────────┬────────────┐
│ Technical  │ General    │ Greeting   │
│ Chain      │ Chain      │ Chain      │
└────────────┴────────────┴────────────┘

🛠 Technologies Used

Python

LangChain

Gemini 2.5 Flash

dotenv

RunnableLambda

Prompt Templates

📂 Project Structure
10_chain_condition.py   # Main application file
.env                   # Environment variables
README.md

⚙ Features

LLM-based intent classification

Conditional execution using RunnableLambda

Context preservation between chains

Separate response styles for each intent

Gemini integration via LangChain

Clean modular prompt design

🌟 Key Learning Outcomes

GenAI prompt routing

Intent classification

Conditional LLM execution

LangChain Runnable pipelines

Gemini model integration

Production-style AI architecture

📌 Future Improvements

Add more intent categories

Add memory (chat history)

Build Streamlit UI

Add vector retrieval (RAG)

Deploy as API
