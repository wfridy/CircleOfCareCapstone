### Problem Statement -- the problem you're trying to solve, and why you think it's an important or interesting problem to solve

The "Sandwich Generation" is currently facing an impossible balancing act: caring for aging parents in assisted living facilities while simultaneously raising their own children and managing full-time careers. In this high-pressure environment, critical information often falls through the cracks of fragmented healthcare systems. A medication order expires and isn't renewed; a parent stops participating in social activities due to a minor untreated ailment; a nurse notices a mood change but has no efficient way to update the extended family without playing phone tag.

During our research, social workers shared the "Zoloft Story": a resident's antidepressant prescription expired and simply fell off the facility's active medication list. Because the facility management software didn't flag "missing" items effectively, the family didn't realize until weeks later when they noticed a sharp decline in their parent's mental health. If they had been notified of the anomaly immediately, they could have intervened.

We built **Circle of Care** to solve this. It is not just another portal to check; it is an intelligent, proactive safety net.

### Why agents? -- Why are agents the right solution to this problem

Traditional software is reactive—it waits for a user to log in and query a database. However, the reality of elder care in America is one of fragmentation and resource constraints. Services provided by different carriers, programs, grants, and facilities do not necessarily put their information in the same system, and these systems are frequently not linked. Consequently, critical details often fall through the cracks. Furthermore, many elderly people cannot afford quality full-time care or a dedicated team to manage their complex needs.

Agents are the right solution because they act as an **intelligent, proactive safety net** that empowers families:

1. **Unifying Fragmented Data:** Agents bridge the gap between disconnected systems. They synthesize information that would otherwise remain siloed, acting as the dedicated "team" that families might not be able to afford.

2. **Empowerment & Advocacy:** By arming families with timely, actionable information (like a dropped medication alert), agents enable them to respond immediately and advocate effectively for their loved ones, rather than discovering issues too late.

3. **Proactive Monitoring:** We need a "Watchdog" that doesn't just display a list but *reasons* about it. An agent can compare today's state against long-term memory to detect anomalies that standard software would miss, ensuring safety protocols are followed.

4. **Enhancing Relationships:** By handling the logistical load and ensuring visits are contextually appropriate (e.g., checking for an "Arthritis Flare-up" before suggesting activities), agents enable families to have the best relationship possible, focusing on connection rather than management.

### What you created -- What's the overall architecture? 

Circle of Care is a hierarchical multi-agent system built using the **Google Gen AI Agent Development Kit (ADK)**. It serves as a centralized intelligence hub that bridges the gap between facility data and the family.

### Architecture

The system follows a **Hub-and-Spoke** pattern with one Orchestrator and four Specialist Agents:

1. **The Root Orchestrator:** The central interface. It receives natural language queries from family or staff (e.g., "How is Mom?", "Log a visit") and routes them to the correct specialist based on intent.

2. **The Watchdog (Clinical Safety Agent):** A highly conscientious agent responsible for the "Zoloft Scenario." It uses **Long-Term Memory** to establish a baseline of the patient's care plan. It runs daily checks to compare current meds against historical records, flagging dropped prescriptions or dangerous interactions (like duplicate therapy).

3. **The Engagement Coach (Quality of Life Agent):** A dynamic, creative agent. It optimizes visits by cross-referencing the patient's interests with their current physical condition to suggest safe, meaningful activities.

4. **The Coordinator (Staff Liaison):** Handles the flow of information from the facility. It analyzes nurse updates for sentiment and urgency, then drafts appropriate notifications for the family.

5. **The Family Liaison (Support Agent):** A warm, empathetic agent that handles general family inquiries and logs specific requests (e.g., dietary preferences) into the facility's notes.

### Data & State

The agents interact with a **Mock Facility Database** that tracks structured data: `PatientProfile`, `Medication`, `CalendarEvent`, and `FeedbackNote`. This allows the agents to read and write real-time state changes, such as a sudden change in condition from "Good" to "Arthritis Flare-up."

### Demo -- Show your solution 

Our prototype successfully handles a multi-day simulation demonstrating the "Safety Net" concept.

Scenario 1: The Safety Catch
On Day 1, the Watchdog agent established a baseline of the patient's medications. On Day 2, we simulated a facility error: "Zoloft" was dropped, and "Tylenol" was added alongside "Acetaminophen" (a dangerous duplicate therapy risk).

Result: The Watchdog detected the missing Zoloft by comparing the new list to its memory. It simultaneously flagged the duplicate therapy risk. It immediately sent a high-priority notification to the family urging them to contact the facility doctor.

Scenario 2: The Compassionate Update
A nurse logged a quick technical note: "Arthritis Flare-up, patient seems down."

Result: The Coordinator agent processed this raw data and sent a gentle, informative update to the family: "We wanted to let you know Grandma Sally is experiencing some joint pain today... she is resting comfortably." This kept the family informed without causing undue alarm.

Scenario 3: Context-Aware Visit Planning
A family member asked to schedule a visit and wanted activity ideas.

Result: The Engagement Coach didn't just list generic hobbies. It checked the live status from Scenario 2 ("Arthritis Flare-up"). It reasoned that playing cards (a known interest) requires dexterity, so it filtered that out. Instead, it suggested: "Since Mom is experiencing an Arthritis Flare-up... listening to some Classical Music or looking through old Photo Albums together would be wonderful, calming activities."

Scenario 4: Closing the Loop
The family chatted with the Family Liaison to check in and requested: "Please tell the staff she prefers herbal tea."

Result: The agent confirmed the request was logged to the care team's specific "Dietary" notes, reassuring the family that their voice was heard.

### The Build -- How you created it, what tools or technologies you used.

We utilized the **Google Gen AI Agent Development Kit (ADK)** as the core framework for this project.

* **Models:** We used **Gemini 2.5 Flash-Lite** for all agents. Its speed and reasoning capabilities allowed for low-latency routing and complex clinical logic checks.

* **Tooling:** We built custom Python tools to simulate API connectivity:

  * `fetch_medication_list` / `verify_medication_safety` for clinical data.

  * `schedule_family_visit` / `get_patient_interests` for social data.

  * `send_family_notification` to simulate push alerts.

* **Memory & State:** We used the ADK's `InMemorySessionService` and `InMemoryMemoryService` to maintain context across the multi-turn conversations and simulation days.

* **Deployment:** The final agent architecture was containerized and configured for deployment to **Google Cloud Agent Engine**, ensuring it can scale to handle multiple families and facilities.

### If I had more time, this is what I'd do

While this prototype demonstrates the core "Safety Net" logic, future iterations would focus on deep integration and accessibility:

1. **FHIR Integration:** I would replace the mock database with real-world interoperability standards (FHIR) to connect with actual Electronic Health Record (EHR) systems like Epic or Cerner.

2. **Voice Interface:** Many seniors struggle with text interfaces. I would add a voice modality to the *Family Liaison* agent, allowing the resident to speak directly to the system ("Tell my daughter I'm okay").

3. **Wearable Data:** Integrating data from wearables (Apple Watch/Fitbit) would allow the *Watchdog* to monitor real-time vitals (heart rate, sleep quality) and correlate them with medication changes.

4. **Multi-Modal Analysis:** I would enhance the *Coordinator* agent to process images, allowing a nurse to upload a photo of a wound or a meal to generate more detailed updates for the family.