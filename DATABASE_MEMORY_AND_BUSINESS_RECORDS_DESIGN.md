
# ROUND 3 — DATABASE, MEMORY & BUSINESS RECORDS DESIGN

## Assignment

Design the information storage, memory, and business-record system for Affiliate Media Hub and the private Gina Business Center.

This is a planning and design assignment only.

Do not install, purchase, connect, migrate, delete, or modify any database or storage service. Do not change the existing applications.

Wait for owner approval before implementation.

## 1. Inspect What Already Exists

Review the Round 2 technical audit and inspect the existing project documentation.

Identify:
- Current Google Drive folders and documents.
- Existing Google Sheets and business records.
- Existing application storage and localStorage usage.
- Existing GitHub repository structure.
- Existing Vercel project configuration.
- Any existing database or persistent storage connections.
- Existing agent memory or task-history mechanisms.

Clearly distinguish verified functionality from proposed functionality.

Do not assume that a feature works merely because a document describes it.

## 2. Design the Business Memory System

Design a structured system that can preserve:

- Owner instructions and approved decisions.
- Business policies and operating procedures.
- Agent identities, roles, and responsibilities.
- Current projects and project status.
- Tasks, assignments, and deadlines.
- Completed work and verification evidence.
- Problems, corrections, and lessons learned.
- Important conversations and their business decisions.
- Approval records and permission restrictions.

Explain how information will be organized, searched, retrieved, updated, and retained.

## 3. Design Individual Agent Memory

Each AI employee needs access to the information necessary for its job.

Design:
- Shared company knowledge.
- Individual agent workspaces.
- Role-based information access.
- Agent task history.
- Handoffs between agents.
- Conflict resolution when instructions disagree.
- A method for identifying outdated information.

Ziva remains the chief coordinator. The owner retains final authority.

## 4. Design the Business Records System

Plan records for:

- Email reviews and summaries.
- Bills and financial administration.
- Job and career records.
- Creative production and publishing records.
- Affiliate business operations.
- Customer inquiries.
- Telephone receptionist messages.
- Daily and weekly reports.
- Completed tasks and supporting evidence.

Every record should have a clear owner, date, status, and history when applicable.

## 5. Design the Approval and Audit Trail

The system must preserve:

- Who requested an action.
- Which agent handled it.
- What action was proposed.
- Whether owner approval was required.
- Whether approval was granted or denied.
- What was actually completed.
- When it happened.
- Evidence that supports the completion claim.

The marker [JOHN-APPROVAL] must remain the owner approval gate.

No agent may independently:
- Send emails.
- Permanently delete or archive records.
- Spend money.
- Purchase subscriptions.
- Sign agreements.
- Make commitments on behalf of the owner.
- Change access permissions.
- Publish business content without authorization.

## 6. Evaluate Storage Options

Compare the existing available options first.

Consider:
- Google Drive and Sheets.
- Existing application storage.
- GitHub for version-controlled documentation.
- Existing Vercel-supported storage options.
- Other solutions only if genuinely necessary.

For each option explain:
- What it would store.
- Advantages and disadvantages.
- Security and backup considerations.
- Whether it creates another system to maintain.
- Known or potential costs.
- Whether it can work with our existing setup.

Do not recommend a paid service without identifying the cost and explaining why existing free options are insufficient.

## 7. Backup and Recovery

Design a plan for:
- Regular backups.
- Recovery from accidental changes.
- Preserving historical records.
- Preventing one agent from overwriting another agent's work.
- Recovering important business instructions if an application fails.

## 8. Required Deliverables

Produce:

1. A diagram or written explanation of the proposed information architecture.
2. A list of existing storage systems and their verified capabilities.
3. A proposed business memory structure.
4. An individual agent memory design.
5. A business records catalog.
6. An owner approval and audit-trail design.
7. Backup and recovery recommendations.
8. A comparison of storage options and estimated costs.
9. A list of decisions requiring owner approval.
10. A recommended implementation sequence.

## 9. Owner Protection

This assignment authorizes research and design only.

Do not create accounts, enable services, connect external systems, modify existing files, migrate records, or incur costs.

Clearly label every recommendation as either:
- Already available and verified.
- Available but not yet configured.
- Proposed and requiring approval.
- Not currently supported or unknown.

End with a concise report explaining what the system should look like and what decisions the owner must make next.
