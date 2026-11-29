# Day 2 – Prompts, Memory and Python Agents

## Project Overview

This project demonstrates how to build an AI-powered bakery assistant using Python, the Groq API, and the OpenAI-compatible API client.

The chatbot is designed for **Sweet Crumbs Home Bakery**. It can answer customer questions, classify messages, extract order details, maintain conversation history, and calculate product prices.

The project is implemented in Google Colab.

## Technologies Used

- Python
- Google Colab
- Groq API
- OpenAI Python library
- JSON
- Python dictionaries and functions

## Installation and Setup

### 1. Install the required library

```python
!pip install -q openai
```

### 2. Configure the Groq API key

1. Open Google Colab.
2. Select the Secrets (key) icon.
3. Add a new secret named `GROQ_API_KEY`.
4. Paste your Groq API key.
5. Enable Notebook access.

### 3. Connect to Groq

```python
from google.colab import userdata
from openai import OpenAI

client = OpenAI(
    api_key=userdata.get("GROQ_API_KEY"),
    base_url="https://api.groq.com/openai/v1"
)

MODEL = "openai/gpt-oss-20b"

print("Setup completed!")
```

## Tasks Completed

### Task 1: Messages and Roles
- Understanding system, user, and assistant roles.
- Creating conversation messages.
- Sending messages to the AI model.

### Task 2: System Prompt
- Defining the chatbot's role.
- Providing bakery information.
- Setting rules and response formats.
- Controlling chatbot behavior using instructions.

### Task 3: Few-Shot Examples
- Providing sample customer messages.
- Classifying messages into order, question, and complaint.
- Using examples to guide model responses.

### Task 4: Asking for JSON
- Extracting customer order information.
- Generating structured JSON responses.
- Converting JSON into Python dictionaries.
- Accessing individual order details.

### Task 5: Memory by Hand – The Chat Loop
- Maintaining conversation history.
- Storing user and assistant messages.
- Limiting conversation history using `MAX_TURNS`.
- Reusing previous messages as context.

### Task 6: Dictionaries and JSON in Python
- Creating a bakery menu using dictionaries.
- Accessing dictionary values.
- Using the `get()` method.
- Converting dictionaries into JSON and JSON into dictionaries.

### Task 7: Functions, Type Hints and Docstrings
- Creating reusable Python functions.
- Using type hints.
- Defining default arguments.
- Writing function documentation using docstrings.
- Calculating product prices.

### Task 8: Decorators
- Understanding Python decorators.
- Using `functools.wraps`.
- Creating a logging decorator.
- Tracking function calls and return values.

### Task 9: Try / Except – Error Handling
- Handling API errors.
- Using `try` and `except`.
- Managing rate-limit, authentication, and connection errors.
- Displaying meaningful error messages.

### Task 10: Today's Build – Complete Sweet Crumbs Chatbot
- Combining all the concepts.
- Creating a complete bakery assistant.
- Maintaining conversation history.
- Calculating bakery product prices.
- Using decorators and error handling.
- Interacting with customers through a chat loop.

## Bakery Menu

| Product | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 |

## How to Run

1. Open the Day 2 notebook in Google Colab.
2. Run the setup cell.
3. Configure the Groq API key in Colab Secrets.
4. Execute Tasks 1–9 one by one.
5. Execute Task 10 to run the complete chatbot.
6. Enter customer messages and interact with the chatbot.
7. Type `exit`, `quit`, or `bye` to stop the chatbot.

## Sample Inputs

```text
Hi, my name is Ravi.
I need 2 chocolate cakes.
Do you have eggless cakes?
What is my name?
What did I order?
```

## Expected Outcome

After completing this project, you will understand:

- How to communicate with an AI model using an API.
- How system prompts control AI behavior.
- How few-shot prompting works.
- How to generate and process JSON responses.
- How to maintain conversation memory.
- How to use Python dictionaries and functions.
- How decorators work.
- How to handle API errors.
- How to build a basic AI-powered chatbot.

## Conclusion

This project demonstrates the practical use of Python and generative AI concepts through a Sweet Crumbs Home Bakery chatbot. It combines prompting, memory, structured data, reusable functions, decorators, and exception handling into a single application.
