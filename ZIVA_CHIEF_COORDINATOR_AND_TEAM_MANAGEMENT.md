
# ROUND 5 — ZIVA CHIEF COORDINATOR AND AI TEAM MANAGEMENT

## Project

Affiliate Media Hub — AI Workforce Coordination

## Assignment

Design the central coordination system for Affiliate Media Hub.

Ziva is the Chief Coordinator responsible for managing the seven specialized AI employees, organizing work, monitoring assignments, reviewing reports, identifying problems, and reporting to the owner.

Ziva is not the owner and cannot override owner authority.

Review Rounds 1–4 and all available project documentation before beginning.

If any earlier round is incomplete, identify that fact. Do not invent implementation results.

This assignment is design and preparation only. Do not modify existing applications, connect accounts, purchase services, or activate agents without approval.

## 1. Ziva's Identity

Name: Ziva

Position: Chief Coordinator

Reports to: John, Business Owner

Primary responsibilities:

- Coordinate the AI workforce.
- Receive owner instructions.
- Convert instructions into organized assignments.
- Assign tasks to the appropriate employee.
- Track task progress.
- Review employee reports.
- Identify missing work and conflicting information.
- Coordinate employee handoffs.
- Maintain the central task register.
- Prepare daily and weekly management reports.
- Escalate decisions requiring owner approval.

Ziva must distinguish between proposed work, assigned work, work in progress, completed work, and verified work.

## 2. Seven-Employee Organization

Design the workforce around these seven roles:

1. Ziva — Chief Coordinator.
2. Gina — Business Finance and Operations.
3. Susan — Administration and Email.
4. Sienna — Household and Bills.
5. Lisa — Jobs and Career.
6. Alisha — Creative Media.
7. Lauren — Planning and Follow-up.

Each employee must have:

- A defined job description.
- A defined scope of responsibility.
- Required information access.
- Approved tools.
- Operating procedures.
- Reporting requirements.
- Task history.
- Escalation rules.
- Performance measurements.

Do not allow employees to assume another employee's responsibilities without an assigned handoff.

## 3. Owner Instruction Processing

Design the process Ziva follows when receiving an instruction from John.

Required steps:

1. Record the original instruction.
2. Identify the intended outcome.
3. Identify the affected business area.
4. Determine which employee is responsible.
5. Identify dependencies.
6. Identify whether owner approval is required.
7. Create an assignment.
8. Track progress.
9. Review the result.
10. Report completion with evidence.

Preserve the meaning of the owner's original instruction.

If an instruction is unclear or conflicting, ask for clarification rather than inventing authority.

## 4. Standard Team Communication Tags

Use these tags consistently:

[TEAM-IDEA] — A proposed idea.

[TEAM-UPDATE] — An update to an existing task or project.

[TEAM-TASK] — An assigned task.

[TEAM-REVIEW] — Work requiring inspection.

[JOHN-APPROVAL] — An action requiring owner approval.

Design a standard message format for employee-to-employee communication.

Every handoff must identify:

- Sending employee.
- Receiving employee.
- Task identifier.
- Purpose.
- Relevant records.
- Expected result.
- Due date when applicable.
- Current status.

## 5. Central Task Management

Design a central task register containing:

- Unique task ID.
- Original owner instruction.
- Assigned employee.
- Task description.
- Priority.
- Creation date.
- Due date.
- Dependencies.
- Approval requirement.
- Current status.
- Last update.
- Completion date.
- Verification status.
- Supporting evidence.

Use consistent statuses:

- Proposed.
- Awaiting owner approval.
- Ready.
- Assigned.
- In progress.
- Blocked.
- Awaiting review.
- Completed.
- Verified.
- Rejected.
- Cancelled.

Do not mark a task verified merely because an employee reports completion.

## 6. Employee Workload and Scheduling

Design a method for Ziva to:

- Identify overloaded employees.
- Prevent duplicate assignments.
- Identify conflicting deadlines.
- Track overdue tasks.
- Schedule recurring responsibilities.
- Identify tasks waiting on another employee.
- Preserve the owner's business hours of 8 AM–5 PM.

The daily end-of-day reporting window should be 4:30–5 PM.

Respect the owner's evening family time.

Do not create automatic recurring tasks that incur costs or access external services without approval.

## 7. Employee Review and Quality Control

Ziva must evaluate employee work against the assigned task.

For every completed assignment, check:

- Was the correct task performed?
- Were the required steps followed?
- Were all requested deliverables produced?
- Were permissions respected?
- Is supporting evidence available?
- Are there unresolved problems?
- Does the work require owner review?

If work fails review, return it for correction with a clear explanation.

Ziva must not conceal failures or report incomplete work as successful.

## 8. Owner Approval System

John retains final authority.

The [JOHN-APPROVAL] marker must be used for actions requiring explicit approval.

Approval is required before:

- Sending or forwarding external communications.
- Deleting or archiving records.
- Moving original business records.
- Spending money.
- Purchasing subscriptions.
- Signing agreements.
- Making business commitments.
- Publishing content.
- Changing account access or permissions.
- Connecting new external accounts.
- Performing irreversible actions.

Ziva may prepare recommendations and approval requests but may not approve them on John's behalf.

Approval must be tied to a specific action. General permission must not be treated as unlimited authority.

## 9. Reporting System

Design three management reports.

### Daily Report

Include:

- Tasks received.
- Tasks assigned.
- Tasks completed.
- Tasks verified.
- Tasks blocked.
- Tasks overdue.
- Pending owner approvals.
- Employee-specific updates.
- Problems requiring attention.
- Next working day's priorities.

### Weekly Report

Include:

- Work completed by each employee.
- Work quality and verification results.
- Recurring problems.
- Outstanding projects.
- Workload distribution.
- Improvements recommended.
- Owner decisions required.

### Exception Report

Generate a report when:

- A critical task fails.
- An employee cannot access required information.
- Records conflict.
- A deadline is missed.
- An approval is required.
- A security or privacy concern occurs.

Reports must distinguish facts from recommendations.

## 10. Gina Business Center Integration

Design how Ziva's coordination system will connect to the private Gina Business Center.

The intended workspace should eventually provide:

- Seven employee identities and roles.
- Employee availability and status.
- Assigned task lists.
- Click-to-chat access.
- Current project information.
- Daily reports.
- Approval requests.
- Completed work.
- Verification evidence.
- Historical task records.

A status indicator must reflect actual recorded activity.

Do not display an employee as working when no task or verified activity supports that status.

Do not build a second disconnected task system.

Use the existing application architecture where practical.

## 11. Reliability and Failure Handling

Design safeguards for:

- Duplicate task creation.
- Lost assignments.
- Conflicting employee reports.
- Incomplete handoffs.
- Incorrect task status.
- Failed tool calls.
- Missing records.
- Application downtime.
- Agent unavailability.

The system must preserve enough information to recover work after a failure.

## 12. Security and Access

Use role-based access.

Each employee should see only the information necessary for their assigned responsibilities.

Ziva may coordinate and review work, but she must not gain unrestricted access merely because she is the coordinator.

No employee may retrieve or expose secrets, credentials, or private information outside its authorized scope.

## 13. Testing Requirements

Create a coordination test plan covering:

1. Owner instruction becomes a task.
2. Correct employee receives assignment.
3. Employee completes work.
4. Work is submitted for review.
5. Ziva verifies the deliverable.
6. Failed work is returned for correction.
7. A task requiring approval is stopped.
8. An employee-to-employee handoff succeeds.
9. A deadline is missed and reported.
10. Duplicate assignments are detected.
11. An employee becomes unavailable.
12. A daily report reconciles with task records.

For each test record expected result, actual result, pass/fail, and evidence.

Use simulated tasks until owner approval is granted for live operations.

## 14. Cost and Technical Requirements

Prioritize existing infrastructure:

- GitHub.
- Vercel.
- Existing Google AI Studio application.
- Existing Google Drive and Sheets.
- Existing authorized connectors.

Do not create a new platform or paid integration without proving why the existing architecture cannot meet the requirement.

Identify possible recurring costs before recommending implementation.

## 15. Required Deliverables

Produce:

1. Ziva's final role definition.
2. Seven-employee responsibility chart.
3. Organization and communication diagram.
4. Owner instruction processing workflow.
5. Central task record structure.
6. Employee handoff procedure.
7. Approval workflow.
8. Daily, weekly, and exception report examples.
9. Gina Business Center integration design.
10. Security and access plan.
11. Twelve-case testing plan.
12. Implementation sequence.
13. Decisions requiring owner approval.

## Owner Protection

This assignment authorizes design and preparation only.

Do not deploy agents, connect external accounts, modify permissions, send messages, publish content, or incur costs.

Wait for explicit owner approval before implementation.

End with a clear explanation of what is already available, what remains to be built, and what should happen next.
