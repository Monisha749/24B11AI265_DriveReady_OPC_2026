# Day 3 – Your First AI Agent: Introduction to LangChain

## 1. Overview

Day 3 of the AI Agents Workshop focuses on understanding what an AI Agent is and how to build an LLM-powered application using LangChain.

In the previous days, we created basic chatbots using Groq and Python. On Day 3, we learned how to connect an LLM with LangChain, create reusable prompt templates, maintain conversation history, and test chatbot responses.

We also explored the difference between traditional software, Generative AI, and Agentic AI.

**Main project:** Building a customer assistant for Sweet Crumbs Home Bakery using LangChain.

**Additional practical:** Building reusable Python functions for Fit Food Center that can later be used as tools by an AI Agent.

---

## 2. Objectives

The main objectives of Day 3 were:

- Understand the difference between a chatbot and an AI Agent.
- Learn the four important components of an AI Agent.
- Understand the ReAct agent loop.
- Explore Traditional AI, Generative AI, and Agentic AI.
- Understand when to use an AI Agent.
- Learn the basics of LangChain.
- Create prompt templates and chains.
- Maintain conversation history.
- Test chatbot responses using CSV files.
- Understand the effect of temperature on LLM responses.
- Create Python functions that can become agent tools.

---

## 3. Chatbot vs AI Agent

### Chatbot

A chatbot mainly responds to user questions using text.

Example:

Customer: What is the price of a plum cake?

Bot: A plum cake costs ₹500.

### AI Agent

An AI Agent can understand a goal, decide what steps are needed, use tools, observe the results, and complete the task.

Example:

Customer: I want to order two plum cakes.

An AI Agent can:

1. Understand the customer's request.
2. Check the price of a plum cake.
3. Calculate the total price.
4. Record the order.
5. Prepare a confirmation response.

**Main difference:** A chatbot mainly answers questions, whereas an AI Agent can take actions using tools to achieve a goal.

---

## 4. Four Components of an AI Agent

An AI Agent consists of four important components.

### 1. Brain

The brain is the Large Language Model (LLM).

It understands user messages, processes information, and decides what to do.

Example: Groq-hosted LLM.

### 2. Instructions

Instructions define the agent's role, facts, rules, and response format.

Example:

- Role: Friendly bakery assistant.
- Facts: Plum cake costs ₹500.
- Rules: Never promise an unconfirmed delivery time.
- Format: Reply in under 50 words.

### 3. Tools

Tools are Python functions that allow an agent to perform specific tasks.

Examples:

- Get product price.
- Check availability.
- Record an order.

### 4. Memory

Memory helps the agent remember previous conversations and relevant information.

Example:

Customer: My name is Monisha.

Customer: What is my name?

Bot: Your name is Monisha.

---

## 5. Agent Loop – ReAct

ReAct stands for Reasoning and Acting.

An agent follows a repeated process:

**Think → Act → Observe → Repeat**

1. Think: Understand the request and decide what action is required.
2. Act: Call an appropriate tool.
3. Observe: Receive the tool's result.
4. Repeat: Continue if another action is required.
5. Finish: Provide the final response.

Example:

Customer: What is the price of two fruit salads?

- Think: Need to calculate the total price.
- Act: Call the price calculation function.
- Observe: Function returns ₹160.
- Finish: Tell the customer the total price.

---

## 6. Three Levels of AI

### Traditional Software

- Uses predefined rules.
- Follows fixed instructions.
- Does not independently decide the next action.

Example: A Python program that calculates a food bill.

### Generative AI

- Generates text, images, code, and other content.
- Understands natural language prompts.
- Responds to user instructions.

Example: Generating a promotional message for a food business.

### Agentic AI

- Understands goals.
- Decides which steps are needed.
- Uses tools to perform actions.
- Observes results and continues until the task is completed.

Example: Receiving a customer order, calculating its price, checking availability, and recording the order.

---

## 7. When Should We Use an AI Agent?

Not every problem requires an AI Agent.

| Situation | Suitable approach |
|---|---|
| Calculate a fixed price | Traditional Python code |
| Generate a promotional message | One LLM call |
| Receive an order, check availability, and record it | AI Agent |

AI Agents can be slower and more expensive than ordinary code. Therefore, we should select the simplest solution that completes the task.

---

## 8. Introduction to LangChain

LangChain is a framework used to build applications powered by Large Language Models.

It provides reusable components for:

- Connecting language models.
- Creating prompt templates.
- Building chains.
- Managing messages.
- Integrating tools.
- Developing AI Agents.

### Installation

```python
!pip install -q langchain langchain-groq
```

### Connecting Groq with LangChain

```python
import os
from google.colab import userdata

os.environ["GROQ_API_KEY"] = userdata.get("AGENTIC_AI")

from langchain_groq import ChatGroq

llm = ChatGroq(
    model="openai/gpt-oss-120b",
    temperature=0.3
)
```

The API key is stored securely in Google Colab Secrets rather than being written directly in the notebook.

---

## 9. Important LangChain Components

### ChatGroq

Connects the application to a language model hosted by Groq.

### ChatPromptTemplate

Creates reusable prompt templates containing system instructions and user questions.

### MessagesPlaceholder

Provides a place for previous conversation messages.

### StrOutputParser

Converts the model response into plain text.

### LangChain Chain

A chain connects different components together.

```python
chain = prompt | llm | StrOutputParser()
```

The pipe (`|`) operator passes the output of one component to the next.

To execute the chain:

```python
answer = chain.invoke({
    "history": [],
    "question": "How much is a plum cake?"
})

print(answer)
```

---

## 10. Building the Sweet Crumbs Bakery Assistant

The main practical involved rebuilding the bakery chatbot using LangChain.

### Bakery Information

| Item | Price |
|---|---:|
| Plum Cake | ₹500 |
| Chocolate Cake | ₹650 |
| Cupcake | ₹80 |

Additional business rules:

- Orders require at least 24 hours' advance notice.
- All cakes are available in eggless versions.
- Never promise an unconfirmed delivery time or location.
- If information is unavailable, say: "I'll check with the owner."
- Keep responses friendly and under 50 words.

### Creating the System Prompt

The system prompt defines the assistant's role, facts, rules, and response format.

### Creating the Prompt Template

```python
prompt = ChatPromptTemplate.from_messages([
    ("system", SYSTEM),
    MessagesPlaceholder("history"),
    ("human", "{question}")
])
```

### Creating the Chain

```python
chain = prompt | llm | StrOutputParser()
```

### Maintaining Conversation History

```python
history = []

def ask(question: str) -> str:
    answer = chain.invoke({
        "history": history,
        "question": question
    })

    history.extend([
        ("human", question),
        ("ai", answer)
    ])

    return answer
```

The conversation history allows the chatbot to remember previous messages.

Example:

Customer: Hi, I'm Ravi. Do you make eggless cakes?

Customer: What's my name?

Bot: Your name is Ravi.

---

## 11. Testing the Chatbot Using CSV

Testing helps us verify whether the chatbot follows its instructions and provides the expected information.

We created a CSV file named `tests.csv`.

### Test File

```csv
question,must_include
How much is a plum cake?,500
Do you make eggless cakes?,eggless
Can I get a cake today evening?,24 hours
Do you deliver to Kakinada?,check with the owner
What is the price of 6 cupcakes?,480
```

### Running the Tests

The Python testing function:

1. Reads the CSV file.
2. Sends each question to the LangChain chain.
3. Checks whether the expected text appears in the response.
4. Displays PASS or FAIL.
5. Calculates the overall pass percentage.

### Initial Testing Result

| Test | Result |
|---|---|
| Initial system prompt | 3/5 – 60% |
| Improved system prompt | 4/5 – 80% |

The system prompt was improved by making the instructions more specific.

**Learning:** Improving system instructions can help an LLM produce more consistent responses.

Note: These are simple keyword-based tests. A response can be correct in meaning but still fail if it does not contain the exact expected text.

---

## 12. Temperature Experiment

Temperature controls the randomness of LLM responses.

- Lower temperature generally produces more predictable responses.
- Higher temperature can produce more varied responses.

We tested the chatbot with two temperature settings.

| Temperature | Experiment | Pass Rate |
|---|---|---:|
| 0.3 | Before prompt improvement | 60% |
| 0.3 | After prompt improvement | 80% |
| 1.0 | First run | 80% |
| 1.0 | Second run | 80% |

### Observation

The answers sometimes changed in wording even when the pass percentage remained the same.

**Learning:** Higher temperature does not automatically mean better accuracy. It mainly affects response variation.

---

## 13. Task 5 – Agent or Not?

We identified suitable AI approaches for three Fit Food Center business activities.

| Business Activity | Approach | Reason |
|---|---|---|
| Calculate the price of five fruit salads | Plain Python code | Fixed calculation |
| Answer whether sprouts are healthy | One LLM call | Requires understanding and generating an answer |
| Receive an order, check availability, and record it | AI Agent | Requires multiple actions using tools |

This task helped us understand when an AI Agent is actually necessary.

---

## 14. Task 6 – Creating Python Functions for Fit Food Center

As preparation for Day 4, we created two reusable Python functions.

### Business Menu

| Food Item | Price |
|---|---:|
| Fruit Salad | ₹80 |
| Sprouts Salad | ₹70 |
| Paneer Sandwich | ₹100 |
| Vegetable Salad | ₹90 |
| Protein Smoothie | ₹120 |

### Function 1 – get_food_price()

This function calculates the total price of a food item based on quantity.

```python
FIT_MENU = {
    "fruit salad": 80,
    "sprouts salad": 70,
    "paneer sandwich": 100,
    "vegetable salad": 90,
    "protein smoothie": 120
}

def get_food_price(item: str, qty: int = 1) -> int:
    """
    Calculate the total price of a food item.

    Args:
        item: Name of the food item.
        qty: Number of items required.

    Returns:
        Total price in rupees.
    """
    item = item.lower().strip()

    if item not in FIT_MENU:
        raise ValueError("Item not found in the menu.")

    if qty <= 0:
        raise ValueError("Quantity must be greater than zero.")

    return FIT_MENU[item] * qty
```

**Test:**

```python
print(get_food_price("fruit salad", 2))
print(get_food_price("protein smoothie", 3))
```

**Output:**

```text
160
360
```

### Function 2 – check_availability()

This function checks whether a food item exists in the Fit Food Center menu.

```python
def check_availability(item: str) -> str:
    """
    Check whether a food item is available on the menu.

    Args:
        item: Name of the food item.

    Returns:
        Availability status as a string.
    """
    item = item.lower().strip()

    if item in FIT_MENU:
        return f"Yes, {item} is available!"

    return f"Sorry, {item} is not available on our menu."
```

**Test:**

```python
print(check_availability("Paneer Sandwich"))
print(check_availability("Veg Burger"))
```

**Output:**

```text
Yes, paneer sandwich is available!
Sorry, veg burger is not available on our menu.
```

These functions are reusable Python functions. They will be useful as tools when building an AI Agent in Day 4.

---

## 15. Technologies Used

- **Python:** Programming language used for implementation.
- **Google Colab:** Cloud-based notebook environment.
- **Groq:** Platform used to access the LLM.
- **LangChain:** Framework for building LLM applications.
- **ChatGroq:** LangChain integration for Groq models.
- **CSV:** Used to store chatbot test cases.
- **JSON:** Used in earlier workshop exercises for structured data.

### Model Used

`openai/gpt-oss-120b`

---

## 16. Project Structure

```text
AgenticAiWorkshop/
│
├── Day-01/
│   ├── README.md
│   ├── requirements.txt
│   └── Day01_AgenticAi.ipynb
│
├── Day-02/
│   ├── README.md
│   └── Day02_AgenticAI.ipynb
│
└── Day-03/
    ├── README.md
    ├── Day03_AgenticAI.ipynb
    └── tests.csv
```

---

## 17. How to Run This Project

1. Open Google Colab.
2. Upload `Day03_AgenticAI.ipynb`.
3. Configure the `AGENTIC_AI` secret in Colab Secrets.
4. Enable notebook access to the secret.
5. Run the notebook cells in order.
6. Make sure the required packages are installed.
7. Run the chatbot and test cases.
8. Experiment with the system prompt and temperature.

---

## 18. Key Learnings

After completing Day 3, I learned:

- How an AI Agent differs from a normal chatbot.
- The four main components of an AI Agent.
- How the ReAct loop works.
- The difference between traditional software, Generative AI, and Agentic AI.
- How to connect Groq with LangChain.
- How to create prompt templates and chains.
- How to maintain conversation history.
- How to test LLM responses using CSV files.
- How system prompts affect chatbot responses.
- How temperature affects response variation.
- How to create Python functions with type hints and docstrings.
- How reusable Python functions can become tools for an AI Agent.

---

## 19. Conclusion

Day 3 introduced the fundamentals of AI Agents and LangChain.

We rebuilt the Sweet Crumbs Home Bakery assistant using LangChain, experimented with system prompts and temperature, tested responses using CSV files, and created reusable Python functions for Fit Food Center.

The two Python functions created in the final task will be useful in Day 4, where we will explore tools and build a more capable AI Agent.

**Day 3 completed successfully!**
