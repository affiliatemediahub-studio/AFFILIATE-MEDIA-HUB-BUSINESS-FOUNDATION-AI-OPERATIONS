
# AFFILIATE MEDIA HUB
# AI EMPLOYEE TOOLS, INTEGRATIONS & PERMISSION MANAGEMENT

## 1. PURPOSE

Design a controlled tool and integration system for the seven AI employees operating Affiliate Media Hub.

The system must give each employee access to the tools, information, and services required for assigned responsibilities while preventing unauthorized actions.

The objective is to create useful AI employees that can perform real business work, communicate with one another, and produce verifiable results.

Tool access must be based on job responsibilities, least-privilege permissions, and John's approval requirements.

This document defines the requirements. It does not authorize new connections, account changes, purchases, or external actions.

## 2. FIRST REQUIREMENT: INSPECT EXISTING INFRASTRUCTURE

Before designing integrations:

1. Inspect the current GitHub repository.
2. Review existing application architecture.
3. Inspect the current Gina Business Center.
4. Identify existing Google AI Studio connections.
5. Review existing Google Drive, Sheets, Docs, and Slides workflows where authorized.
6. Inspect Vercel project and deployment configuration without exposing secrets.
7. Identify existing email integration capabilities.
8. Identify existing storage and database systems.
9. Review existing authentication and permission controls.
10. Identify tools that are planned but not implemented.

For every integration, classify its status:

- Connected and verified
- Connected but untested
- Partially implemented
- Planned
- Not available
- Requires approval
- Requires additional cost

Never claim an integration is working without testing it.

Do not change existing connections or permissions during the initial inspection.

## 3. SEVEN AI EMPLOYEE TOOL REQUIREMENTS

Design tool access according to each employee's responsibilities.

### ZIVA — CHIEF COORDINATOR

Required capabilities:

- Receive John's instructions.
- Create and assign tasks.
- Review employee reports.
- Track task status.
- Coordinate employee handoffs.
- Search approved business knowledge.
- Monitor outstanding approvals.
- Prepare daily and weekly reports.
- Identify blocked tasks.
- Verify completion evidence.

Ziva should have coordination visibility across authorized business workflows.

Ziva must not automatically inherit unrestricted access to every account or sensitive record.

### GINA — BUSINESS FINANCE AND OPERATIONS

Required capabilities:

- Review authorized business financial records.
- Prepare revenue and expense reports.
- Monitor operating costs.
- Review affiliate commission reports.
- Track business performance.
- Prepare financial summaries.
- Search approved business procedures.
- Report financial discrepancies.

Gina must not transfer money, make purchases, change bank records, or commit business funds.

### SUSAN — ADMINISTRATION AND EMAIL

Required capabilities:

- Review every incoming email in authorized accounts.
- Categorize and summarize messages.
- Identify messages requiring John's attention.
- Identify attachments and record their processing status.
- Prepare draft replies.
- Track pending correspondence.
- Produce complete email accounting reports.

Every incoming message in authorized scope must be accounted for.

Totals must reconcile:

Retrieved = Reviewed + Awaiting Review + Unable to Process

Susan must not send, delete, archive, or move original emails without John's approval.

### SIENNA — HOUSEHOLD AND BILLS

Required capabilities:

- Organize authorized household bills.
- Track due dates.
- Prepare bill summaries.
- Identify upcoming payments.
- Maintain household records.
- Report potential duplicate bills.
- Prepare reminders.

Household information must remain separate from business financial information.

Sienna must not initiate payments or make financial changes.

### LISA — JOBS AND CAREER

Required capabilities:

- Research job opportunities.
- Organize job listings.
- Maintain the authorized job search CRM.
- Track application status.
- Prepare resumes and cover letters.
- Track interview schedules.
- Prepare application follow-ups.

Lisa must not submit applications, accept employment offers, or communicate commitments without John's approval.

### ALISHA — CREATIVE MEDIA

Required capabilities:

- Organize approved creative projects.
- Search approved scripts and story records.
- Prepare creative drafts.
- Maintain content production records.
- Track video and publishing status.
- Organize approved media assets.
- Prepare descriptions and content calendars.

Alisha must not publish, delete, or distribute content without approval.

### LAUREN — PLANNING AND FOLLOW-UP

Required capabilities:

- Maintain planning records.
- Track outstanding tasks.
- Monitor deadlines.
- Prepare follow-up reminders.
- Identify overdue work.
- Coordinate approved project schedules.
- Prepare planning reports.

Lauren must not make commitments or change project priorities without authorization.

## 4. TOOL AND INTEGRATION CATALOG

Create a central catalog of available tools.

Evaluate the following categories:

### Business and Development
- GitHub
- Vercel
- Google AI Studio
- Existing application services

### Documents and Storage
- Google Drive
- Google Docs
- Google Sheets
- Google Slides
- Approved business knowledge base

### Communication
- Gmail
- Approved messaging services
- AI telephone receptionist provider

### Business Operations
- Affiliate merchant reporting
- Website analytics
- Customer inquiry management
- Financial reporting
- Task management

### Creative Production
- Approved image and video tools
- Media storage
- Content tracking
- Publishing platforms

For each tool, document:

- Tool name
- Provider
- Business purpose
- Available capabilities
- Required account
- Authentication method
- Supported permissions
- Data accessed
- Data created or changed
- Known limitations
- Cost structure
- Connection status
- Last tested date
- Responsible employee

Do not assume a service offers an API or integration until verified.

## 5. PERMISSION LEVELS

Define standardized permission levels.

### Level 0 — No Access
Employee cannot access the tool or information.

### Level 1 — Read Only
Employee may retrieve and review authorized information.

### Level 2 — Draft
Employee may prepare proposed content or changes but cannot apply them.

### Level 3 — Reversible Work
Employee may perform specifically approved, reversible actions within defined limits.

### Level 4 — Owner-Approved Action
Employee may perform a specific action only after John's explicit approval.

### Level 5 — Restricted Owner Authority
Only John may perform the action.

Default to the lowest permission necessary.

Never grant broad access merely for convenience.

## 6. OWNER APPROVAL GATE

Use the required approval marker:

[JOHN-APPROVAL]

Before an approval-required action, provide:

- Employee requesting action
- Action proposed
- Reason for action
- Account or system affected
- Information involved
- Expected result
- Potential consequences
- Whether the action is reversible
- Estimated cost, if any
- Exact approval requested

Approval must be specific to the action.

A previous approval must not be interpreted as permission for unrelated future actions.

No AI employee may bypass the approval process.

## 7. CREDENTIAL AND AUTHENTICATION SECURITY

Design secure authentication and credential handling.

Requirements:

- Never place passwords in prompts or ordinary documents.
- Never expose API keys in reports.
- Never commit secrets to GitHub.
- Use supported secure environment variables or secret-management systems.
- Use separate credentials where practical.
- Use least-privilege access scopes.
- Support credential revocation.
- Document account ownership.
- Record integration access changes.
- Provide a procedure for compromised credentials.
- Avoid sharing one unrestricted credential across all employees.

Inspect existing credential practices without revealing secret values.

## 8. TOOL EXECUTION CONTROL

All tool actions must pass through a controlled execution process.

The process should:

1. Identify the requesting employee.
2. Identify the assigned task.
3. Confirm the employee is authorized.
4. Confirm the tool is approved.
5. Validate the requested operation.
6. Check whether owner approval is required.
7. Execute only the permitted operation.
8. Capture the result.
9. Record evidence.
10. Update task status.
11. Report failures or incomplete work.

Reject unauthorized requests.

Do not treat a tool's successful response as proof that the overall business task is complete unless the result has been verified.

## 9. TOOL FAILURE AND RECOVERY

Create procedures for:

- Expired authentication
- Revoked permissions
- API failures
- Provider outages
- Rate limits
- Invalid responses
- Incomplete data
- Duplicate operations
- Unexpected costs
- Security warnings

When a tool fails:

- Preserve the original task.
- Record the failure.
- Avoid repeated actions that could cause duplicate changes.
- Notify Ziva.
- Escalate to John when necessary.
- Do not claim successful completion.

Provide a manual fallback where practical.

## 10. EMPLOYEE-TO-EMPLOYEE HANDOFFS

Define controlled communication between employees.

Every handoff must contain:

- Sending employee
- Receiving employee
- Task ID
- Objective
- Relevant context
- Approved source documents
- Required action
- Permission limits
- Deadline, if applicable
- Expected evidence
- Current status

Employees must not pass confidential information to another employee unless the receiving employee is authorized to access it.

Ziva coordinates handoffs and monitors completion.

## 11. TOOL AUDIT AND ACTIVITY HISTORY

Maintain an auditable record of tool activity.

Record:

- Date and time
- Employee identity
- Task ID
- Tool used
- Requested action
- Permission check
- Approval reference
- Execution result
- Evidence reference
- Error details
- Final task status

Protect audit records from unauthorized modification.

Do not log passwords, API keys, or unnecessary sensitive information.

## 12. GINA BUSINESS CENTER INTEGRATION

Design a private Tool and Integration Management section.

Include:

- Available tools
- Connected integrations
- Integration health
- Employee access matrix
- Permission levels
- Pending connection requests
- Pending owner approvals
- Recent tool activity
- Failed operations
- Security alerts
- Cost information
- Integration testing history

John must be able to see which employee can access which tool.

Keep this section separate from the public Affiliate Media Hub website.

## 13. COST AND USAGE CONTROL

For every integration, identify:

- Free availability
- Subscription requirements
- API usage charges
- Usage limits
- Storage charges
- Telephone or communication charges
- Additional account requirements
- Expected monthly operating cost

Prefer existing tools and free capabilities.

Warn John before usage approaches a paid limit.

Do not activate paid integrations, purchase subscriptions, or incur new charges without explicit approval.

## 14. TESTING AND VERIFICATION

Create test cases covering:

1. Authorized read-only access.
2. Unauthorized access rejection.
3. Draft creation without publication.
4. Owner approval enforcement.
5. Credential protection.
6. Correct employee-to-tool assignments.
7. Secure employee handoffs.
8. Audit record creation.
9. Tool failure reporting.
10. Duplicate action prevention.
11. Integration revocation.
12. Cost and usage warnings.
13. Restricted financial actions.
14. Restricted email actions.
15. Restricted publishing actions.

Use sample accounts and sample data where possible.

Document actual test results and evidence.

## 15. IMPLEMENTATION PLAN

Recommend staged implementation:

Phase 1 — Inventory existing tools and integrations.

Phase 2 — Create the tool catalog.

Phase 3 — Define employee permission requirements.

Phase 4 — Establish secure authentication.

Phase 5 — Implement the controlled tool execution process.

Phase 6 — Connect the first approved read-only integrations.

Phase 7 — Test employee access and restrictions.

Phase 8 — Implement approved draft and reversible workflows.

Phase 9 — Add tool activity reporting.

Phase 10 — Expand integrations only after successful verification.

Begin with one employee workflow and prove it works before expanding to all seven employees.

## 16. REQUIRED DELIVERABLES

Produce:

1. Existing tool and integration inventory.
2. Integration status report.
3. Seven-employee tool requirements matrix.
4. Tool catalog specification.
5. Standard permission model.
6. Owner approval workflow.
7. Authentication and credential security design.
8. Controlled tool execution architecture.
9. Tool failure and recovery procedures.
10. Employee handoff specification.
11. Tool audit and activity reporting design.
12. Gina Business Center integration management specification.
13. Cost and usage assessment.
14. Testing plan and actual results.
15. Staged implementation roadmap.
16. Decisions requiring John's approval.

## 17. FINAL INSTRUCTION

Build a practical tool and integration framework that allows the seven AI employees to perform real work safely.

Every employee must have clear responsibilities, approved tools, limited permissions, and documented procedures.

Never assume an integration exists or works without verification.

Never expose credentials or sensitive information.

Never bypass the [JOHN-APPROVAL] process.

Do not connect accounts, change permissions, purchase services, execute restricted actions, or make external commitments without John's explicit authorization.

John retains final authority over all business systems, tools, integrations, permissions, and spending.
