Reflexion Agent using LangGraph
===============================

This repository implements a **Reflexion-style AI agent** using **LangChain** and **LangGraph**.\
The agent is capable of **self-critique, tool-assisted research, and iterative answer refinement**, rather than producing a single one-shot response.

* * * * *

🔍 What is this project about?
------------------------------

Traditional LLM applications follow a simple pattern:

```
Prompt → LLM → Output

```

This project goes beyond that.

It builds an **agent that can**:

1.  Draft an initial answer

2.  Critique its own response

3.  Generate research queries

4.  Execute real web searches

5.  Revise the answer using evidence

6.  Repeat the process safely with a stopping condition

This pattern is inspired by the **Reflexion** paradigm:

> *LLMs improve outputs by verbal self-reflection instead of retraining weights.*

* * * * *

🧠 High-Level Architecture
--------------------------

```
User
 ↓
Draft (Answer + Reflection + Search Queries)
 ↓
Execute Tools (Web Search)
 ↓
Revise (Improved, Cited Answer)
 ↺ (Loop with limit)
 ↓
End

```

The control flow is implemented using **LangGraph**, which allows explicit loops, conditionals, and state management.

* * * * *

📁 Repository Structure
-----------------------

```
reflexionAgent/
│
├── chain.py           # Defines agent thinking & revision behavior
├── tool_executor.py   # Defines how tools (search) are executed
├── schemas.py         # Pydantic schemas for structured outputs
├── main.py            # LangGraph orchestration and control flow
├── README.md
└── .env               # API keys (not committed)

```

* * * * *

🧩 Core Components Explained
----------------------------

### 1️⃣ `schemas.py` --- Output Contracts

Defines **strict structured outputs** using Pydantic models.

Examples:

-   `AnswerQuestion` → initial answer + reflection + search queries

-   `RevisedAnswer` → improved, cited final answer

This ensures:

-   Predictable outputs

-   Schema validation

-   Clean separation of reasoning stages

* * * * *

### 2️⃣ `chain.py` --- Agent Cognition (Thinking)

Defines **how the agent thinks**, not when it runs.

Key ideas:

-   Uses `ChatPromptTemplate` with placeholders

-   Uses `.partial()` to reuse prompts with different roles

-   Forces output using `tool_choice` and Pydantic schemas

#### Why `.partial()` is used

-   Pre-fills dynamic values like time

-   Allows one base prompt to serve multiple roles (draft vs revise)

#### Why `tool_choice` is used

-   Forces the LLM to respond in a specific structured format

-   Prevents unstructured or unpredictable outputs

* * * * *

### 3️⃣ `tool_executor.py` --- Acting on the World

Defines **how the agent executes tools**, not when.

What it does:

-   Wraps a web search tool (Tavily)

-   Converts Python functions into callable tools

-   Uses `ToolNode` so LangGraph can execute them

Important design choice:

-   Tool names match schema names (`AnswerQuestion`, `RevisedAnswer`)

-   This allows both drafting and revision stages to trigger searches

* * * * *

### 4️⃣ `main.py` --- Control Flow (LangGraph)

This file **orchestrates the agent**.

It defines:

-   Nodes (draft, execute_tools, revise)

-   Edges (linear + conditional)

-   A loop with a safe stopping condition

#### Event Loop Logic

The agent stops when:

-   Tool usage exceeds `MAX_ITERATIONS`

This prevents:

-   Infinite loops

-   Excessive API calls

-   Runaway agents

* * * * *

🔄 LangGraph Flow Diagram 
--------------------------------------


<img width="2076" height="1086" alt="image" src="https://github.com/user-attachments/assets/d3c0f5fe-1b6a-456c-95af-47b4020e92f8" />


The dotted loop represents **Reflexion-based self-improvement**.

* * * * *

🧪 Dry Run (Simplified)
-----------------------

Input:

```
"Write about India and Gujarat"

```

Execution:

1.  Drafts an answer with self-critique

2.  Generates search queries

3.  Runs real web searches

4.  Revises answer using evidence

5.  Repeats until iteration limit

6.  Outputs final refined answer

* * * * *

🧠 Key Design Decisions
-----------------------

### Why tool-based parsers?

-   The agent uses **tool calling**, not text-based JSON

-   Therefore:

    -   `JsonOutputToolsParser`

    -   `PydanticToolsParser`

-   Standard output parsers would fail here

### Why separate files?

-   `chain.py` → thinking

-   `tool_executor.py` → acting

-   `main.py` → deciding *when*

-   This separation mirrors real-world agent architectures

* * * * *

🚀 How to Run
-------------

1.  Install dependencies

2.  Add API keys to `.env`

3.  Run:

```
python main.py

```

The final answer is extracted from the **last tool-based AI message**.

* * * * *

🎯 What This Project Demonstrates
---------------------------------

-   Advanced LangChain usage

-   LangGraph control flow

-   Reflexion-style agent design

-   Tool-forced structured outputs

-   Safe iterative agent execution

-   Clean, modular architecture

This is **not a one-shot chatbot**, but a **true reasoning agent**.

* * * * *

🧠 One-Line Summary
-------------------

> This project implements a Reflexion-based AI agent using LangGraph that drafts, critiques, researches, revises, and safely refines answers through structured tool-driven reasoning.

