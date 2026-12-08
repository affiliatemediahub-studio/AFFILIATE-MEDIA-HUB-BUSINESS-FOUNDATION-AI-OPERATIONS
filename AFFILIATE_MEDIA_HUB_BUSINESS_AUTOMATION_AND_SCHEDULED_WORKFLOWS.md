
# AFFILIATE MEDIA HUB
# BUSINESS AUTOMATION AND SCHEDULED WORKFLOWS

## 1. PURPOSE

Design a controlled automation system for Affiliate Media Hub.

The goal is to allow Ziva and the six other AI employees to perform approved recurring business tasks, monitor assigned responsibilities, prepare reports, and notify John when attention or approval is required.

John should not have to manually start every routine task.

Automation must operate within assigned permissions, documented procedures, business hours, and owner approval requirements.

This document is a planning and implementation specification. Inspect the existing project before recommending or making changes.

## 2. EXISTING BUSINESS STRUCTURE

The seven AI employees are:

- Ziva — Chief Coordinator
- Gina — Business Finance and Operations
- Susan — Administration and Email
- Sienna — Household and Bills
- Lisa — Jobs and Career
- Alisha — Creative Media
- Lauren — Planning and Follow-up

Ziva coordinates the team and reports to John.

The public Affiliate Media Hub website and the private Gina Business Center must remain separate.

Do not create duplicate systems when an existing project or tool can perform the required function.

## 3. AUTOMATION DESIGN PRINCIPLES

Every automated workflow must have:

- A named owner.
- A clearly defined purpose.
- A documented trigger.
- A scheduled time or event condition.
- Required permissions.
- Required input data.
- Expected output.
- Error-handling instructions.
- A completion record.
- A verification method.
- An escalation procedure.

Every workflow must distinguish:

1. Planned.
2. Configured.
3. Enabled.
4. Executed.
5. Completed successfully.
6. Independently verified.

Never report a task as completed merely because an automation started.

## 4. SCHEDULED BUSINESS OPERATIONS

Design a proposed business schedule.

Business hours: 8:00 AM–5:00 PM.

Daily activities should include:

- Morning startup and system health check.
- Review of assigned work.
- Email and administrative review.
- Business task monitoring.
- Employee status updates.
- Approval requests.
- Afternoon progress review.
- End-of-day report between 4:30 PM and 5:00 PM.

Respect John's evening family time.

Do not create unnecessary notifications or repetitive reports.

## 5. EMPLOYEE AUTOMATION RESPONSIBILITIES

### Ziva — Chief Coordinator

Design recurring workflows for:

- Morning team startup.
- Employee assignment review.
- Overdue task monitoring.
- Blocked task escalation.
- Approval request collection.
- Progress verification.
- Daily team summary.
- Weekly business review.

Ziva must not approve actions on John's behalf.

### Gina — Business Finance and Operations

Design workflows for:

- Business expense tracking.
- Revenue and commission tracking.
- Operating cost summaries.
- Financial record organization.
- Missing information alerts.
- Weekly business performance summaries.

Do not initiate payments, purchases, transfers, or financial commitments.

### Susan — Administration and Email

Design workflows for:

- Reviewing all incoming email in authorized accounts.
- Recording total messages received.
- Accounting for every message.
- Categorizing and prioritizing messages.
- Identifying messages requiring John's attention.
- Preparing draft responses.
- Preparing a proposed-deletion review list with reasons.

Email totals must reconcile:

Retrieved = Reviewed + Awaiting Review + Unable to Process.

Never permanently delete, archive, move, or send email without John's approval.

### Sienna — Household and Bills

Design workflows for:

- Bill reminders.
- Due-date monitoring.
- Household expense summaries.
- Missing statement alerts.
- Monthly household reports.

Do not pay bills or access additional personal accounts without explicit authorization.

### Lisa — Jobs and Career

Design workflows for:

- Job opportunity monitoring.
- Job application tracking.
- Follow-up reminders.
- Application status updates.
- Weekly career activity reports.

Do not submit applications or communicate with employers without John's approval.

### Alisha — Creative Media

Design workflows for:

- Content production schedules.
- Video and project status tracking.
- Script and prompt organization.
- Content review reminders.
- Performance tracking.
- Weekly creative activity summaries.

Do not publish, delete, or modify public content without approval.

### Lauren — Planning and Follow-up

Design workflows for:

- Task deadline reminders.
- Project milestone monitoring.
- Follow-up tracking.
- Pending decision reminders.
- Weekly planning preparation.

## 6. AUTOMATION TRIGGERS

Evaluate appropriate triggers, including:

- Scheduled time.
- New incoming email.
- New task assignment.
- Task status change.
- Approaching deadline.
- Missing information.
- Failed workflow.
- Owner approval received.
- New business record.
- Weekly or monthly reporting date.

Do not assume that every trigger is supported by the existing system.

Identify which triggers can be implemented with existing tools and which require additional services.

## 7. OWNER APPROVAL GATE

The following actions always require explicit owner approval:

- Sending emails or messages.
- Deleting, archiving, or moving records.
- Publishing content.
- Making purchases.
- Paying bills.
- Transferring money.
- Signing agreements.
- Applying for affiliate programs.
- Changing permissions or account access.
- Activating telephone services.
- Sharing private information.
- Making public business commitments.
- Any irreversible or externally visible action.

Use the existing approval marker:

[JOHN-APPROVAL]

An approval must identify the specific action being approved.

Approval for one action does not authorize unrelated actions.

## 8. FAILURE HANDLING

Every workflow must have a safe failure procedure.

If a workflow fails:

- Stop the affected action.
- Preserve available records.
- Record the failure.
- Identify the affected task.
- Explain what failed.
- Identify whether information may be missing.
- Notify Ziva.
- Escalate to John when necessary.

Do not repeatedly retry actions that could create duplicate emails, purchases, records, or other external effects.

Use duplicate protection and safe retry rules where technically supported.

## 9. AUTOMATION HISTORY AND PROOF OF WORK

Create a proposed automation history inside the private Gina Business Center.

Each execution should record:

- Workflow name.
- Assigned AI employee.
- Trigger type.
- Start time.
- Completion time.
- Status.
- Actions attempted.
- Results.
- Errors or warnings.
- Approval reference, if applicable.
- Verification evidence.

The dashboard must distinguish successful execution from independently verified completion.

John must be able to inspect the history.

## 10. NOTIFICATIONS

Design a notification system that prioritizes:

- Approval required.
- Urgent business issue.
- Failed automation.
- Blocked task.
- Approaching deadline.
- Daily summary.
- Weekly summary.

Avoid sending repeated notifications for the same unresolved issue.

Allow nonurgent notifications to be grouped into scheduled reports.

Do not send notifications outside established business hours unless an issue is genuinely urgent and an approved notification method exists.

## 11. TECHNOLOGY AND COST REVIEW

Inspect the existing:

- GitHub repository.
- Vercel project.
- Google AI Studio application.
- Google Drive and Sheets organization.
- Existing scheduling capabilities.
- Existing database and persistent storage.
- Existing agent and automation connections.

Determine whether existing tools can support the proposed workflows.

Identify any additional services, subscriptions, API usage, hosting requirements, or usage-based charges.

Provide estimated costs before recommending new paid services.

Do not activate, purchase, subscribe, or connect anything without John's approval.

Prefer existing tools and free options where practical.

## 12. TESTING REQUIREMENTS

Prepare a test plan covering:

1. Scheduled workflow starts correctly.
2. Workflow runs only during its authorized schedule.
3. Employee receives the correct assignment.
4. Duplicate triggers do not create duplicate actions.
5. Approval-required action stops until approved.
6. Rejected approval stops the action.
7. Failed workflow records the error.
8. Ziva receives the correct escalation.
9. Completion evidence is recorded.
10. Dashboard displays the correct status.
11. Daily report accounts for all scheduled work.
12. Weekly report accurately summarizes results.

Use sample data and test accounts before connecting live business operations.

## 13. IMPLEMENTATION ORDER

Recommend implementation in this order:

Phase 1 — Inspect existing scheduling and automation capabilities.

Phase 2 — Design the workflow register and execution history.

Phase 3 — Implement one low-risk scheduled workflow.

Phase 4 — Test execution, reporting, error handling, and duplicate protection.

Phase 5 — Add Ziva's coordination and reporting workflows.

Phase 6 — Add individual employee workflows one at a time.

Phase 7 — Add approved event-based triggers.

Phase 8 — Conduct a complete business automation test.

Do not attempt to automate every employee at once.

## 14. REQUIRED DELIVERABLE

Return a report containing:

- Existing automation capabilities.
- Existing scheduling tools.
- What already works.
- What is incomplete.
- What is missing.
- Proposed workflow register.
- Employee automation responsibilities.
- Proposed business schedule.
- Owner approval controls.
- Error-handling design.
- Proof-of-work design.
- Technology recommendations.
- Estimated costs.
- Testing plan.
- Recommended first workflow to implement.

Clearly label every item:

VERIFIED EXISTING  
CURRENTLY WORKING  
INCOMPLETE  
NOT IMPLEMENTED  
PROPOSED  
REQUIRES OWNER APPROVAL

## 15. FINAL INSTRUCTION

Do not claim an automation has been implemented simply because it has been designed or documented.

Inspect first. Report findings. Recommend the smallest useful first implementation.

Wait for John's approval before modifying existing systems, enabling live workflows, connecting accounts, or activating paid services.
