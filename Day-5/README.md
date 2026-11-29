# Day 5 – Memory and RAG: ByteFix Electronics Repair

## Project Overview

ByteFix Electronics Repair is an AI-powered customer support assistant built using Python, LangChain, LangGraph, Groq, and ChromaDB.

The assistant helps customers get repair prices, check technician availability, understand business policies, and create repair bookings. It uses Retrieval-Augmented Generation (RAG) to retrieve relevant information from a business knowledge base and maintains conversation memory using thread IDs.

## Technologies Used

- Python
- Google Colab
- LangChain
- LangGraph
- Groq LLM
- ChromaDB
- Pydantic
- CSV

## Features

- **Repair Cost Estimation:** Provides repair prices based on the service and number of devices.
- **Technician Availability:** Checks shop timings and technician availability.
- **Repair Booking:** Collects and validates customer booking details.
- **Knowledge Base:** Stores 16 business facts in ChromaDB.
- **RAG Search:** Retrieves relevant business information based on customer questions.
- **Conversation Memory:** Remembers previous messages using `InMemorySaver` and thread IDs.
- **Out-of-Scope Handling:** Handles questions outside the supported business services.
- **Regression Testing:** Tests the agent using 15 predefined questions and calculates the pass rate.

## Repair Services and Pricing

| Service | Price |
|---|---:|
| Screen Replacement | ₹3,500 |
| Battery Replacement | ₹1,800 |
| Keyboard Repair | ₹1,200 |
| OS Installation | ₹600 |

## Project Tasks

### Task 1: Business Knowledge Base in ChromaDB
- Created a knowledge base containing 16 business facts.
- Stored information about warranty, diagnostics, pickup, payments, cancellation, and other policies.
- Used ChromaDB to store and retrieve information.

### Task 2: RAG Search Tool
- Created `search_bytefix_faq()` using the LangChain `@tool` decorator.
- Retrieved the top 3 relevant documents from ChromaDB.
- Used retrieved information to answer customer policy questions.

### Task 3: Complete Single Agent with Thread Memory
- Created a customer support agent using LangChain and LangGraph.
- Integrated repair cost, technician availability, booking, and FAQ search tools.
- Implemented conversation memory using `InMemorySaver`.
- Tested separate conversations using different thread IDs.

### Task 4: Out-of-Scope Guardrail Verification
- Tested questions outside ByteFix's supported services.
- Checked whether the assistant avoids making unsupported claims.
- Used a fallback response for information not found in the knowledge base.

### Task 5: Single-Agent Sign-Off Regression Suite
- Created 15 predefined test questions.
- Stored test cases in `tests.csv`.
- Checked agent responses against expected keywords.
- Calculated the final pass percentage.
- Used an 80% pass rate as the sign-off target.

## Installation

Run the following command in Google Colab:

```python
!pip install -q chromadb langchain langchain-groq langgraph pydantic
```

## Groq API Configuration

Create a Groq API key and configure it securely in Google Colab:

```python
import os
import getpass

os.environ["GROQ_API_KEY"] = getpass.getpass("Enter Groq API Key: ")
```

## How to Run

1. Open the project notebook in Google Colab.
2. Install the required libraries.
3. Configure your Groq API key.
4. Run the setup and business tools cells.
5. Execute Tasks 1–5 in order.
6. Check the agent responses and regression test results.

## Expected Outcome

A working AI-powered customer support assistant that can:

- Answer repair-related questions.
- Retrieve business policies using RAG.
- Remember conversations across turns within the same thread.
- Handle customer repair bookings.
- Respond appropriately to unsupported questions.
- Evaluate its performance using regression tests.

## Author

**Uma Naga Srinivas**

GitHub: [umapaluri2006](https://github.com/umapaluri2006)

---

**Project:** Day 5 – Memory and RAG  
**Application:** ByteFix Electronics Repair  
**Status:** Implemented and tested in Google Colab
