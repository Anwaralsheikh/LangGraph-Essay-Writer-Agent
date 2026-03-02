# LangGraph Essay Writer Agent

An autonomous essay writing agent built with **LangGraph** that plans, researches, writes, and self-improves essays through iterative reflection cycles.

---

## Project Structure

```
LangGraph-Essay-Writer/
│
├── notebook_1_basic/
│   └── essay_writer_basic.py          # Simple loop, single model, fixed revisions
│
├── notebook_2_with_reasoning/
│   └── essay_writer_reasoning.py      # Dual models + is_satisfied + needs_research router
│
├── notebook_3_react_sources/
│   └── essay_writer_react.py          # ReAct research agent + sources + references
│
├── requirements.txt
├── .env.example
├── .gitignore
└── README.md
```

---

##  Evolution Across Notebooks

### Notebook 1 — Basic Essay Writer
- Single model (`llama-3.3-70b`) for all nodes
- Fixed loop: always runs until `max_revisions`
- `reflect → research_critique → generate` (always does research)
- No quality gate — loops until limit hit

### Notebook 2 — Reasoning Model + Smart Routing
- **Two models**: fast writer + deep reasoning for critique
- `is_satisfied` flag: exits early when essay is excellent
- `needs_research` router: skips search for stylistic critiques
- Dual exit conditions: `max_revisions` OR `is_satisfied`

### Notebook 3 — ReAct Research + Sources & References
- **ReAct agent** for research: decides how many searches to run
- `sources` tracked in state (title + URL)
- Auto-generated **References section** in every essay
- `min_revisions` guard: ensures minimum quality cycles
- Extended `research_signals` list for better detection

---

##  Graph Flow

```
START → planner → research_plan → generate
                                      ↓
                              should_continue
                             ↙ END      ↘ reflect
                                            ↓
                                      needs_research
                              ↙ END  ↓ generate  ↘ research_critique
                                         ↑               ↓
                                         └───────────────┘
```

### Exit Conditions
| Condition | Where | Description |
|---|---|---|
| `revision >= max_revisions` | `should_continue` | Hard ceiling — always stops |
| `revision < min_revisions` | `should_continue` | Forces minimum cycles (NB3) |
| `is_satisfied = True` | `should_continue` + `needs_research` | Quality gate — early exit |

---

##  Setup

### 1.Install UV to Manage Python Projects

[UV](https://docs.astral.sh/uv/) is a python project manager that replaces pip, poetry, pyenv, and more. It's 10-100x faster than pip and I recommend using it for all of your python projects.

For MacOS it's easiest to install with homebrew:

```bash
brew install uv
```

For MacOS and Linux you can also run the following curl command:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
 ```

For Windows using irm:

```bash
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

There are several other ways to install uv. For more information, see the uv [documentation](https://docs.astral.sh/uv/getting-started/installation/).

### 2. Clone the repo
```bash
git clone https://github.com/your-username/LangGraph-Essay-Writer.git
cd LangGraph-Essay-Writer
```

### 3. Install dependencies
```bash
uv sync
```

### 3. Configure environment variables
```bash
cp .env.example .env
# Edit .env and add your API keys
```

### 4. Run any notebook
```bash
python notebook_1_basic/essay_writer_basic.py
python notebook_2_with_reasoning/essay_writer_reasoning.py
python notebook_3_react_sources/essay_writer_react.py
```

---

##  Required API Keys

| Key | Where to get |
|---|---|
| `GROQ_API_KEY` | [console.groq.com](https://console.groq.com) |
| `TAVILY_API_KEY` | [tavily.com](https://tavily.com) |

---

##  Models Used

| Model | Used for | Notes |
|---|---|---|
| `llama-3.3-70b-versatile` | All nodes (NB1) | Fast, general purpose |
| `llama-3.1-8b-instant` | Writing & research (NB2, NB3) | Lightweight, fast |
| `qwen/qwen3-32b` | Reflection/critique (NB2, NB3) | Deep reasoning |

---

##  Key Concepts

**Why two models?**
The writer model needs speed; the reflection model needs deep reasoning. Using a reasoning model only for critique gives quality without paying the cost on every node.

**Why ReAct for research?**
Fixed queries (`max_results=3`) always run the same number of searches. A ReAct agent decides how many searches are needed based on what it finds — more autonomous and efficient.

**Why `needs_research` router?**
Not every critique needs new information. If the feedback is "improve your writing style", running another search wastes API calls. The router detects whether the critique is informational or stylistic.

**Why `min_revisions`?**
The reasoning model can be too lenient and say `FINISH` after one draft. `min_revisions` guarantees at least N real improvement cycles before allowing early exit.
