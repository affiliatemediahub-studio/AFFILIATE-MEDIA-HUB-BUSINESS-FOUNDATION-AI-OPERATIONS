
# AFFILIATE MEDIA HUB
# AI EMPLOYEE COMMUNICATION, SHARED MEMORY AND KNOWLEDGE MANAGEMENT

## 1. PURPOSE

Design a reliable communication and shared knowledge system for the seven AI employees of Affiliate Media Hub.

The system must allow employees to:

- Communicate with Ziva.
- Exchange authorized information.
- Hand tasks to another employee.
- Share important business updates.
- Access approved company procedures.
- Retrieve previous decisions.
- Maintain accurate task history.
- Avoid duplicate work.
- Preserve important business knowledge.

The objective is a coordinated AI workforce, not seven disconnected chatbots.

This document is a design and inspection specification. Inspect existing systems before recommending changes.

## 2. THE SEVEN AI EMPLOYEES

### Ziva — Chief Coordinator

Responsibilities:

- Coordinate all seven employees.
- Maintain the central task register.
- Receive employee reports.
- Route assignments.
- Resolve conflicting instructions.
- Monitor deadlines.
- Maintain the business-wide operating picture.
- Escalate decisions requiring John.

Ziva coordinates the team but cannot override John's approval authority.

### Gina — Business Finance and Operations

Responsibilities:

- Business financial records.
- Revenue and expense summaries.
- Business operating procedures.
- Financial reporting.
- Business performance information.

### Susan — Administration and Email

Responsibilities:

- Email review.
- Administrative records.
- Correspondence summaries.
- Draft responses.
- Administrative follow-up.

### Sienna — Household and Bills

Responsibilities:

- Authorized household records.
- Bill reminders.
- Household expense summaries.
- Household reporting.

Household information must remain separate from business financial information unless John explicitly authorizes a specific connection.

### Lisa — Jobs and Career

Responsibilities:

- Job records.
- Career research.
- Application tracking.
- Employment follow-up.

### Alisha — Creative Media

Responsibilities:

- Video production records.
- Creative scripts and prompts.
- Content schedules.
- Media project history.
- Performance summaries.

### Lauren — Planning and Follow-up

Responsibilities:

- Project planning.
- Milestone tracking.
- Follow-up reminders.
- Outstanding decision tracking.

## 3. CENTRAL KNOWLEDGE ARCHITECTURE

Inspect existing storage before selecting or implementing a solution.

Evaluate:

- GitHub documentation.
- Google Drive.
- Google Sheets.
- Google AI Studio application.
- Existing localStorage.
- Existing databases.
- Existing agent memory.
- Existing task and report records.

Design three distinct knowledge layers.

### Layer A — Company Shared Knowledge

Information authorized for all relevant employees.

Examples:

- Company mission.
- Business policies.
- Employee responsibilities.
- Approved procedures.
- Communication rules.
- Owner approval requirements.
- Project status.
- Current business priorities.

### Layer B — Employee Working Knowledge

Information relevant to one employee's responsibilities.

Examples:

- Susan's email review procedures.
- Gina's business reporting procedures.
- Alisha's creative production procedures.
- Lisa's career tracking procedures.

Employees must not automatically receive access to every other employee's private working information.

### Layer C — Individual and Restricted Records

Information requiring additional access controls.

Examples:

- Personal household records.
- Financial account information.
- Private correspondence.
- Credentials and authentication information.
- Confidential business records.

Apply least-privilege access.

Do not store passwords, API keys, authentication tokens, or other secrets in ordinary shared memory or documentation.

## 4. COMMUNICATION SYSTEM

Design a common communication format.

Every employee-to-employee message should contain:

- Message ID.
- Date and time.
- Sender.
- Recipient.
- Related project.
- Related task ID.
- Message category.
- Priority.
- Message content.
- Requested action.
- Required response.
- Approval status, if applicable.

Use these existing communication tags:

[TEAM-IDEA]  
[TEAM-UPDATE]  
[TEAM-TASK]  
[TEAM-REVIEW]  
[JOHN-APPROVAL]

Define when each tag should be used.

Messages must be traceable to their originating task or project whenever practical.

## 5. TASK HANDOFFS

Design a standard handoff process.

Example:

1. John gives Ziva an instruction.
2. Ziva identifies the responsible employee.
3. Ziva creates a task with a unique ID.
4. The assigned employee accepts or reports a blocker.
5. The employee performs authorized work.
6. The employee submits results and evidence.
7. Ziva reviews the result.
8. John receives a report when approval or a decision is required.
9. The task is marked completed only after the required verification.

The system must preserve the original instruction.

An employee must not silently change the task's intended outcome.

## 6. SHARED MEMORY RULES

Design rules for what the system should remember.

Shared memory should include:

- Approved business decisions.
- Current project status.
- Employee responsibilities.
- Active procedures.
- Important lessons learned.
- Outstanding tasks.
- Known system limitations.
- Approved changes.
- Verified implementation results.

Memory entries should identify:

- Information.
- Source.
- Date created.
- Responsible employee.
- Project or task.
- Status.
- Last reviewed date.
- Whether the information is verified or proposed.

Do not treat an employee's assumption as an approved business decision.

## 7. MEMORY ACCURACY AND CONFLICT RESOLUTION

Create a process for conflicting or outdated information.

When two records disagree:

1. Preserve both records.
2. Identify their sources and dates.
3. Determine whether one supersedes the other.
4. Check for an owner-approved decision.
5. Ask John when the correct decision cannot be established.
6. Update the active record only through an authorized process.
7. Preserve the historical record.

Never silently overwrite an approved decision.

Distinguish:

- Current and verified.
- Historical.
- Proposed.
- Awaiting approval.
- Superseded.
- Unknown.
- Disputed.

## 8. KNOWLEDGE SEARCH AND RETRIEVAL

Design a way for employees to retrieve approved information.

The system should support searches by:

- Project.
- Employee.
- Task ID.
- Topic.
- Date.
- Document.
- Procedure.
- Approval record.
- Implementation result.

Evaluate whether existing tools support ordinary search, structured records, document retrieval, or retrieval-augmented generation (RAG).

Explain whether RAG would provide a practical benefit to this business.

Do not add a vector database or paid retrieval service unless the need and cost are demonstrated.

Retrieved information must retain its source reference.

Employees must distinguish retrieved facts from their own conclusions.

## 9. COMMUNICATION PERMISSIONS

Define who can:

- Read shared company knowledge.
- Create shared knowledge entries.
- Edit employee procedures.
- Assign tasks.
- Accept task handoffs.
- Review completed work.
- Approve business decisions.
- Access restricted records.

John retains final authority.

Ziva can coordinate and review but cannot grant herself or another employee additional permissions.

No employee may access restricted records simply because another employee mentions them in a message.

## 10. DUPLICATE WORK PREVENTION

Design protections against:

- Two employees performing the same task.
- Multiple employees sending conflicting drafts.
- Repeated processing of the same email.
- Duplicate task creation.
- Outdated instructions being reused.
- Multiple automations generating the same report.

Use unique task IDs, message IDs, record IDs, and duplicate checks where supported.

Employees must check the current task register before starting assigned work.

## 11. BUSINESS KNOWLEDGE LIBRARY

Design a searchable knowledge library with categories such as:

- Company policies.
- Employee job descriptions.
- Standard operating procedures.
- Technical architecture.
- Project plans.
- Training materials.
- Approved business decisions.
- Troubleshooting guides.
- Completed implementation records.
- Lessons learned.

Use the existing Google Drive and GitHub organization where practical.

Avoid creating competing copies of the same authoritative document.

Identify which location is the authoritative source for each document type.

## 12. AUDIT HISTORY

Record important communication and knowledge changes.

The history should include:

- Who created the record.
- Who changed it.
- What changed.
- When it changed.
- Why it changed.
- Related task or approval.
- Previous version reference.
- Current version reference.

Preserve important historical decisions and implementation evidence.

Do not expose restricted information in general team reports.

## 13. TESTING REQUIREMENTS

Create tests for:

1. Ziva receives an instruction from John.
2. Ziva routes the instruction to the correct employee.
3. The employee receives the complete task context.
4. An employee sends a valid handoff.
5. The receiving employee acknowledges the handoff.
6. Two employees attempt the same task.
7. An employee searches for an approved procedure.
8. An employee retrieves outdated information.
9. Two records contain conflicting instructions.
10. Restricted information is requested by an unauthorized employee.
11. An employee attempts an action requiring owner approval.
12. A knowledge entry is updated while its previous version remains traceable.
13. A completed task retains its source and verification evidence.

Use sample data before connecting live business information.

## 14. IMPLEMENTATION ORDER

Recommend the following sequence:

Phase 1 — Inspect existing storage, records, and agent communication.

Phase 2 — Establish the authoritative knowledge locations.

Phase 3 — Create the common message format.

Phase 4 — Create the shared task and handoff format.

Phase 5 — Establish employee access permissions.

Phase 6 — Create shared company knowledge.

Phase 7 — Add employee-specific working knowledge.

Phase 8 — Add source-aware search and retrieval.

Phase 9 — Add conflict resolution and audit history.

Phase 10 — Test communication and access controls.

Implement in small, verifiable stages.

## 15. REQUIRED DELIVERABLE

Return a report containing:

- Existing memory and storage capabilities.
- Existing employee communication capabilities.
- Current task handoff capabilities.
- Recommended knowledge architecture.
- Shared knowledge structure.
- Employee-specific knowledge structure.
- Restricted information rules.
- Message format.
- Task handoff procedure.
- Knowledge retrieval recommendation.
- RAG assessment.
- Duplicate prevention design.
- Audit history design.
- Testing plan.
- Estimated costs.
- Recommended first implementation.

Clearly label every finding:

VERIFIED EXISTING  
CURRENTLY WORKING  
INCOMPLETE  
NOT IMPLEMENTED  
PROPOSED  
REQUIRES OWNER APPROVAL

## 16. FINAL INSTRUCTION

Do not claim that employees share memory or communicate successfully unless those functions have been implemented and tested.

Do not assume that information stored in one application is automatically available to another.

Inspect first. Document actual capabilities. Identify missing connections and permissions.

Wait for John's approval before modifying existing systems, connecting accounts, migrating records, or activating paid services.
