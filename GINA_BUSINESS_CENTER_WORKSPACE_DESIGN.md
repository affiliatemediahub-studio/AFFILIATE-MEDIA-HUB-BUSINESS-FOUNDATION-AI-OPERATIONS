
# ROUND 6 — GINA BUSINESS CENTER WORKSPACE DESIGN

## Project

Affiliate Media Hub — Private AI Business Office

## Assignment

Design the private Gina Business Center, the operational workspace for Affiliate Media Hub.

This is the central place where John can see the AI workforce, communicate with employees, assign work, inspect reports, approve actions, and verify completed work.

Review Rounds 1–5 and the existing technical audit before making recommendations.

Do not assume that proposed features already exist.

This assignment is for inspection, design, and implementation planning only. Do not deploy, purchase, connect new services, or modify the existing application without owner approval.

## 1. Purpose and Separation

Affiliate Media Hub has two separate products:

### Public Website

The public Affiliate Media Hub website will eventually present the business and its affiliate storefront.

### Private Gina Business Center

The Gina Business Center is a private workspace for the owner and authorized AI employees.

These must remain separate.

The private employee workspace, internal reports, task records, financial information, email records, and owner approvals must never appear on the public website.

## 2. Main Office Dashboard

Design the main dashboard to show:

- Business overview.
- Seven AI employee identities.
- Employee roles.
- Current assignments.
- Recorded activity.
- Work awaiting review.
- Pending owner approvals.
- Important notifications.
- Project status.
- Daily management report.
- Recent completed and verified work.

The dashboard must show actual system records.

Never invent employee activity, task completion, or operational status.

## 3. Seven AI Employee Desks

Design a workspace for:

1. Ziva — Chief Coordinator.
2. Gina — Business Finance and Operations.
3. Susan — Administration and Email.
4. Sienna — Household and Bills.
5. Lisa — Jobs and Career.
6. Alisha — Creative Media.
7. Lauren — Planning and Follow-up.

Each employee should have:

- A recognizable identity.
- A clear job title.
- A profile and responsibilities.
- Current assigned tasks.
- Recent activity.
- Reports.
- Completed work history.
- Communication access.
- Relevant operating procedures.

The owner should be able to select an employee and open that employee's workspace.

Do not create seven disconnected applications.

## 4. Virtual Office Appearance

The owner wants an attractive virtual AI office with recognizable desks and employee identities.

Inspect the existing project to determine whether it already contains any avatar, office, 3D, or interactive workspace components.

Recommend the most practical approach based on existing code and available resources.

Consider:

- A clean 2D office dashboard.
- Animated or static employee avatars.
- Optional 3D office environment.
- Individual desk workspaces.
- Click-to-chat interaction.
- Responsive desktop and mobile layouts.

Do not prioritize visual effects over functionality.

Do not add expensive 3D services or unnecessary libraries.

The existing application should be inspected before recommending a rebuild.

## 5. Employee Communication

Design an employee communication interface.

The owner should be able to:

- Select an employee.
- Send instructions.
- Review the employee's response.
- See the original instruction.
- Review related task records.
- Inspect handoffs.
- See whether the response is based on actual completed work.

The interface should preserve conversation history and important business decisions according to the approved retention policy.

## 6. Task Management

Design a central task interface that displays:

- New tasks.
- Assigned tasks.
- Tasks in progress.
- Blocked tasks.
- Tasks awaiting review.
- Tasks awaiting owner approval.
- Completed tasks.
- Verified tasks.

The owner should be able to open any task and inspect:

- Original request.
- Assigned employee.
- Task instructions.
- Progress updates.
- Deliverables.
- Completion evidence.
- Approval history.
- Verification result.

Use the task structure from Round 5.

## 7. Approval Center

Create a dedicated approval area.

Show:

- Action being requested.
- Employee requesting approval.
- Reason for the action.
- Relevant records.
- Risks or consequences.
- Cost, if any.
- Exact action awaiting authorization.

Provide clear approval and rejection workflows.

An approval must apply only to the specific action described.

Do not treat opening or viewing a request as approval.

Do not permit employees to approve their own restricted actions.

## 8. Reports and Proof of Work

Create a reporting area containing:

- Daily management reports.
- Weekly management reports.
- Employee reports.
- Task completion records.
- Verification results.
- Processing errors.
- Unresolved work.
- Historical records.

Every report must distinguish:

- Completed work.
- Verified work.
- Proposed work.
- Failed work.
- Work awaiting approval.

Provide links to supporting records wherever available.

## 9. Navigation Structure

Propose a simple navigation layout.

Consider these sections:

- Executive Dashboard.
- AI Employees.
- Tasks and Projects.
- Approval Center.
- Reports.
- Business Records.
- Procedures and Knowledge.
- System Settings.

Explain the purpose of each section.

Do not add unnecessary navigation items.

## 10. Security and Access

Design private access controls.

Requirements:

- Only authorized users can access the private office.
- Employee workspaces follow role-based access.
- Sensitive information is protected.
- Owner approval is enforced by the backend, not merely by hiding interface buttons.
- Secrets are never exposed in frontend code.
- Important actions are recorded in an audit trail.
- Public website visitors cannot access private business records.

Identify any existing security gaps.

## 11. Performance and Reliability

The workspace must:

- Load reliably.
- Work on the owner's Windows 11 laptop.
- Be usable on a phone.
- Preserve records across sessions.
- Display clear error messages.
- Avoid duplicate task submissions.
- Avoid claiming success when an operation fails.
- Recover safely after interruptions.

Identify which features need persistent storage and which can remain temporary interface state.

## 12. Testing Requirements

Create tests for:

1. Private login and access restrictions.
2. Dashboard data loading.
3. Opening each employee workspace.
4. Sending an employee instruction.
5. Viewing task details.
6. Reviewing completed work.
7. Opening an approval request.
8. Recording an approval decision.
9. Viewing reports.
10. Accessing historical records.
11. Responsive desktop and mobile layouts.
12. Blocking unauthorized public access.

Use test data until owner approval is granted for live data.

## 13. Cost and Technical Restrictions

Prioritize the existing React/Tailwind application, GitHub, Vercel, Google AI Studio, and authorized existing integrations.

Do not rebuild the application without explaining why.

Do not add paid services or subscriptions without identifying their costs and obtaining owner approval.

Separate required functionality from optional visual enhancements.

## 14. Required Deliverables

Produce:

1. Current application feature inventory.
2. Proposed dashboard layout.
3. Seven employee workspace designs.
4. Navigation structure.
5. Communication interface design.
6. Task management interface design.
7. Approval center design.
8. Reports and evidence interface design.
9. Security and access plan.
10. Desktop and mobile layout recommendations.
11. Twelve-case testing plan.
12. Cost assessment.
13. Implementation sequence.
14. Decisions requiring owner approval.

## Owner Protection

This assignment authorizes inspection and design only.

Do not deploy, purchase, modify permissions, connect accounts, migrate data, or change the existing application.

Wait for explicit owner approval before implementation.

End with a clear explanation of what already exists, what must be built, and what the recommended next step should be.
