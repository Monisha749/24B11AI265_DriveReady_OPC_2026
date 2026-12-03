# Day 1 – AI Agents Workshop: LLM Fundamentals

## Project: Sweet Crumbs Home Bakery – AI Assistant

### 1. Introduction

This project is part of the AI Agents Workshop – Level 1 Fundamentals.

The objective is to build a simple AI-powered assistant for Sweet Crumbs Home Bakery using Python, LangChain and Groq.

The assistant answers customer questions based on predefined bakery information, instructions and rules.

### 2. Objectives

- Understand how Large Language Models (LLMs) work.
- Connect Python applications to an AI model using an API.
- Understand system prompts and user messages.
- Configure an LLM using LangChain and Groq.
- Provide context and instructions to an AI model.
- Generate responses to customer questions.

### 3. Technologies Used

- Python
- Google Colab
- LangChain
- LangChain-Groq
- Groq API
- OpenAI GPT-OSS-120B model

### 4. Concepts Learned

**LLM (Large Language Model):** A model that processes text and generates responses by predicting the next token.

**API:** Allows an application to communicate with an existing AI model.

**Tokens:** Small pieces of text processed by an LLM. They are used to measure input and output usage.

**Temperature:** Controls the randomness of model responses. A temperature of 0 is used for more predictable responses.

**System Prompt:** Defines the role, behaviour, instructions and rules of the AI assistant.

**Context:** Provides relevant information to the model to generate appropriate answers.

**LLM Invocation:** The `llm.invoke()` method sends messages to the model and retrieves its response.

### 5. Project Implementation

The Sweet Crumbs Home Bakery assistant is configured with the following information:

**Facts:**
- The bakery prepares cakes to order.
- Orders require 24 hours' notice.
- All cakes have eggless versions.

**Rules:**
- Never promise delivery times.
- If information is unavailable, say so.
- Respond politely in under 60 words.

### 6. How It Works

1. Install and import the required library.
2. Retrieve the Groq API key securely using Google Colab Secrets.
3. Initialize the ChatGroq language model.
4. Define the system prompt with bakery facts and rules.
5. Create an `ask()` function to accept customer questions.
6. Invoke the LLM using `llm.invoke()`.
7. Extract and display the generated response using `.content`.

### 7. Sample Input

`Can I get my order tomorrow?`

### 8. Expected Behaviour

The assistant should explain that orders require at least 24 hours' notice and should not guarantee a delivery time.

### 9. Learning Outcome

Through this task, I learned how to connect a Python application to an LLM using Groq and LangChain, configure model parameters, write system prompts, provide context and generate responses using an AI model.

### 10. Conclusion

This project is my first practical implementation in the AI Agents Workshop. It demonstrates the fundamentals of building an LLM-powered application using an existing AI model rather than training a model from scratch.
