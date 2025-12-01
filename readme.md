# Circle of Care Capstone

Circle of Care is an AI-driven family care coordination platform designed to support safe, compassionate, and proactive care for loved ones. The system leverages multi-agent collaboration and clinical safety protocols to automate routine tasks, provide timely notifications, and enhance engagement between family, staff, and patients.

## Project Overview
- **Purpose:** Streamline communication and safety checks for family care using AI agents and scenario-driven workflows.
- **Key Features:**
  - Medication safety checks
  - Nurse status updates and notifications
  - Visit planning and activity suggestions
  - Multi-agent orchestration (root, watchdog, coordinator, engagement agents)
  - Integration with facility logs and family notification systems

## Competition Details
This project was developed for the Kaggle Agents Intensive Capstone Competition:
- [Agents Intensive Capstone Project on Kaggle](https://www.kaggle.com/competitions/agents-intensive-capstone-project)
- [Circle of Care Capstone Submission Writeup](https://www.kaggle.com/competitions/agents-intensive-capstone-project/writeups/circle-of-care)

The challenge focused on building robust, multi-agent systems to address real-world care scenarios, emphasizing safety, engagement, and automation.

## Learning Intensive
The project began as part of the Kaggle 5-Day Agents Learning Intensive:
- [Kaggle 5-Day Agents Learning Guide](https://www.kaggle.com/learn-guide/5-day-agents)

## Scenario Logs
Explore real-world scenarios and agent interactions:
- [Scenario 1: Day 1 Baseline Check](scenarioLogs/LogFromScenario1.md)
- [Scenario 2: Nurse Status Update](scenarioLogs/LogFromScenario2.md)
- [Scenario 3: Visit Planning](scenarioLogs/LogFromScenario3.md)
- [Scenario 4: Additional Scenario](scenarioLogs/LogFromScenario4.md)

## Writeup
For a detailed technical and design overview, see:
- [Project Writeup](scenarioLogs/LogFromScenario4.md)

## Diagram
```mermaid
flowchart TD
    %% Define Styles
    classDef actor fill:#f9f,stroke:#333,stroke-width:2px;
    classDef root fill:#ff9,stroke:#f66,stroke-width:2px,color:black;
    classDef specialist fill:#9cf,stroke:#333,stroke-width:2px,color:black;
    classDef tool fill:#eee,stroke:#333,stroke-width:1px,stroke-dasharray: 5 5;
    classDef data fill:#dfd,stroke:#333,stroke-width:2px;

    %% Actors
    Family([👤 Family Member]):::actor
    Nurse([🏥 Facility Nurse]):::actor

    %% Root Orchestrator
    Root{{"🤖 Circle of Care\n(Root Orchestrator)"}}:::root

    %% Connections to Root
    Family <-->|Natural Language Queries| Root
    Nurse <-->|Status Updates| Root

    %% Specialist Agents
    subgraph Specialists ["Specialist Agent Layer"]
        direction LR
        Watchdog["🐕 Watchdog Agent\n(Clinical Safety)"]:::specialist
        Engagement["🎨 Engagement Agent\n(Quality of Life)"]:::specialist
        Coordinator["📋 Coordinator Agent\n(Staff Liaison)"]:::specialist
        Liaison["🤝 Family Liaison\n(Support & Requests)"]:::specialist
    end

    %% Routing
    Root -->|Safety/Meds| Watchdog
    Root -->|Visits/Activities| Engagement
    Root -->|Nurse Logs| Coordinator
    Root -->|Chat/Requests| Liaison

    %% Tools & Data Access
    subgraph Tools ["Tooling & Capabilities"]
        direction TB
        T_MedCheck[("💊 verify_medication_safety")]:::tool
        T_Visit[("🗓️ schedule_family_visit")]:::tool
        T_Notify[("🔔 send_family_notification")]:::tool
        T_Notes[("📝 log_nurse_update")]:::tool
    end

    %% Data Store
    DB[("🗄️ Facility Database\n(Patient Profile, Meds, Notes)")]:::data
    Memory[("🧠 Long-Term Memory\n(State Tracking)")]:::data

    %% Agent to Tool Connections
    Watchdog --> T_MedCheck
    Engagement --> T_Visit
    Coordinator --> T_Notes
    Coordinator --> T_Notify
    Liaison --> T_Notify

    %% Tool to Data Connections
    T_MedCheck <--> DB
    T_Visit <--> DB
    T_Notes <--> DB
    
    %% Memory Access
    Watchdog <-->|Compare Day 1 vs Day 2| Memory
```

## License
See the `google-cloud-sdk/LICENSE` for SDK licensing details.

---
For questions or contributions, please open an issue or contact the project owner.

