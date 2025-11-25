# thesis-agent-system
Repo for the thesis test agents


Nice, we’re graduating from sandbox to “actual thesis rig” now. 🧪

Let’s design a thesis-agent-system repo that is:
	•	built around coordination / communication experiments
	•	clean enough for ADHD brain
	•	structured enough to write up in your methodology chapter later

I’ll give you:
	1.	The repo structure
	2.	What goes in each folder (in plain English)
	3.	Minimal starter files so it actually runs
	4.	How it fits with Heptabase & your playground

⸻

1. High-level idea

You’ll have two repos:
	•	langgraph-playground → learning + tiny patterns
	•	thesis-agent-system → serious experiments you’ll report in the thesis

thesis-agent-system is organised around experiments, not just code.

Think:

“I want to compare supervisor vs autonomous routing”
→ that’s an experiment folder with config, code, and results.

⸻

2. Proposed repo layout

Here’s the structure we’ll aim for:

thesis-agent-system/
  .venv/                  # local only, not committed
  .gitignore
  README.md
  requirements.txt

  src/
    core/
      state_schema.py
      tools.py
      llm_client.py
      registry.py
    graphs/
      base_graph.py
      supervisor_graph.py
      autonomous_graph.py
      structured_comm_graph.py
      freeform_comm_graph.py
    agents/
      supervisor.py
      worker.py
      router.py
      critic.py

  experiments/
    coord_supervisor_vs_autonomous/
      config.yaml
      run.py
      analysis.ipynb
      results/
        raw_runs.jsonl
        metrics.csv

    comm_structured_vs_freeform/
      config.yaml
      run.py
      analysis.ipynb
      results/
        raw_runs.jsonl
        metrics.csv

    memory_on_vs_off/
      config.yaml
      run.py
      analysis.ipynb
      results/
        raw_runs.jsonl
        metrics.csv

  evaluation/
    metrics.py
    logging_utils.py
    plotting.py

  data/
    tasks/
      tasks_coordination.json
      tasks_communication.json
      tasks_memory.json

  scripts/
    run_all_experiments.py
    summarize_results.py

  notes/
    design_decisions.md
    assumptions.md

We’ll keep it lean. You can add depth later.

⸻

3. What each piece is for (non-technical English)

src/core/

Reusable building blocks:
	•	state_schema.py
Defines the shared state structure for your graphs
(e.g. {"task": str, "messages": list, "memory": dict, "metrics": dict}).
	•	tools.py
Python tools your agents can call (API calls, data lookups, etc.).
	•	llm_client.py
Wrapper around OpenAI / Anthropic so you can easily swap models.
	•	registry.py
Optional: a small central place to fetch graphs/agents by name.

⸻

src/graphs/

Different graph shapes to test:
	•	base_graph.py – common wiring helpers
	•	supervisor_graph.py – supervisor routes tasks
	•	autonomous_graph.py – agent self-routes using LLM
	•	structured_comm_graph.py – JSON/schema-based messaging
	•	freeform_comm_graph.py – natural language messages

These correspond directly to your experimental conditions.

⸻

src/agents/

Definitions of different agent roles:
	•	supervisor.py – decides who does what
	•	worker.py – executes tasks
	•	router.py – contains routing logic if not using a full supervisor
	•	critic.py – evaluates outputs / proposes fixes

You can import these into different graphs for different experiments.

⸻

experiments/

Each subfolder = one research question.

Example: coord_supervisor_vs_autonomous/
	•	config.yaml
Defines:
	•	which graphs to compare
	•	which tasks file to use
	•	number of runs, temperature, etc.
	•	run.py
Orchestrates:
	•	load config
	•	run both graph variants over N tasks
	•	log raw traces + metrics to results/
	•	analysis.ipynb
Jupyter notebook for:
	•	inspecting metrics
	•	simple plots
	•	quick sanity checks
	•	results/
	•	raw_runs.jsonl – per-run traces/outputs
	•	metrics.csv – per-run metrics like accuracy, latency, misroutes

Every experiment you describe in the thesis gets its own folder.

⸻

evaluation/

Centralized evaluation logic:
	•	metrics.py – how you compute:
	•	coordination efficiency
	•	misrouting rate
	•	success / failure
	•	etc.
	•	logging_utils.py – helpers to write JSONL logs, timestamped runs, etc.
	•	plotting.py – optional: for turning metrics into charts.

⸻

data/tasks/

Task definitions:
	•	tasks_coordination.json – tasks for routing experiments
	•	tasks_communication.json – tasks where comm style matters
	•	tasks_memory.json – multi-step tasks where memory/history matters

Each JSON entry could be something like:

{
  "id": "task_001",
  "input": "User wants to book flights and hotels",
  "expected_outcome_type": "multi_step_plan"
}


⸻

scripts/

General utilities:
	•	run_all_experiments.py – loops over experiments/*/run.py
	•	summarize_results.py – aggregates metrics across experiments

⸻

notes/

Lightweight notes that are specific to this repo:
	•	design choices (e.g. “Why this state schema?”)
	•	assumptions for evaluation
	•	TODOs directly tied to the code

Richer conceptual notes still live in Heptabase.

⸻

4. Minimal starter files (so it’s not just an empty skeleton)

You can scaffold this quickly.

In terminal:

mkdir thesis-agent-system
cd thesis-agent-system
mkdir -p src/core src/graphs src/agents experiments evaluation data/tasks scripts notes
python3 -m venv .venv
source .venv/bin/activate
pip install langgraph langchain openai
pip freeze > requirements.txt

Create .gitignore:

.venv/
__pycache__/
*.pyc
.ipynb_checkpoints/
.env

src/core/state_schema.py (super minimal)

from typing import TypedDict, List, Dict, Any


class AgentState(TypedDict, total=False):
    task: str
    messages: List[Dict[str, Any]]
    memory: Dict[str, Any]
    metrics: Dict[str, Any]

src/graphs/supervisor_graph.py (sketch)

from langgraph.graph import StateGraph, END
from src.core.state_schema import AgentState
from src.agents.supervisor import supervisor_node
from src.agents.worker import worker_node


def build_supervisor_graph():
    graph = StateGraph(AgentState)

    graph.add_node("supervisor", supervisor_node)
    graph.add_node("worker", worker_node)

    graph.set_entry_point("supervisor")
    graph.add_edge("supervisor", "worker")
    graph.add_edge("worker", END)

    return graph.compile()

src/agents/supervisor.py

from typing import Dict
from src.core.state_schema import AgentState


def supervisor_node(state: AgentState) -> AgentState:
    # TODO: real routing logic later
    messages = state.get("messages", [])
    messages.append({"role": "supervisor", "content": "Routing to worker"})
    state["messages"] = messages
    return state

src/agents/worker.py

from typing import Dict
from src.core.state_schema import AgentState


def worker_node(state: AgentState) -> AgentState:
    messages = state.get("messages", [])
    messages.append({"role": "worker", "content": "Did the thing"})
    state["messages"] = messages
    return state

experiments/coord_supervisor_vs_autonomous/config.yaml (very rough)

name: coord_supervisor_vs_autonomous
graphs:
  - type: supervisor
  - type: autonomous
tasks_file: data/tasks/tasks_coordination.json
num_runs: 20
llm:
  model: gpt-4.1-mini
  temperature: 0.2
logging:
  output_dir: experiments/coord_supervisor_vs_autonomous/results

experiments/coord_supervisor_vs_autonomous/run.py

import json
from pathlib import Path
import yaml
from datetime import datetime

from src.graphs.supervisor_graph import build_supervisor_graph
# from src.graphs.autonomous_graph import build_autonomous_graph   # later

CONFIG_PATH = Path(__file__).with_name("config.yaml")


def load_config():
    with open(CONFIG_PATH, "r") as f:
        return yaml.safe_load(f)


def load_tasks(path: str):
    with open(path, "r") as f:
        return json.load(f)


def main():
    config = load_config()
    tasks = load_tasks(config["tasks_file"])

    supervisor_app = build_supervisor_graph()
    # autonomous_app = build_autonomous_graph()

    results_dir = Path(config["logging"]["output_dir"])
    results_dir.mkdir(parents=True, exist_ok=True)
    raw_runs_path = results_dir / f"raw_runs_{datetime.now().isoformat()}.jsonl"

    with raw_runs_path.open("w") as f:
        for task in tasks[: config["num_runs"]]:
            state = {"task": task["input"], "messages": []}
            result = supervisor_app.invoke(state)
            record = {
                "graph": "supervisor",
                "task_id": task["id"],
                "input": task["input"],
                "result": result,
            }
            f.write(json.dumps(record) + "\n")


if __name__ == "__main__":
    main()

Now you can run:

python experiments/coord_supervisor_vs_autonomous/run.py

and you’ve got your first real experiment pipeline stubbed.

⸻

5. How this lines up with Heptabase & your process

For each experiment folder (e.g. coord_supervisor_vs_autonomous):
	•	In Heptabase Thesis Experiments board:
	•	Create a card with:
	•	research question
	•	link to config.yaml and run.py
	•	metrics you’ll compute
	•	In LangGraph Learning Map:
	•	Pattern cards for each graph shape (supervisor_graph, autonomous_graph)
	•	Code Gallery cards linking to src/graphs/...
	•	In Concept Clusters board:
	•	Papers that motivate this experiment sit under Coordination / Communication
	•	You explicitly link them to the experiment card

This makes your thesis story:

“Literature says X →
I operationalized that as graphs A vs B →
I evaluated them using metrics M →
Here are the results.”

Very examiner-friendly.

⸻

To take this further, next step would be:
	•	writing a README that explains your experiments in thesis language
	•	adding evaluation/metrics.py with a couple of concrete metrics
	•	setting up a second graph (e.g. autonomous) so Experiment 1 actually compares two systems

But with this layout, you’ve already got a solid skeleton that matches your research, your Heptabase maps, and your ADHD-friendly “one experiment = one folder = one card” style.
