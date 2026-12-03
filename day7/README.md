# 🛡️ Day 7: VS Code, Hand-Offs & Owner Approval

**Files:** [app.py](./app.py) · [graph.py](./graph.py) · [tools.py](./tools.py) · [test_graph.py](./test_graph.py) · [requirements.txt](./requirements.txt)  
**Level 3 · Multi-Agent · Session 2 of 3 · Offline Lab**  
**Case Study:** Sweet Crumbs Home Bakery

Week 2 moves out of Google Colab into a real **VS Code** Python project. We split Sweet Crumbs into **Sales & Support** and **Operations**, pass a checked draft order between them through shared state, and add a **Human-in-the-Loop** approval step (`interrupt()` / `Command(resume=...)`) so nothing is saved without the owner's yes.

---

## 🎯 Today at a Glance

| # | Topic | Focus |
|---|---|---|
| 1 | **From Colab to VS Code** | Moving from notebook cells to `.py` files and terminal execution |
| 2 | **Project, `venv` & Secrets** | Project folder, `.venv`, `.env`, `requirements.txt`, `.gitignore` |
| 3 | **When to Split an Agent** | 5 warning signs (too many tools, clashing rules, permissions, human check, testing) |
| 4 | **Hand-Off Through the State** | Passing a Pydantic-checked `order` dict between nodes |
| 5 | **Checkpoints** | `InMemorySaver` + `thread_id` to save, pause, and resume |
| 6 | **Human in the Loop** | What needs owner approval (money, customer messages, irreversible actions) |
| 7 | **`interrupt()` and Resume** | Pausing with `__interrupt__` and resuming with `Command(resume=...)` |
| 8 | **The Approval Graph** | `START → sales → owner_approval → operations / decline → END` |

---

## 🧠 Core Concepts (Simple Guide)

### 1. From Colab to VS Code
| Colab (Week 1) | VS Code (Week 2) |
|---|---|
| One notebook of cells | Separate `.py` files (`app.py`, `graph.py`, `tools.py`) |
| `Shift + Enter` per cell | `python app.py` in the terminal |
| Colab Secrets | `.env` file loaded with `load_dotenv()` |
| `!pip install` each session | Virtual environment (`.venv`) + `requirements.txt` |
| Stops when tab closes | Keeps running as long as the program runs |

### 2. Project, Virtual Environment & Secrets
```bash
python -m venv .venv            # 1. Create virtual environment (once)
.venv\Scripts\activate          # 2a. Windows: activate
# source .venv/bin/activate     # 2b. Mac/Linux: activate
pip install -r requirements.txt # 3. Install dependencies
python app.py                   # 4. Run the app
```
- **`.gitignore` first**: Always exclude `.env`, `.venv/`, `__pycache__/`, `data/chroma/`, and `credentials.json` before committing to GitHub.

### 3. When to Split an Agent
Split only when needed—every hand-off adds calls and complexity. Good reasons to split:
1. **Too many tools** (agent picks the wrong tool).
2. **Clashing rules** (warm customer chat vs strict record-keeping).
3. **Different permissions** (chatting vs writing to orders).
4. **A human must approve in between**.
5. **Hard to test** (fixing one area breaks another).

### 4. Hand-Off Through the State
Agents don't talk directly; one writes a key into `BakeryState` and the next reads it:
```python
class BakeryState(TypedDict, total=False):
    message: str
    order: dict       # written by sales (checked with Pydantic Order)
    approved: bool    # written by owner_approval
    reply: str        # written by operations or decline
```

### 5. Checkpoints (`InMemorySaver` + `thread_id`)
Compiling with `checkpointer=InMemorySaver()` saves the state after every node under a `thread_id`. This allows the graph to pause mid-run and resume from the exact step where it stopped.

### 6. Human in the Loop
Ask the owner to approve actions involving **money**, **customer-facing commitments**, or **irreversible changes** (e.g., confirming an order, giving a discount, sending an invoice, posting offers). Keep approval prompts to one clear line with `yes / no`.

### 7. `interrupt()` and `Command(resume=...)`
```python
# Inside owner_approval node:
decision = interrupt({"question": "Approve this order?", "order": state["order"]})
return {"approved": str(decision).strip().lower() in ("yes", "y")}

# In app.py:
result = graph.invoke({"message": msg}, config)
if "__interrupt__" in result:
    answer = input("yes / no: ")
    result = graph.invoke(Command(resume=answer), config)
```
> **Important Rule**: Never put saving/sending code *before* `interrupt()` in the same node—on resume, LangGraph re-runs the interrupted node from its first line.

### 8. The Approval Graph
```
START → sales → owner_approval ──(yes)──→ operations (save to data/orders.csv) → END
                               └──(no)──→ decline (polite reply) ──────────────→ END
```
Because there is no path to `operations` except through `owner_approval`, the "no save without approval" rule is enforced by the graph structure itself.

---

## 📝 Your 50% Practice Tasks

1. **Your project**: Set up your own folder, `.gitignore`, `.env`, and `.venv`, push to GitHub, and verify `.env` is not uploaded.
2. **Your split**: Write one sentence each for your two roles (customer-facing vs recording/acting).
3. **Your hand-off**: Define the Pydantic `BaseModel` that passes between them.
4. **Your approval**: Build the 4-node approval graph for your business and test both `yes` and `no` paths.
5. **Break it on purpose**: Move `save_order` above `interrupt()` in the approval node, approve once, count the rows saved (it saves twice!), then move it back.
6. **Before Day 8**: Write a one-line job description for three roles in your business (**Marketing**, **Sales & Support**, **Operations**).

---

## 📊 Summary Table

| Idea | One Line | Analogy |
|---|---|---|
| **Colab → VS Code** | A real folder, terminal, `.env` | Practice kitchen → your own shop |
| **`venv` and secrets** | Own libraries; `.gitignore` before first commit | Pencil box and locker key |
| **Splitting agents** | Different tools, rules, permissions or human in between | Hiring a second person |
| **Hand-off** | One node writes a checked key; next reads it | Relay baton |
| **Checkpoints** | State saved after every step, by `thread_id` | Saving a video game |
| **Human in the loop** | Approve money, customer messages, the irreversible | CA prepares, you sign |
| **`interrupt` / `resume`** | Pause with a question; continue with `Command(resume=...)` | File on the manager's desk |
| **Approval graph** | No path to saving except through approval | Cheque with a signature box |
