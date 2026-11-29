# DAY-4 Sweet Crumbs Home Bakery – AI Agent

## Project Overview
Sweet Crumbs Home Bakery is an AI-powered bakery ordering assistant built using Python, LangChain, and the Groq LLM. It helps customers check product prices, verify bakery opening hours, place orders, and store order details in Google Sheets.

The project demonstrates how AI agents use tools, structured outputs, memory, and external integrations to perform real-world tasks.

## Technologies Used
- **Python** – Core programming language
- **LangChain** – Building AI agents and tools
- **Groq API** – Large Language Model integration
- **Pydantic** – Structured data validation
- **Google Colab** – Development environment
- **Google Sheets** – Storing customer orders
- **gspread** – Connecting Python with Google Sheets

## Features
1. **Price Checking:** Customers can ask for the price of bakery products.
2. **Opening Hours:** Checks whether the bakery is open on a particular day.
3. **Order Management:** Collects customer name, item, quantity, pickup date, and eggless preference.
4. **Structured Output:** Uses Pydantic models to organize and validate customer information.
5. **Google Sheets Integration:** Automatically saves order details in Google Sheets.
6. **AI Agent Tools:** Uses custom tools to perform bakery operations.
7. **Conversation History:** Maintains conversation history during interactions.
8. **Error Handling:** Handles invalid inputs and API errors.
9. **Tool Call Tracking:** Displays agent traces and counts tool and model calls.

## Bakery Menu

| Product | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 |

## Bakery Opening Hours
- Monday to Saturday: 9:00 AM – 8:00 PM
- Sunday: 10:00 AM – 6:00 PM

## Project Tasks
- Created custom LangChain tools using `@tool`.
- Defined a Pydantic model for validating bakery orders.
- Built an AI agent using `create_agent`.
- Implemented price-checking and opening-hours tools.
- Created an order-logging tool to save data in Google Sheets.
- Tested structured output using `with_structured_output`.
- Tested tool selection by renaming a tool and restoring it.
- Examined agent traces using `pretty_print()`.
- Counted tool calls and model calls.
- Tested invalid customer inputs.
- Created a business facts text file for the next activity.

## Installation

Install the required packages:

```python
!pip install -q langchain langchain-groq gspread
```

## API Configuration

Set your Groq API key in Google Colab Secrets using the name `GROQ_API_KEY`.

Example:

```python
import os
from google.colab import userdata

os.environ["GROQ_API_KEY"] = userdata.get("GROQ_API_KEY")
```

## How to Run
1. Open the project notebook in Google Colab.
2. Install the required Python packages.
3. Configure your Groq API key in Colab Secrets.
4. Authenticate your Google account.
5. Run the notebook cells in order.
6. Create or connect to the Google Sheets document.
7. Interact with the bakery AI assistant using customer messages.
8. Check the Google Sheet to view saved orders.

## Example Customer Interaction

**Customer:** What is the price of a chocolate cake?

**AI Assistant:** A chocolate cake costs ₹650.

**Customer:** I want to order 2 chocolate cakes for tomorrow. My name is Rahul.

**AI Assistant:** The assistant collects the required order details, checks the order information, saves the order in Google Sheets, and confirms the order.

## Learning Outcomes
- Understanding AI agents and tool calling.
- Creating custom tools with LangChain.
- Using Pydantic for structured data validation.
- Integrating LLMs with Google Sheets.
- Managing conversation history.
- Handling errors and testing AI agent behavior.
- Understanding agent execution traces.

## Author
**Uma Naga Srinivas**

GitHub: [umapaluri2006](https://github.com/umapaluri2006)

**Project:** Sweet Crumbs Home Bakery – AI Agent  
**Environment:** Google Colab  
**Language:** Python
