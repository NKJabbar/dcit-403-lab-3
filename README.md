# Lab 3: Goals, Events, and Reactive Behavior

This submission models an emergency-response agent that pursues rescue and response goals while reacting to internal and external events.

## Deliverables

- **FSM diagram:** `FSM_DIAGRAM.md`
- **Python implementation:** `lab3_agent.py`
- **Execution trace:** `execution_trace.txt`

## What Was Improved

- Added explicit incident context (`current_incident`, `incident_priority`) so decisions remain tied to the active mission segment.
- Added communication-focused behavior (`COMMS[...]`) to represent coordination with command, medical, navigation, and operations channels.
- Added sensor-report validation (missing `type`, invalid severity range).
- Added a small internal validation suite (`run_validation_suite`) for functional confidence.

## How to Run

```bash
python3 lab3_agent.py
```

To regenerate the execution trace:

```bash
python3 lab3_agent.py > execution_trace.txt
```

To run validation checks:

```bash
python3 -c "from lab3_agent import run_validation_suite; print(run_validation_suite())"
```

