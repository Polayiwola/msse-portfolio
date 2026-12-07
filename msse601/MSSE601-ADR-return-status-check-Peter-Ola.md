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

---

## MSSE 610 — December 7, 2026

Separate test assumptions from owner requirements: FR-22 workshop capacity

### 1. Context

In Week 6, I owned Sections 1–3 and coordinated the Inspection and Trace deliverable. FR-22 had developed from Week 4 story S-13 into the Week 5 workshop-capacity rule: preserve an owner-adjustable reserve, initially 25%, and accept bookings only in calendar months the owner has opened. Owner answers A18 and A23 supported that policy, but each store’s total daily bay hours remained unconfirmed. An AI-generated test assumed eight bay hours, making the missing capacity value look settled.

### 2. Options

Option A — Treat eight bay hours as the requirement. This would give the boundary test an immediate numerical pass condition, but impose a capacity value the owner had not supplied.

Option B — Keep eight hours only as a labeled test fixture. Preserve the owner’s reserve policy, clarify its daily-capacity basis and leave actual store capacity pending owner confirmation.

### 3. Decision

I chose Option B. I rejected the eight-hour figure as an owner requirement and recorded it as a test assumption in my Week 6 AI Use Record. My proposed change W6-P06 clarified that the reserve is measured against the store’s total bay hours for that day, retained the calendar-month policy and left daily bay hours for the owner to confirm.

### 4. Reasoning

A percentage cannot determine a booking limit without a capacity denominator. The generated example exposed a gap; it did not establish the shop’s actual operating capacity. The Week 5 lecture required unsourced numbers to be labeled as assumptions, and Week 6 taught us to repair a requirement when a generated test invents missing information. This follows SWEBOK Chapter 1 §5.1 on reviewing invalid assumptions and lack of clarity, while §7.4 supports keeping the owner-adjustable policy tolerant of change.

### 5. Consequences

The choice adds an owner follow-up and requires capacity data, reserve configuration and boundary tests to stay aligned. It prevents us from claiming acceptance against the shop’s real capacity until that information is confirmed; the Week 6 tests were proposals, not executed tests. The Week 7 recommendation retains FR-22/Q06 despite half the budget and a launch four weeks earlier, so the uncertainty remains work to resolve rather than a saving. I would revisit daily capacity and the permitted adjustment range with the owner, then trace any approved change through scheduling and tests before launch.

### Evidence and ownership

* Week owned: Week 6. Inspection and Trace → Section 3: Tests That Expose Untestable Requirements, FR-22 entry. Team Records → Named Ownership (Peter Olayiwola), Requirements Change Log entry W6-P06, and AI Use Record → Peter Olayiwola → “Excerpt of what came back” and “Kept, changed or rejected, and why” document the eight-hour test assumption and requirement rewrite.

* Reflection: Week 6 Individual Reflection, §2 and the “FR-22 test number (8 bay hours)” decision row, dated November 29, first record this choice.

* Team communication: my November 29 Slack exchange with Carolann records coordination of inspection labels and the final submission check; it corroborates my integration role, not owner approval of capacity.

* Week 7 follow-through: Change Impact Analysis, §2 keeps FR-22/Q06; §8 identifies daily bay hours and the adjustment range as unresolved.

* AI contribution: Claude generated the boundary-test example; I kept the useful test logic, rejected eight hours as an owner figure and recorded the missing information. ChatGPT assisted with organizing this portfolio draft.
