# Day 1 – How LLMs Work and Your First API Call

## Project Overview

This project focuses on understanding how Large Language Models (LLMs) work and how to interact with them using Python and the Groq API.

The project uses the OpenAI Python library to connect to the Groq API and perform different experiments involving AI responses, temperature, hallucination, memory, and token usage.

## Technologies Used

- Python
- Google Colab
- Groq API
- OpenAI Python Library
- GPT-OSS-20B Model

## Setup Instructions

### 1. Install the OpenAI library

```python
!pip install -q openai
```

### 2. Import required libraries

```python
from google.colab import userdata
from openai import OpenAI
```

### 3. Connect to Groq API

```python
client = OpenAI(
    api_key=userdata.get("GROQ_API_KEY"),
    base_url="https://api.groq.com/openai/v1"
)
```

Add your Groq API key to Google Colab Secrets with the name `GROQ_API_KEY`.

## Experiments

### Experiment 1: Temperature

**Objective:** Understand how temperature affects AI responses.

- Temperature 0.2 produces more predictable responses.
- Temperature 1.2 allows more varied and creative responses.
- Each temperature is tested three times using the same prompt.

**Prompt:** Write a tagline for Sweet Crumbs Home Bakery.

### Experiment 2: Hallucination

**Objective:** Understand how AI generates information when business facts are missing.

- Removed the FACTS section from the system prompt.
- Asked whether Sweet Crumbs delivers to Kakinada.
- Observed whether the AI invents information or admits that it does not know.

**Learning:** Missing information can lead to unsupported AI responses.

### Experiment 3: No Memory

**Objective:** Understand how conversation history affects AI memory.

Three tests were performed:

1. Tell the AI: "My name is Ravi."
2. Make a separate API call and ask: "What is my name?"
3. Send both messages together in one API call.

**Learning:** Separate API calls do not automatically share conversation history. Providing previous messages allows the AI to use that information.

### Experiment 4: Token Usage

**Objective:** Compare token usage between English and Telugu.

Two questions were tested:

- English: What cakes are available at Sweet Crumbs Home Bakery?
- Telugu: స్వీట్ క్రంబ్స్ హోమ్ బేకరీలో ఏ కేకులు అందుబాటులో ఉన్నాయి?

Compared the `response.usage.prompt_tokens` values.

**Learning:** Different languages can use different numbers of tokens for similar questions.

### Experiment 5: Your Business – Smart Stationery Store

**Objective:** Create a simple AI assistant for a stationery business.

**Business Facts:**

1. Notebooks cost Rs 50.
2. Pens cost Rs 10.
3. Pencils cost Rs 5.
4. School bags cost Rs 500.
5. The shop is open from 9 AM to 8 PM.

**Business Rules:**

1. Always reply in a friendly manner.
2. Never provide information outside the given facts.
3. Keep every response under 50 words.

**Customer Questions:**

1. How much does a notebook cost?
2. What time does your shop close?
3. Do you sell school uniforms?

**Learning:** A system prompt helps create a business-specific AI assistant that responds using the provided facts and rules.

## Key Learnings

- Understood how to connect Python with an LLM using an API.
- Learned how temperature changes response creativity.
- Understood AI hallucinations.
- Learned how conversation history provides context to an AI model.
- Compared token usage in English and Telugu.
- Created a basic AI assistant for a stationery business using a system prompt.

## How to Run

1. Open the Day 1 notebook in Google Colab.
2. Install the OpenAI library.
3. Add your Groq API key to Colab Secrets.
4. Run the API connection cell.
5. Execute all five experiments in order.
6. Observe and record the AI responses.

## Conclusion

This project provided practical experience with Large Language Models, API integration, prompt engineering, temperature settings, hallucinations, conversation history, and token usage. It also demonstrated how to build a simple AI assistant for a real-world business.

---
**Project:** Day 1 – How LLMs Work and Your First API Call  
**Language:** Python  
**Platform:** Google Colab
