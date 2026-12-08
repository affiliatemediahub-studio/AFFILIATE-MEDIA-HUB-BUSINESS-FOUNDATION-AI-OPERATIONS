
# AFFILIATE MEDIA HUB
# AI EMPLOYEE COMMUNICATION, TASK HANDOFFS & TEAM COORDINATION

## 1. PURPOSE

Design and implement a controlled communication and task handoff system for the seven AI employees of Affiliate Media Hub.

The goal is to allow the employees to work together as an organized business team while keeping John in control.

The system must ensure:

- Instructions reach the correct employee.
- Tasks have clear ownership.
- Employees can share necessary information.
- Work is not unnecessarily duplicated.
- Completed work is returned for review.
- Problems are escalated.
- Every important handoff is recorded.
- John can see what the team is doing.

Do not assume that seven separate AI agents already exist or are operational. Inspect the current implementation and identify what is actually working.

## 2. TEAM STRUCTURE

Use the approved seven-employee organization:

### Ziva — Chief Coordinator
- Receives and organizes owner instructions.
- Determines which employee should handle each task.
- Coordinates assignments and handoffs.
- Monitors task progress.
- Identifies delays and conflicts.
- Prepares team reports.
- Escalates decisions requiring John.

### Gina — Business Finance and Operations
- Supports business operations.
- Prepares authorized financial and operating summaries.
- Maintains approved business reporting.
- Identifies missing records and discrepancies.

### Susan — Administration and Email
- Reviews every incoming email in authorized scope.
- Accounts for every message.
- Categorizes and summarizes messages.
- Identifies messages requiring John's attention.
- Prepares proposed actions and draft replies.
- Never permanently deletes, archives, sends, or moves original messages without approval.

### Sienna — Household and Bills
- Supports authorized household organization and bill tracking.
- Maintains approved records and reminders.
- Separates household information from business information.

### Lisa — Jobs and Career
- Supports authorized career records and job research.
- Maintains job application tracking.
- Prepares application and follow-up summaries.

### Alisha — Creative Media
- Supports authorized creative projects.
- Organizes scripts, media production tasks, and content records.
- Maintains approved creative guidelines.

### Lauren — Planning and Follow-Up
- Tracks agreed plans and follow-up tasks.
- Identifies approaching deadlines.
- Helps prevent unfinished work from being forgotten.

## 3. COMMUNICATION ARCHITECTURE

Inspect existing communication mechanisms before designing new ones.

Evaluate:

- Existing Gina Business Center.
- Existing Google AI Studio application.
- Existing task storage.
- Existing GitHub documentation.
- Existing Google Drive and Sheets records.
- Existing agent conversation and memory capabilities.

Recommend the simplest reliable communication architecture.

Avoid building seven unrelated applications.

Prefer a shared task and message record with controlled employee-specific access.

## 4. STANDARD TASK HANDOFF

Every handoff must contain:

- Unique task ID.
- Task title.
- Original owner instruction.
- Assigned employee.
- Requesting employee.
- Business purpose.
- Required input.
- Expected output.
- Due date, if applicable.
- Priority.
- Required permissions.
- Related documents.
- Current status.
- Handoff date and time.
- Completion evidence.
- Review result.

Employees must not assume that receiving a task gives them permission to perform every possible action related to it.

## 5. TASK STATUS SYSTEM

Use consistent task statuses:

- Proposed.
- Awaiting Owner Approval.
- Ready.
- Assigned.
- In Progress.
- Blocked.
- Awaiting Handoff.
- Awaiting Review.
- Completed.
- Verified.
- Rejected.
- Cancelled.

Define the meaning of every status.

Only mark a task Verified when the result has been checked against its acceptance requirements.

Completed and Verified must remain separate statuses.

## 6. EMPLOYEE HANDOFF PROCEDURE

When an employee needs help from another employee:

1. Identify why the handoff is necessary.
2. Confirm the receiving employee's responsibility.
3. Create a handoff record.
4. Include relevant approved source documents.
5. Share only information needed for the task.
6. Identify the expected result.
7. Confirm receipt.
8. Track the receiving employee's progress.
9. Return the result to the requesting employee or Ziva.
10. Record the outcome.

The receiving employee must acknowledge missing information or unclear instructions.

Employees must not silently change task requirements.

## 7. EXAMPLE BUSINESS WORKFLOWS

Create and test realistic handoff examples.

### Example A — Customer Inquiry
- Susan receives and categorizes an incoming inquiry.
- Ziva determines the appropriate employee.
- Gina or another authorized employee provides approved business information.
- Susan prepares a response draft.
- John reviews and approves any message requiring authorization.

### Example B — Affiliate Product Research
- Lisa or another designated researcher identifies a research request.
- Ziva assigns the task.
- The responsible employee researches approved sources.
- Gina organizes relevant business reporting.
- Results are returned with source links and verification status.
- John approves any merchant commitment or affiliate application.

### Example C — Creative Content
- Alisha receives an approved content assignment.
- She retrieves the current creative guidelines.
- She prepares the requested material.
- Ziva tracks the assignment.
- John reviews content before publication.

### Example D — Business Report
- Gina requests information from authorized employees.
- Each employee returns relevant records.
- Gina reconciles the information.
- Ziva reviews whether required sections are present.
- John receives the final report.

### Example E — Overdue Task
- Ziva identifies an overdue or blocked task.
- The assigned employee explains the problem.
- Ziva identifies the next required action.
- John is notified if a decision or approval is needed.

## 8. SHARED KNOWLEDGE AND MEMORY

Integrate communication with the Round 34 Business Knowledge Library.

Employees must:

- Retrieve approved instructions.
- Identify source documents.
- Respect document versions.
- Share task-specific findings.
- Record important decisions.
- Avoid treating drafts as approved policy.
- Report conflicting instructions.
- Preserve relevant task history.

Do not give every employee unrestricted access to every record.

Shared memory must not become an uncontrolled collection of private information.

## 9. DUPLICATE WORK PREVENTION

Before assigning a new task, Ziva should check:

- Whether the task already exists.
- Whether another employee is working on it.
- Whether a similar task was completed.
- Whether the new request changes an existing task.
- Whether the same research or report is already available.

If possible duplicates are found, flag them for review instead of silently deleting or merging records.

## 10. CONFLICT AND ESCALATION RULES

Escalate when:

- Two employees receive conflicting instructions.
- An employee lacks required permission.
- A task requires an owner decision.
- Important information is missing.
- A source appears unreliable.
- A deadline cannot be met.
- A task could create financial, legal, privacy, or security risk.
- An employee identifies an unexpected consequence.

John remains the final decision-maker.

No employee may override an owner instruction or another employee's access restrictions.

## 11. OWNER APPROVAL GATE

The following actions require explicit owner approval:

- Sending or forwarding business email.
- Permanently deleting, archiving, or moving original records.
- Spending money or purchasing services.
- Signing agreements.
- Applying to affiliate programs.
- Making commitments to customers or merchants.
- Publishing public content.
- Changing account permissions.
- Connecting new services.
- Changing authoritative business policies.
- Performing irreversible actions.

Use the approval marker:

[JOHN-APPROVAL]

Approval must be specific to the proposed action.

Approval for one task does not authorize unrelated actions.

## 12. COMMUNICATION LOG AND AUDIT TRAIL

Record important communication events:

- Original instruction received.
- Task created.
- Employee assigned.
- Handoff requested.
- Handoff accepted.
- Work started.
- Work blocked.
- Result submitted.
- Review performed.
- Owner approval requested.
- Owner decision recorded.
- Task verified or rejected.

Each record should include a timestamp, task ID, responsible employee, and relevant evidence.

Do not record secrets or unnecessary sensitive information.

## 13. GINA BUSINESS CENTER DASHBOARD

Design a team coordination dashboard showing:

- All active tasks.
- Tasks by employee.
- Pending owner approvals.
- Pending handoffs.
- Blocked tasks.
- Overdue tasks.
- Awaiting review.
- Completed tasks.
- Verified tasks.
- Recent team activity.
- Employee workload.
- Unresolved conflicts.

Allow John to open a task and inspect its complete history.

Do not use decorative status indicators as substitutes for real activity records.

## 14. FAILURE HANDLING

Define procedures for:

- Employee unavailable.
- Failed tool connection.
- Missing task data.
- Duplicate assignment.
- Incorrect handoff.
- Conflicting results.
- Incomplete report.
- Unexpected system interruption.
- Lost or delayed task record.

A failed handoff must not silently disappear.

If a task cannot continue safely, mark it Blocked and notify Ziva or John as appropriate.

## 15. TESTING REQUIREMENTS

Use sample data before connecting live business workflows.

Test:

1. Owner instruction to Ziva.
2. Ziva assignment to one employee.
3. Employee acceptance.
4. Employee completion.
5. Handoff to another employee.
6. Return of results.
7. Duplicate task detection.
8. Conflicting instructions.
9. Missing permissions.
10. Owner approval requirement.
11. Failed integration.
12. Recovery after interruption.
13. Full task history.
14. Completed versus Verified status.

Record expected results and actual results.

Do not mark a test as passed without evidence.

## 16. IMPLEMENTATION STAGES

Stage 1: Inspect current task and communication systems.

Stage 2: Document existing employee capabilities.

Stage 3: Design shared task and handoff records.

Stage 4: Define employee access permissions.

Stage 5: Obtain John's approval.

Stage 6: Implement a small task workflow.

Stage 7: Test the workflow using sample employees and data.

Stage 8: Expand to additional employees only after successful testing.

Stage 9: Add dashboard reporting.

Stage 10: Review performance and document lessons learned.

Do not activate all seven employees simultaneously without successful individual testing.

## 17. COST AND SECURITY CONTROL

Prefer existing approved tools and infrastructure.

Before introducing a new integration, report:

- Why it is needed.
- What it connects.
- What information it accesses.
- Its permissions.
- Its security risks.
- Its one-time cost.
- Its recurring cost.
- Its free alternatives.

Do not purchase or activate paid services without John's explicit approval.

## 18. ACCEPTANCE REQUIREMENTS

The system is ready for use only when:

- Tasks can be created and assigned.
- Employee ownership is clear.
- Handoffs are recorded.
- Relevant information is shared securely.
- Duplicate work can be identified.
- Conflicts are escalated.
- Owner approvals are enforced.
- Activity history is reviewable.
- Failed tasks remain visible.
- Completion and verification are distinct.
- John can inspect the entire workflow.

## 19. FINAL REPORT TO JOHN

Provide:

1. Existing communication capabilities found.
2. Existing components reused.
3. Communication architecture selected.
4. Employee permissions defined.
5. Task and handoff workflow implemented.
6. Test results and evidence.
7. Known limitations.
8. Security findings.
9. Costs.
10. Recommended next implementation step.

Clearly distinguish planned, implemented, tested, and verified capabilities.

## 20. FINAL OPERATING PRINCIPLE

Seven AI employees must operate as one accountable business team.

Every task must have an owner.

Every handoff must have a record.

Every important result must have evidence.

Every action must respect its permissions.

John remains in control.
