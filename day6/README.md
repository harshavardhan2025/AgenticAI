# 🔀 Day 6: Workflows, Planning & LangGraph

**Notebook:** [dya6.ipynb](./dya6.ipynb)  
**Level 3 · Multi-Agent · Session 1 of 3**  
**Case Study:** Sweet Crumbs Home Bakery

Level 3 begins! Before several agents can work as a team, we need a way to draw and control the path a message takes. Today covers **planning techniques**, building a **router in plain Python**, and rebuilding it as a visual **LangGraph** workflow with focused agents inside each branch.

---

## 🎯 Today at a Glance

| # | Topic | Focus |
|---|---|---|
| 1 | **Workflows vs Agents** | Fixed path vs free choice (`workflow outside, agents inside`) |
| 2 | **Planning Techniques** | Chain-of-Thought, ReAct, Plan-and-Execute |
| 3 | **A Router in Plain Python** | Classify once with Pydantic + `if/else` |
| 4 | **LangGraph State** | `TypedDict` — the shared file that travels between steps |
| 5 | **Nodes and Edges** | Steps, arrows, `START` → `END`, and `compile()` |
| 6 | **Conditional Edges** | Branching decisions inside the graph |
| 7 | **Seeing the Graph Run** | `draw_mermaid_png()` and `stream(..., stream_mode="updates")` |
| 8 | **Agents Inside a Workflow** | Sweet Crumbs router with focused `faq_agent` & `order_agent` |

---

## 🧠 Core Concepts (Simple Guide)

### 1. Workflows vs Agents
- **Workflow**: You fix the steps in advance in code (predictable; e.g., `order → check → approve → save → confirm`).
- **Agent**: The model decides the steps and tools at runtime (flexible for open-ended questions).
- **Best of both**: Use a **workflow on the outside** for the big fixed steps, and **agents on the inside** for parts that need judgement.

### 2. Planning Techniques
| Technique | How It Works | Good For |
|---|---|---|
| **Chain-of-Thought (CoT)** | Think step by step in one reply (no tools) | Maths and logic in a single response |
| **ReAct** | Think → act with a tool → observe → repeat | Questions where each step depends on the last result |
| **Plan-and-Execute** | Write a numbered plan first, then execute each step | Larger multi-part tasks (e.g. planning a party order) |

### 3. A Router in Plain Python
Before LangGraph, a router uses one structured LLM call (`Intent` with `Literal["order", "faq", "other"]`) followed by `if / elif / else` to route the message. As workflows grow (visuals, shared state, human approval, agent loops), LangGraph keeps the flow clean and organized.

### 4. LangGraph State (`TypedDict`)
Every node reads from and writes to one shared dictionary:
```python
class BakeryState(TypedDict):
    message: str
    intent: str
    reply: str
```
Each node receives `state` and returns **only the keys it changes** (e.g., `return {"intent": "faq"}`).

### 5. Nodes and Edges
- **Node**: A Python function representing one step (`builder.add_node("classify", classify)`).
- **Edge**: An arrow connecting steps (`builder.add_edge(START, "classify")`, `builder.add_edge("faq", END)`).
- Compile with `graph = builder.compile()` and run with `graph.invoke({"message": "..."})`.

### 6. Conditional Edges
`add_conditional_edges` runs a routing function that reads `state` and returns a label mapped to the next node:
```python
def route(state: BakeryState) -> str:
    return state["intent"]

builder.add_conditional_edges(
    "classify",
    route,
    {"order": "order", "faq": "faq", "other": "other"},
)
```

### 7. Seeing the Graph Run (Draw & Stream)
- **Draw**: `display(Image(graph.get_graph().draw_mermaid_png()))` renders the graph diagram.
- **Stream**: `graph.stream({"message": msg}, stream_mode="updates")` prints each node's update step by step so you can spot routing mistakes immediately.

### 8. Agents Inside a Workflow (Sweet Crumbs Router)
Instead of one agent holding every tool, each branch gets a focused agent with only the tools it needs:
- **`faq_agent`**: `tools=[search_faq, get_price, is_open]` (cannot accidentally save orders)
- **`order_agent`**: `tools=[get_price, log_order]` (focused on taking & logging orders)
- **`other`**: Polite fallback message

*(Note: This Day 6 graph is stateless per message; Day 7 adds a checkpointer and owner-approval pause.)*

---

## 📝 Your 50% Practice Tasks

1. **Draw first**: Draw your business workflow on paper (decisions as diamonds).
2. **Your state**: Write a `TypedDict` with the keys your workflow needs.
3. **Your router**: Build a classifier with `Literal` intents and a LangGraph with at least 3 nodes and 1 conditional edge.
4. **See it**: Draw the graph in Colab and compare it with your paper drawing.
5. **Test every path**: Send at least one real message down each branch and save the streamed output.
6. **Before Day 7**: Install Python + VS Code on your laptop, verify access to your GitHub repo, and list steps in your business where the owner must approve before anything happens.

---

## 📊 Summary Table

| Idea | One Line | Analogy |
|---|---|---|
| **Workflow vs agent** | You fix the path vs the model chooses it | Train vs auto-rickshaw |
| **Planning** | CoT, ReAct, Plan-and-Execute | Show working, taste as you cook, wedding checklist |
| **Plain router** | Classify once, then `if/else` | Hospital reception |
| **State** | One shared dict; nodes return only what they change | Job card at a service centre |
| **Nodes and edges** | Steps and arrows, `START` to `END`, then compile | Metro map |
| **Conditional edges** | A function picks the next node | Traffic police at a junction |
| **Draw and stream** | Picture of the graph; one update per step | Ball-by-ball replay |
| **Agents in a workflow** | Workflow routes, focused agents handle | College office departments |
