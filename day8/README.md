# 🤝 Day 8: An AI Workforce with a Supervisor

**Files:** [app.py](./app.py) · [team.py](./team.py) · [agents.py](./agents.py) · [tools.py](./tools.py) · [test_team.py](./test_team.py) · [requirements.txt](./requirements.txt)  
**Level 3 · Multi-Agent · Session 3 of 3 · Offline Lab**  
**Case Study:** Sweet Crumbs Home Bakery

Today completes **Level 3** by building the full Sweet Crumbs AI team: **Marketing**, **Sales & Support**, and **Operations**, coordinated by a **Supervisor** with owner approval, loop protection, and file logging (`team.log`). One message flows end to end: `enquiry → quote → owner approval → order → invoice`.

---

## 🎯 Today at a Glance

| # | Topic | Focus |
|---|---|---|
| 1 | **Design from the Owner's Problems** | Pain points → grouped responsibilities → 3 clear roles |
| 2 | **Role Cards** | One-page job description per agent (including *Never* rules) |
| 3 | **The Shared-State Contract** | `TeamState` — one writer per important key, `done` tracking |
| 4 | **Project Structure for a Team** | Layered files: `tools.py` → `agents.py` → `team.py` → `app.py` |
| 5 | **The Supervisor Pattern** | Hub-and-spokes coordinator; every worker reports back |
| 6 | **How the Supervisor Decides** | Code rules first (free & certain), LLM judgement second |
| 7 | **Loops & the Recursion Limit** | `recursion_limit: 15` + `GraphRecursionError` safety net |
| 8 | **Logging & the Full Flow** | `team.log` recording every decision and action |

---

## 🧠 Core Concepts (Simple Guide)

### 1. Design from the Owner's Problems
Group where the owner loses time or money into clear one-sentence roles:
- **Marketing**: Drafts menu/festival posts and offers for the owner.
- **Sales & Support**: Answers customer questions and collects complete orders.
- **Operations**: Saves approved orders and generates invoices.

### 2. Role Cards
Before coding, define each agent's **Job**, **Tools**, **Reads**, **Writes**, **Needs Approval?**, and **Never** rules:

| | Marketing | Sales & Support | Operations |
|---|---|---|---|
| **Job** | Draft posts & offers | Answer customers; collect orders | Save approved orders; write invoices |
| **Tools** | None (writing only) | `get_price`, `is_open`, `search_faq` | `save_order` |
| **Reads** | `message` | `message` | `order` |
| **Writes** | `post`, `reply` | `reply`, `order` | `invoice`, `reply` |
| **Approval?** | Yes, before posting | Only for discounts | Yes, before saving (`owner_approval`) |
| **Never** | Invent prices/offers | Promise delivery times; save orders | Chat outside confirmation |

### 3. The Shared-State Contract (`TeamState`)
Keep **one writer per important key** so agents never overwrite each other:
- `message`: written by `app.py` (read by `supervisor`, `sales`, `marketing`)
- `order`: written by `sales` ONLY (read by `owner_approval`, `operations`)
- `approved`: written by `owner_approval` ONLY (read by `supervisor`)
- `invoice`: written by `operations` ONLY (read by `app.py`)
- `post`: written by `marketing` ONLY (read by owner)
- `done`: list of agents that already ran (read by `supervisor`)
- `next`: written by `supervisor` ONLY (read by routing edge)

### 4. Layered Project Structure
Each layer imports only from the files below it (avoiding circular imports):
```plaintext
tools.py   → llm, MENU, HOURS, FAQS, ChromaDB, get_price, is_open, search_faq, save_order
agents.py  → marketing, sales, owner_approval, operations, decline
team.py    → TeamState, supervisor, StateGraph, checkpointer
app.py     → logging setup, CLI loop, interrupt/resume, GraphRecursionError handling
```

### 5. The Supervisor Pattern
```plaintext
START → supervisor ──("marketing")──→ marketing ────────────────────────┐
            │                                                           │
            ├──("sales")──────────→ sales ──────────────────────────────┤
            │                                                           ▼
            ├──("operations")─────→ owner_approval ─(yes)→ operations ──┼─→ supervisor
            │                              └────────(no)─→ decline ─────┘
            └──("FINISH")─────────→ END
```
Every worker reports back to `supervisor`, and `operations` can **only** be reached through `owner_approval`.

### 6. How the Supervisor Decides
1. **Hard rules in Python first** (instant, free, always right):
   - `"approved" in state` → `FINISH`
   - `"marketing" in done` → `FINISH`
   - `"sales" in done and not state.get("order")` → `FINISH`
2. **Model judgement second**: `llm.with_structured_output(Decision)` picks `Literal["marketing", "sales", "operations", "FINISH"]` with a short `reason` for logging.

### 7. Loops & Recursion Limit
Set `"recursion_limit": 15` at the **top level** of `config` (not inside `"configurable"`), and catch `GraphRecursionError` to return a polite fallback if a loop ever occurs.

### 8. Logging (`team.log`)
Python's `logging` writes timestamped decisions and actions to both the terminal and `team.log` (never log API keys or sensitive customer details, and keep `team.log` out of Git).

---

## ▶️ Multi-Agent Sign-Off Tests

Run `python app.py` and test all paths:
1. `"Do you deliver?"` → `sales` answers → `FINISH` (no approval needed).
2. `"I'm Ravi, 2 eggless plum cakes for 24 Dec"` → `sales` → `owner_approval` (`yes`) → `operations` → invoice + row in `data/orders.csv`.
3. Same order with `no` → `decline` (file unchanged).
4. `"Owner: write a Diwali post for our plum cakes"` → `marketing` → draft post.
5. Inspect `team.log` to verify every step and supervisor reason was recorded.

---

## 📝 Your 50% Practice Tasks

1. **Your role cards**: Write the 3 role cards for your business.
2. **Your contract**: Write your `TypedDict` with comments showing who writes and reads each key.
3. **Your team**: Build your 3 agents and supervisor (code rules first).
4. **Break it on purpose**: Remove the code rules from `supervisor`, set `recursion_limit` to `6`, run an order, and inspect `team.log`.
5. **Sign-off**: Run all 5 tests for your business and push to GitHub (verify `.env` and `team.log` are ignored).
6. **Before Day 9 (Capstone)**: Create a Telegram account and a project Gmail account with 2-Step Verification enabled (for App Passwords).

---

## 📊 Summary Table

| Idea | One Line | Analogy |
|---|---|---|
| **Design from problems** | Pain points → groups → roles | Diagnose before prescribing |
| **Role cards** | Job, tools, reads, writes, approval, never | Cricket team sheet |
| **State contract** | One writer per important key | Attendance register |
| **Project structure** | `tools` → `agents` → `team` → `app` | Labelled kitchen stations |
| **Supervisor** | Decides who's next; everyone reports back | Head chef / cricket captain |
| **Deciding** | Code rules first, model for judgement | Traffic signal + police officer |
| **Recursion limit** | Stop runaway loops; catch the error politely | A fuse |
| **Logging** | Every decision and reason, in a file | Aeroplane black box |
