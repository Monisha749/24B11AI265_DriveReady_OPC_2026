# Day 04 – Tools, Structured Output and Google Sheets

## AI Agents Workshop

**Day:** 04  
**Level:** Level 2 – Single Agent  
**Main Topics:** Tools, Function Calling, Pydantic, Google Sheets and Structured Output  
**Environment:** Google Colab  
**Programming Language:** Python  
**LLM Provider:** Groq  
**Model:** `openai/gpt-oss-120b`

---

## 1. Introduction

Day 04 focuses on making AI agents more useful by allowing them to interact with Python functions, validate information and save data in external applications.

In previous sessions, we learned how to communicate with Large Language Models (LLMs), create chatbots, manage conversation history and build our first agents.

In this session, we learned how to give agents tools so that they can perform practical tasks instead of only generating text.

The main case study was a bakery ordering assistant called **Sweet Crumbs Home Bakery**.

As a practical student task, I also implemented the concepts using my own business example, **Fit Food Center**.

## 2. Topics Covered

1. Why AI agents need tools
2. Function calling
3. Creating tools using `@tool`
4. Building agents using `create_agent`
5. Handling rate limits and tool errors
6. Structured output using Pydantic
7. Connecting Python with Google Sheets
8. Saving customer orders automatically
9. Writing meaningful tool names and descriptions

---

## 3. Why Do AI Agents Need Tools?

An LLM can understand questions and generate responses, but it cannot automatically access live information or perform external actions.

Tools help an AI agent perform tasks such as:

- Calculating prices.
- Checking availability.
- Retrieving information.
- Validating customer details.
- Saving customer orders.
- Interacting with external applications.

**Example:**

A customer asks:

"How much are two chocolate cakes?"

Instead of guessing the price, the AI agent calls a Python function that calculates the exact amount.

Tools connect the AI model with real Python functionality.

## 4. Function Calling

Function calling allows an AI model to decide when it needs a particular tool.

### How function calling works

1. The user sends a question.
2. The AI model understands the request.
3. The model selects an appropriate tool.
4. The application executes the Python function.
5. The tool returns its result.
6. The AI model uses the result to generate a final response.

**Example:**

User: How much are two chocolate cakes?

Tool call:

`get_price(item="chocolate cake", qty=2)`

Tool result:

`2 x chocolate cake = Rs 1300`

Final response:

Two chocolate cakes cost ₹1,300.

## 5. Creating Tools Using @tool

In LangChain, the `@tool` decorator converts a Python function into a tool that an AI agent can use.

### Important practices for writing good tools

- Use meaningful function names.
- Use type hints.
- Write clear docstrings.
- Give each tool one specific responsibility.
- Handle invalid inputs properly.
- Return helpful error messages.

### Tools created in the main tutorial

**1. get_price**

Calculates the total price of a bakery item.

**2. is_open**

Checks the bakery's opening hours.

**3. log_order**

Validates and saves customer orders to Google Sheets.

## 6. Building an AI Agent Using create_agent

LangChain provides `create_agent()` to build an agent using an LLM and a collection of tools.

Example:

```python
from langchain.agents import create_agent

agent = create_agent(
    model=llm,
    tools=[get_price, is_open, log_order],
    system_prompt=SYSTEM
)
```

The agent receives:

- An LLM as its brain.
- A system prompt containing instructions.
- Tools to perform specific tasks.

The agent decides which tools to call based on the user's request.

## 7. Conversation Memory

Conversation history helps the agent remember earlier messages.

Example:

```python
history = []

def chat(text: str) -> str:
    global history

    result = agent.invoke({
        "messages": history + [
            {"role": "user", "content": text}
        ]
    })

    history = result["messages"]

    return history[-1].content
```

This allows the assistant to maintain context during a conversation.

## 8. Rate Limits and Error Handling

An API may limit the number of requests made within a particular period.

A common error is:

**429 – Too Many Requests**

Ways to handle this:

- Use API requests carefully.
- Avoid unnecessary repeated calls.
- Configure retries where supported.
- Handle exceptions using `try/except`.
- Return a polite message when the service is temporarily unavailable.

## 9. Structured Output Using Pydantic

Pydantic helps validate data and ensures that information follows a defined structure.

Example:

```python
from pydantic import BaseModel, Field
from typing import Literal

class Order(BaseModel):
    name: str

    item: Literal[
        "plum cake",
        "chocolate cake",
        "cupcake"
    ]

    qty: int = Field(ge=1)

    date: str

    eggless: bool
```

### Important concepts

- `BaseModel`: Defines a structured data model.
- `Literal`: Restricts values to a predefined set.
- `Field`: Adds descriptions and validation rules.
- `ge=1`: Ensures the quantity is at least one.

### Structured output from an LLM

```python
structured_llm = llm.with_structured_output(Order)

order = structured_llm.invoke(
    "I'm Ravi. I need 2 chocolate cakes for 24 December."
)

print(order.model_dump())
```

The model returns validated structured information rather than ordinary free-form text.

## 10. Google Sheets Integration

Google Sheets can be connected to Python using the `gspread` library.

Main steps:

1. Authenticate the Google account.
2. Authorize access using Google credentials.
3. Create a spreadsheet.
4. Select a worksheet.
5. Add column headings.
6. Insert customer records.

Example:

```python
import gspread
from google.auth import default

creds, _ = default()

gc = gspread.authorize(creds)

sh = gc.create("Sweet Crumbs Orders")

ws = sh.sheet1

ws.append_row([
    "name",
    "item",
    "qty",
    "date",
    "eggless",
    "total"
])
```

To insert a row:

```python
ws.append_row([
    "Ravi",
    "chocolate cake",
    2,
    "24 December",
    "yes",
    1300
])
```

## 11. Main Project – Sweet Crumbs Home Bakery

The main tutorial project was an AI-powered bakery ordering assistant.

### Bakery menu

| Item | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 |

### Features

- Checks bakery opening hours.
- Calculates cake prices.
- Accepts customer order details.
- Validates orders using Pydantic.
- Saves confirmed orders to Google Sheets.
- Handles unavailable menu items.
- Requests missing information before saving.

### Example interaction

Customer:

"Are you open on Sunday? How much are two chocolate cakes?"

Assistant:

"We're open on Sunday from 10 AM to 6 PM. Two chocolate cakes cost ₹1,300."

Customer:

"My name is Ravi. I want two eggless chocolate cakes for 24 December."

The agent calls `log_order` and saves the order in Google Sheets.

### Testing

The following scenarios were tested:

- Checking opening hours.
- Calculating prices.
- Saving a valid order.
- Requesting missing customer details.
- Handling unavailable menu items.
- Rejecting zero quantity.

## 12. Student Practical Task – Fit Food Center

For the individual practical task, I adapted the concepts to my own business example, **Fit Food Center**.

### Menu and prices

| Food Item | Price |
|---|---:|
| Fruit Salad | ₹80 |
| Sprouts Salad | ₹70 |
| Paneer Sandwich | ₹100 |
| Vegetable Salad | ₹90 |
| Protein Smoothie | ₹120 |

### Task 1 – Convert Python Functions into Tools

Created two tools using the `@tool` decorator:

**get_food_price()**

Calculates the total price of a food item based on quantity.

**check_food_availability()**

Checks whether a food item is available on the menu.

### Task 2 – Create a Pydantic Model

Created a `FoodOrder` model containing:

- Customer name
- Food item
- Quantity
- Pickup date
- Phone number

Validation rules:

- Only five predefined menu items are accepted.
- Quantity must be greater than or equal to one.
- Customer information follows the defined data types.

Used `llm.with_structured_output(FoodOrder)` to extract order details from natural-language customer messages.

### Task 3 – Google Sheets Integration

Created a Google spreadsheet named:

**Fit Food Center Orders**

Spreadsheet columns:

- Customer Name
- Food Item
- Quantity
- Pickup Date
- Phone Number
- Total Price

Created a tool called `log_food_order()` to validate customer details, calculate the total and save the order automatically.

### Task 4 – Tool Naming Experiment

Experimented with a poorly named tool:

```python
@tool("tool1")
def tool1(item: str) -> str:
    """Does stuff."""
    return f"{item} is available."
```

Compared it with meaningful names such as:

- `get_food_price`
- `check_food_availability`
- `log_food_order`

**Learning:** Clear names and descriptions help an AI agent understand when and how to use its tools.

### Task 5 – Business Facts for RAG

Created a text file named:

`fit_food_center_facts.txt`

It contains:

- Business information.
- Menu and prices.
- Ordering information.
- Available services.
- Important business rules.

This file is prepared as a knowledge source for the next RAG session.

## 13. Testing Results

| Test | Expected Result | Status |
|---|---|---|
| 2 Fruit Salads | ₹160 | Passed |
| 3 Protein Smoothies | ₹360 | Passed |
| Paneer Sandwich | Available | Passed |
| Veg Burger | Not available | Passed |
| Valid customer order | Structured output | Passed |
| Invalid burger order | Validation failure | Handled |
| Save order to Google Sheets | Record inserted | Passed |
| Poor tool naming experiment | Name and description displayed