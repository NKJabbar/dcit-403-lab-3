# FSM Diagram (Rescue/Response Agent)

```mermaid
stateDiagram-v2
    [*] --> IDLE

    IDLE --> ASSESSING: FIRE_ALERT / MEDICAL_ALERT
    ASSESSING --> RESPONDING: threat_assessed + dispatch
    RESPONDING --> RESCUING: VICTIM_LOCATED

    RESPONDING --> RESPONDING: OBSTACLE_DETECTED / reroute
    RESCUING --> RESCUING: OBSTACLE_DETECTED / reroute

    RESPONDING --> IDLE: AREA_SECURED / mission_complete
    RESCUING --> IDLE: AREA_SECURED / victim_evacuated

    IDLE --> RECHARGING: BATTERY_LOW
    ASSESSING --> RECHARGING: BATTERY_LOW
    RESPONDING --> RECHARGING: BATTERY_LOW
    RESCUING --> RECHARGING: BATTERY_LOW
    RECHARGING --> IDLE: BATTERY_OK
```

## Notes

- `FIRE_ALERT` and `MEDICAL_ALERT` are external sensor-triggered events.
- `OBSTACLE_DETECTED` is a reactive self-loop while maintaining mission state.
- Battery events preempt all mission states to preserve operational readiness.
