Peter Olayiwola

MSSE 601 – Software Engineering Fundamentals Fall 1 2026

Week owned: Week 4 – User Interface Design

October 4, 2026

# Portfolio Decision Record

Confirm Availability When Fault Codes Conflict

### 1. Context - What situation forced a decision, and what constraints applied?

Golden Bike Shop’s return workflow required technicians to inspect a bike and choose Available or Maintenance. The remaining gap was a conflicting-signal case: a technician could select Available while active motor fault codes existed. As Week 4 deliverable owner and Key User Journeys Lead, I was responsible for aligning Journey 3 with Screen 4. FR-03 excluded unavailable bikes from rental results; a status choice therefore needed to account for diagnostic evidence.

### 2. Options - What genuine alternatives were considered?

Option A – Rely on inspection and the technician’s explicit status selection, without an additional confirmation for active fault codes. This kept check-in faster and simpler but left the conflicting-signal case without an explicit system safeguard.

Option B – Require confirmation when Available is selected while active telemetry fault codes exist. This added an interruption but required staff verification before restocking. These alternatives describe retaining the workflow without that added check versus adopting the refinement recorded in Section 6, Entry 2; the log does not record a separate formal debate between them.

### 3. Decision - What was chosen, and what did I contribute?

I chose the required confirmation in Option B and incorporated it into Journey 3’s “Unflagged Damage Safety Check.” When a technician selects Available while active motor fault codes exist, the system prompts verification before restocking. Section 6, Entry 2 names me as owner of this change. It extends the team’s inspection-and-status-selection decision in Section 5, Decision 3 with a specific safeguard I drove.

### 4. Reasoning -Which requirement, risk, or quality attribute decided the choice?

FR-03 required unavailable bikes to be excluded from rental results. A technician’s selection and active diagnostic faults can contradict one another; silently accepting that selection risks inaccurate availability. Confirmation makes the conflict explicit at the point of action. I prioritised error prevention and informed staff control over the shortest check-in path.

Week 3 FR-06/NFR-03 separately required stale telemetry to prevent rental. A confirmation must not be interpreted as permission to bypass that restriction.

### 5. Consequences -What did the choice cost, and what would I revisit?

The choice adds a modal interaction and a confirmation path to implement and test. Staff must pause when Available conflicts with active faults, slowing those returns. Confirmation also has limits: repeated warnings can encourage routine dismissal, and acknowledgment alone does not prove a bike is safe. No measured implementation cost or successful test result is recorded.

I would revisit which fault severities should block availability, who may override them, and what evidence verification requires. I would test both paths: normal returns proceed without the extra prompt; conflicting status and fault data trigger it. Week 7, Section 3.5 also calls for checking that Maintenance bikes stay unavailable. These are verification needs, not claimed test passes.

### Evidence and ownership

Week owned: Week 4 – User Interface Design. Evidence: Week 4 UI Design, Section 7 names me as deliverable owner; Section 1, Journey 3 specifies inspection, explicit status selection, and fault-code confirmation; Section 6, AI Use Record Entry 2 names me as owner of that refinement; Section 2, Screen 4 and Section 5, Decision 3 document the workflow, alternatives, choice, and trade-off.

Requirements reference: Week 3 Requirements Specification, FR-03 (rental eligibility) and FR-06/NFR-03 (stale telemetry). These requirements provide the constraints for the Week 4 design.

AI contribution: Gemini 1.5 Pro supported the Week 4 user-journey gap analysis. I added explicit failure/error cases and confirmation when Available conflicts with active telemetry fault codes, as recorded in Section 6, Entry 2. ChatGPT assisted with drafting and editing this record.
