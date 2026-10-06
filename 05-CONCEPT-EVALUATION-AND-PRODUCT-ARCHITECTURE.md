# Pugh Chart – Scribbling Bot

**Datum / Reference Concept:** Differential-Drive Scribbling Bot

# Pugh Chart – Scribbling Bot

| Criteria | Design 1 (Datum) | Design 2 | Design 3 | Design 4 |
|---|:---:|:---:|:---:|:---:|
| Cost | 0 | + | - | + |
| Ease of fabrication | 0 | + | - | 0 |
| Ease of use | 0 | + | - | + |
| Pattern variety | 0 | 0 | + | + |
| Drawing accuracy | 0 | - | + | + |
| Portability | 0 | + | - | 0 |
| Safety | 0 | + | - | 0 |
| Component availability | 0 | + | - | + |
| **Total (+)** | **0** | **5** | **1** | **4** |
| **Total (-)** | **0** | **1** | **6** | **0** |
| **Net Score** | **0** | **+4** | **-5** | **+4** |

### Legend

- `+` = Better than the datum
- `0` = Same as the datum
- `-` = Worse than the datum

### Legend

- `+` = Better than the datum
- `0` = Same as the datum
- `-` = Worse than the datum

### Conclusion

The **Pendulum Scribbler** scores highest in the basic Pugh evaluation because it is economical, relatively simple, and easy to fabricate.

The **Rotating Turntable** provides better pattern variety, control, drawing stability, and demonstration value, although it is slightly more complex and expensive.

**Selected concept:** 

# 5.1 Justification for the Scores Given

## Design 1 — Datum

| Objective | Score Allocated | Justification for the Score |
|---|---:|---|
| Safety | 0 | Datum |
| Ease of use | 0 | Datum |
| Portability | 0 | Datum |
| Use of standard components | 0 | Datum |
| Cost | 0 | Datum |

---

## Design 2

| Objective | Score Allocated | Justification for the Score |
|---|---:|---|
| Safety | +9 | Safer due to simpler and more stable movement with fewer exposed moving parts. |
| Ease of use | +7 | Simple operation and fewer adjustments are required during use. |
| Portability | +5 | Compact and lightweight construction makes it easier to move. |
| Use of standard components | 0 | Uses components that are comparable to those used in the datum design. |
| Cost | 0 | Expected cost is approximately the same as the datum design. |

---

## Design 3

| Objective | Score Allocated | Justification for the Score |
|---|---:|---|
| Safety | -9 | More moving components and greater mechanical complexity increase the possibility of unsafe operation. |
| Ease of use | -7 | Requires more setup, adjustment and control compared with the datum. |
| Portability | -5 | Larger and heavier construction makes transportation more difficult. |
| Use of standard components | -6 | Requires more specialized components and mechanisms. |
| Cost | -6 | Additional motors, mechanisms and structural components increase the overall cost. |

---

## Design 4

| Objective | Score Allocated | Justification for the Score |
|---|---:|---|
| Safety | 0 | Safety is considered comparable to the datum design. |
| Ease of use | -7 | The mechanism requires more manual setup and adjustment before operation. |
| Portability | 0 | Portability is approximately comparable to the datum. |
| Use of standard components | -6 | Requires some specialized or custom-fabricated components. |
| Cost | 0 | Expected cost is approximately the same as the datum design. |

# 5.2 Selected Design

## Selected Concept: Rotating Turntable Scribbler

The rotating turntable scribbler was selected as the final concept after comparing the proposed designs using safety, ease of use, portability, use of standard components, cost, pattern variety, and ease of fabrication.

The selected design consists of a rotating drawing platform and a radially movable pen mechanism. A DC geared motor rotates the platform, while a second motor controls the radial movement of the pen through a rack-and-pinion mechanism. A spring-loaded pen holder maintains consistent contact between the pen and paper.

The design provides a good balance between **cost, mechanical simplicity, controllability, and pattern variety**, making it suitable for a first-semester engineering project. Standard and easily available components are used wherever possible to reduce cost and simplify fabrication.

### Key Reasons for Selection

- Economical and uses readily available components
- Moderate mechanical complexity
- Easy to fabricate and assemble
- Provides controlled and repeatable patterns
- Allows variation in pattern size and density
- Demonstrates mechanical, electrical, and programming concepts
- Suitable for a compact and portable prototype

**Final Selected Concept: **

# 5.3 Product Architecture – Scribbling Bot

The scribbling bot is divided into five major functional modules:
Mechanical System, Electrical System, Control System, Drawing System, and Structural System.

```text
                         SCRIBBLING BOT
                              │
             ┌────────────────┼────────────────┐
             │                │                │
             ▼                ▼                ▼
      MECHANICAL          ELECTRICAL        CONTROL
        SYSTEM              SYSTEM           SYSTEM
             │                │                │
       ┌─────┼─────┐     ┌────┼────┐      ┌───┼────┐
       │     │     │     │    │    │      │   │    │
       ▼     ▼     ▼     ▼    ▼    ▼      ▼   ▼    ▼
   Turntable Rack & Pen   Battery Motor  Arduino Pattern Start/
   Mechanism Pinion Holder Supply Driver Controller Control Stop
       │        │    │
       │        │    └── Spring Mechanism
       │        └─────── Pen Carriage
       └──────────────── Rotating Platform

                              │
                              ▼
                       DRAWING SYSTEM
                              │
                    ┌─────────┴─────────┐
                    │                   │
                    ▼                   ▼
              Paper Surface       Pen Movement
                    │                   │
                    └─────────┬─────────┘
                              ▼
                    CONTROLLED PATTERN
```

## 5.4 FUNCTION CLUSTERING

<img width="1536" height="1024" alt="function-cluster" src="https://github.com/user-attachments/assets/b448d19e-8dd6-47fd-a75d-66698ecc917e" />

# 5.5 INTERACTION BETWEEN SUBSYSTEMS
##  Subsystem List

| Sl. No. | Subsystem | Main Components |
|---:|---|---|
| 1 | Control and Pattern Generation | Arduino, Motor Driver, Control Program |
| 2 | Drawing and Motion System | DC Geared Motors, Turntable, Rack & Pinion, Pen Holder |
| 3 | Power, Sensing and Safety System | Battery, Switch, Limit Switches, Wiring |

# Activity 3: Interaction Details

## Interaction Between Subsystem 1 and Subsystem 2

| Type | Subsystem 1 | Subsystem 2 |
|---|---|---|
| **Spatial** | Control unit connected to motor driver | Motors and pen mechanism connected to the control system |
| **Data** | Sends speed, direction and pattern commands | Receives movement and speed commands |
| **Material** | Control wires and signal connections | Motors, motor driver and mechanical linkages |

### Interaction Details

- The control system generates the required scribbling pattern.
- It sends speed, direction and movement commands to the drawing and motion system.
- The drawing and motion system converts these commands into physical movement of the turntable and pen.

## Interaction Between Subsystem 2 and Subsystem 3

| Type | Subsystem 2 | Subsystem 3 |
|---|---|---|
| **Spatial** | Motors and pen mechanism mounted on the mechanical structure | Battery, switches and safety components connected to the system |
| **Data** | Receives power and operational feedback | Provides power and safety status |
| **Material** | Motors, pen holder, rack-and-pinion mechanism and turntable | Battery, wires, switch and limit switches |

### Interaction Details

- The drawing and motion system receives electrical power from the power system.
- The power system supplies the required voltage and current to the motors and controller.
- Safety components such as limit switches can provide feedback when the pen reaches its operating limit.

## Interaction Between Subsystem 3 and Subsystem 1

| Type | Subsystem 3 | Subsystem 1 |
|---|---|---|
| **Spatial** | Power supply and safety components connected to the controller | Controller connected to the power and safety system |
| **Data** | Sends power and safety/status information | Receives system status and controls operation |
| **Material** | Battery, switch, wires and limit switches | Arduino, motor driver and connecting wires |

### Interaction Details

- The power system supplies electrical power to the controller and motors.
- Safety components provide status information to the control system.
- The control system uses this information to start, stop or modify the operation when required.