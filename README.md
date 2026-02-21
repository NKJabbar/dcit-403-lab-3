# Lab 3: Goals, Events, and Reactive Behavior

This repository implements a small emergency-response agent that demonstrates how
explicit goals and a finite-state machine (FSM) drive reactive behavior when
sensor events arrive.

## Deliverables

- **FSM diagram:** `FSM_DIAGRAM.md`
- **Python implementation:** `lab3_agent.py`
- **Execution trace:** `execution_trace.txt`

## Summary

The agent pursues rescue-oriented goals while reacting to events such as fires,
medical alerts, obstacles, victim sightings, area-secured notices, and battery
status changes. Key features:

- Goal list and logging of goals at startup
- Sensor report validation and severity normalization
- Explicit incident context (`current_incident`, `incident_priority`)
- Communication hooks (`COMMS[...]`) to simulate inter-team messaging
- FSM implemented in `react()` with states: IDLE, ASSESSING, RESPONDING,
	RESCUING, RECHARGING

## How to Run

Run the demo scenario (prints execution trace):

```bash
python3 lab3_agent.py
```

Save the execution trace to a file:

```bash
python3 lab3_agent.py > execution_trace.txt
```

Run the lightweight validation suite:

```bash
python3 -c "from lab3_agent import run_validation_suite; print(run_validation_suite())"
```

## Viewing the FSM Diagram

`FSM_DIAGRAM.md` contains a Mermaid state diagram. Options to view it visually:

- In VS Code: install the **Mermaid** extension (`mermaidchart.vscode-mermaid-chart`) or
	**Mermaid Preview** (`vstirbu.vscode-mermaid-preview`) and open the Markdown preview.
- On GitHub: view `FSM_DIAGRAM.md` in the web UI (GitHub
	renders Mermaid diagrams in Markdown).
- If you cannot install extensions, generate an SVG with the Mermaid CLI:

```bash
npm install -g @mermaid-js/mermaid-cli
# extract the mermaid block into fsm.mmd, then:
mmdc -i fsm.mmd -o fsm.svg
```

## Files

- `lab3_agent.py` – agent implementation and demo runner
- `FSM_DIAGRAM.md` – Mermaid-formatted state diagram
- `execution_trace.txt` – sample output from the demo run


