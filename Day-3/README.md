# Day 3 – Your First Agent: LangChain

## Project: Sweet Crumbs Home Bakery

### 1. Overview

This project demonstrates how to build a simple AI-powered customer support assistant for **Sweet Crumbs Home Bakery** using Python, LangChain, and Groq.

The assistant answers customer questions about bakery products, prices, eggless cakes, order requirements, and delivery-related information.

It also demonstrates chat history, prompt engineering, automated testing, temperature experimentation, and Python functions.

### 2. Technologies Used

- Python
- Google Colab
- LangChain
- LangChain Groq
- Groq LLM (`openai/gpt-oss-20b`)
- CSV

### 3. Bakery Menu

| Product | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 each |

**Business Rules:**
- All cakes have eggless versions.
- Orders require 24 hours' notice.
- The assistant must not promise delivery time or location.
- For unknown information, the assistant responds: "I'll check with the owner."

### 4. Tasks Completed

#### Task 1: Install Libraries and Connect Groq
- Installed LangChain and LangChain Groq.
- Retrieved the Groq API key from Google Colab Secrets.
- Initialized the Groq language model.
- Set the initial temperature to 0.3.

#### Task 2: Create System Prompt and LangChain Chain
- Created a system prompt for Sweet Crumbs Home Bakery.
- Defined the assistant's role, business facts, rules, and response format.
- Created a LangChain prompt template.
- Connected the prompt, language model, and output parser.

#### Task 3: Implement Chat History (Memory)
- Created a `history` list to store previous conversations.
- Implemented the `ask()` function.
- Stored customer questions and AI responses.
- Tested whether the assistant could remember the customer's name.

#### Task 4: Create LangChain Agent
- Imported `create_agent` from LangChain.
- Created an agent using the Groq model.
- Tested the agent with a customer question about eggless cakes.

#### Task 5: Customize System Prompt for Business
- Updated the system prompt for customer support.
- Added menu prices and business rules.
- Included instructions for calculating order totals.
- Added customer-friendly response formatting.

#### Task 6: Create CSV Test Dataset
- Created `tests.csv`.
- Added 10 customer questions.
- Added expected keywords using the `must_include` column.

#### Task 7: Create Automated Testing Function
- Implemented the `run_tests()` function.
- Read customer questions from the CSV file.
- Compared AI responses with expected keywords.
- Calculated the test pass percentage.

#### Task 8: Improve Prompt and Run Tests Again
- Added additional prompt rules.
- Improved numerical price formatting.
- Added instructions for calculating multiple-item totals.
- Ran the test cases again to observe the results.

#### Task 9: Experiment with Temperature 1.0
- Changed the model temperature from 0.3 to 1.0.
- Executed the test suite twice.
- Observed how a higher temperature can affect response variability.

#### Task 10: Create Menu Dictionary and get_price() Function
- Created a Python dictionary containing product prices.
- Implemented `get_price(item, qty)`.
- Calculated the total price based on product quantity.
- Added validation for invalid products and quantities.

#### Task 11: Create is_available() Function
- Implemented `is_available(item)`.
- Checked whether a product exists in the bakery menu.
- Returned `True` for available products and `False` for unavailable products.

#### Task 12: Run Tests Using test.csv
- Created `test.csv` from the original test dataset.
- Executed the automated test function using the new filename.

#### Task 13: Update Test Expected Value
- Updated the expected keyword for the same-day cake order question.
- Kept the expected value as `24 hours`.
- Executed the tests again.

### 5. Sample Customer Test Cases

| Customer Question | Expected Keyword |
|---|---|
| What is the price of plum cake? | 500 |
| What is the price of chocolate cake? | 650 |
| What is the price of cupcakes? | 80 |
| Do you have eggless cakes? | eggless |
| Can I order a cake for today? | 24 hours |
| Do you deliver to Kakinada? | check with the owner |
| How much are 6 cupcakes? | 480 |
| What is the price of 2 plum cakes? | 1000 |
| How much are 2 chocolate cakes? | 1300 |
| Do you sell pizza? | check with the owner |

### 6. Sample Function Outputs

**get_price():**

```python
print(get_price("chocolate cake", 2))
```

Expected output:

```text
1300
```

**is_available():**

```python
print(is_available("plum cake"))
print(is_available("pizza"))
```

Expected output:

```text
True
False
```

### 7. Key Learnings

- Understanding the basics of LangChain.
- Connecting an LLM using Groq.
- Creating system prompts for business applications.
- Maintaining conversation history.
- Creating a basic LangChain agent.
- Testing AI responses using CSV datasets.
- Understanding prompt engineering.
- Experimenting with LLM temperature.
- Writing Python functions with type hints and docstrings.
- Validating product names and calculating prices.

### 8. Project Conclusion

Successfully developed a basic AI-powered customer support assistant for Sweet Crumbs Home Bakery using LangChain and Groq.

The project demonstrates prompt engineering, conversation memory, agent creation, automated testing, and Python-based business logic.

It provides a foundation for developing more advanced AI agents that can interact with business tools and perform customer-related tasks.
