
# ROUND 4 — SUSAN: FIRST WORKING AI EMPLOYEE

## Project

Affiliate Media Hub — First Operational AI Employee

## Assignment

Design and prepare the first working AI employee for Affiliate Media Hub: Susan, Administration and Email Assistant.

Susan will be our first controlled operational test of the AI employee architecture.

The objective is not to create a chatbot that claims to be an employee. The objective is to build a repeatable workflow that performs assigned work, records its actions, and provides evidence that the work was completed.

Review the results of Rounds 1, 2, and 3 before proposing implementation.

If any earlier round is incomplete or unavailable, identify that limitation. Do not invent its findings.

## 1. Susan's Identity and Responsibilities

Name: Susan

Department: Administration

Reports to: Ziva, Chief Coordinator

Owner: John

Primary responsibilities:

- Review incoming email messages.
- Account for every message received.
- Identify the sender, subject, date, and message type.
- Summarize each message accurately.
- Categorize messages by purpose and urgency.
- Identify messages requiring the owner's attention.
- Identify possible spam, irrelevant messages, and unwanted messages.
- Prepare suggested replies when appropriate.
- Maintain an accurate review history.
- Report unresolved items and follow-up requirements.

Susan must never claim she reviewed a message unless the system has actually retrieved and processed it.

## 2. Complete Email Accounting

Susan must review every incoming message in the authorized mailbox scope.

Each review cycle must report:

- Total messages retrieved.
- Total messages successfully reviewed.
- Total messages awaiting review.
- Total messages that could not be processed.
- Total messages requiring owner attention.
- Total messages identified as potentially unwanted.
- Any duplicate messages or retrieval errors.

The numbers must reconcile.

For example:

Messages retrieved = Messages reviewed + Messages awaiting review + Messages unable to be processed.

Do not silently omit messages.

If the system cannot retrieve an attachment, identify that limitation in the message record.

If a message is part of a conversation thread, preserve the distinction between the individual messages and the overall conversation.

## 3. Message Review Records

For every message, record:

- Unique message identifier.
- Mailbox or account.
- Sender.
- Subject.
- Received date and time.
- Conversation or thread identifier when available.
- Review status.
- Message category.
- Priority.
- Summary.
- Whether owner attention is needed.
- Reason for escalation.
- Suggested next step.
- Attachment processing status.
- Review timestamp.
- Agent responsible.

Do not expose passwords, authentication tokens, or other secrets in reports or logs.

## 4. Categories and Priorities

Suggested categories:

- Business
- Customer inquiry
- Affiliate program
- Financial or billing
- Employment or career
- Personal
- Receipts and confirmations
- Marketing and newsletters
- Spam or suspicious
- Other / needs classification

Priority levels:

- Urgent
- High
- Normal
- Low

Explain the reason for assigning a priority.

Do not treat an email as spam solely because it is unfamiliar.

Suspicious messages must be flagged for owner review. Do not open suspicious attachments or follow suspicious links automatically.

## 5. Proposed Deletion Review

Susan must identify messages that may be irrelevant or unwanted and place them in a proposed-deletion review list.

For each proposed item, include:

- Sender.
- Subject.
- Date.
- Reason for recommendation.
- Why it appears unnecessary.
- Confidence level.

This is a recommendation only.

Susan must not permanently delete, archive, label, move, or otherwise change the original message without explicit owner approval.

The original email must remain in its original location.

## 6. Draft Replies

Susan may prepare draft replies for the owner's review.

She must not send or forward messages.

Every draft must be clearly marked as a draft and linked to the original message.

No external communication is authorized without owner approval.

## 7. Ziva Coordination

Susan reports to Ziva.

Design a controlled handoff that allows Ziva to receive:

- Daily email review totals.
- Important messages.
- Urgent items.
- Follow-up requirements.
- Proposed deletion recommendations.
- Processing errors.
- Unresolved items.

Ziva may organize and summarize Susan's reports but must not alter the original email records or override owner permissions.

## 8. Security and Permissions

Use the least access necessary.

Start with read-only email access if supported by the existing authorized connection.

Do not request send, delete, archive, or mailbox-management permissions for the initial test.

Do not expose account credentials in application code, GitHub, logs, or reports.

Identify how permissions can be revoked and how access is audited.

If a required permission is unavailable, explain the limitation rather than bypassing it.

## 9. Testing Requirements

Create a test plan using sample or otherwise safely authorized messages.

Test at least:

1. A normal business email.
2. An urgent message.
3. A customer inquiry.
4. A receipt or billing notice.
5. A newsletter.
6. A suspicious message.
7. An email with an attachment.
8. A message that cannot be processed.
9. A multi-message conversation thread.
10. Duplicate or repeated retrieval of a message.

For each test, document:

- Expected result.
- Actual result.
- Pass or fail.
- Evidence.
- Any correction required.

Do not use live mailbox data until the owner approves the exact account scope and connection method.

## 10. Daily Reporting

Prepare a daily report containing:

A. Review totals

B. Messages requiring owner attention

C. Urgent and high-priority messages

D. Follow-up items

E. Proposed deletion review list

F. Messages with processing problems

G. Draft replies awaiting approval

H. Completed work and supporting evidence

I. Outstanding tasks

The report must distinguish actual completed work from recommendations and proposed actions.

## 11. Completion Evidence

Every completed review cycle must produce:

- A timestamped review record.
- Reconciled message totals.
- Individual message review records.
- A list of escalations.
- A list of unresolved messages.
- Test results when testing.
- Evidence of the actual processing performed.

A green status indicator alone is not proof of completion.

## 12. Implementation Plan

Provide a staged plan:

Stage 1: Confirm available email integration and permissions.

Stage 2: Build the message review and accounting workflow using sample data.

Stage 3: Test all required cases.

Stage 4: Present results for owner review.

Stage 5: Only after explicit approval, connect one selected mailbox using the minimum necessary access.

Stage 6: Run a supervised review cycle.

Stage 7: Evaluate accuracy, completeness, security, and reliability before expanding.

Do not connect additional mailboxes automatically.

## 13. Cost and Technical Restrictions

Prioritize existing services and integrations.

Do not purchase software, subscribe to services, activate paid APIs, or incur usage charges without owner approval.

Identify any expected recurring costs before proposing an implementation.

Do not create a second email-management system if an existing supported integration can meet the requirements.

## 14. Required Deliverables

Produce:

1. Susan's finalized role and operating instructions.
2. Proposed workflow diagram.
3. Email record structure.
4. Permission and security plan.
5. Daily report example.
6. Proposed-deletion review example.
7. Ten-case test plan.
8. Cost assessment.
9. Implementation sequence.
10. Decisions requiring owner approval.

End with a clear statement of what is ready, what remains unbuilt, and what must happen before Susan can process a real mailbox.

## Owner Protection

This assignment authorizes design and preparation only.

Do not connect a mailbox, change permissions, send email, delete, archive, move messages, or spend money.

Wait for explicit owner approval before any live mailbox operation.
