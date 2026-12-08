
# ROUND 8 — AI TELEPHONE RECEPTIONIST DESIGN AND IMPLEMENTATION

## Project

Affiliate Media Hub — AI Telephone Receptionist

## Assignment

Research and design an AI-powered telephone receptionist for Affiliate Media Hub.

The receptionist should answer incoming business calls professionally, identify caller needs, answer approved questions, take accurate messages, and escalate important matters to John.

Review Rounds 1–7 and the existing technical audit before making recommendations.

Clearly distinguish verified existing capabilities from proposed functionality.

This assignment authorizes research and design only.

Do not purchase telephone numbers, activate phone services, create paid accounts, connect external services, or publish a business telephone number without owner approval.

## 1. Receptionist Identity and Purpose

Design a professional AI telephone receptionist for Affiliate Media Hub.

Primary responsibilities:

- Answer incoming calls.
- Identify itself as an AI assistant when appropriate.
- Give a professional business greeting.
- Identify the caller's reason for calling.
- Answer approved business questions.
- Capture caller information.
- Take accurate messages.
- Identify urgent matters.
- Escalate calls requiring the owner's attention.
- Produce a written call summary.
- Preserve an accurate call history according to the approved retention policy.

The receptionist must never pretend to be John or claim to be a human employee.

## 2. Standard Call Flow

Design a complete incoming-call workflow.

Suggested process:

1. Answer the call.
2. Deliver an approved greeting.
3. Ask how the caller can be helped.
4. Identify the caller's intent.
5. Determine whether the request falls within approved responsibilities.
6. Answer from approved business information.
7. Ask whether the caller needs additional assistance.
8. Capture a message if needed.
9. Confirm important message details with the caller.
10. Close the call professionally.
11. Produce a call record and summary.
12. Notify the appropriate person when follow-up is required.

Do not invent answers when information is unavailable.

## 3. Caller Information

Design a structured message record containing:

- Unique call identifier.
- Date and time.
- Caller name.
- Callback number, if provided.
- Organization, if applicable.
- Reason for calling.
- Message details.
- Priority.
- Requested follow-up.
- Whether the caller expects a response.
- Escalation status.
- Call outcome.
- Processing status.
- Assigned employee.
- Supporting transcript or summary when available.

Collect only information necessary to handle the call.

## 4. Approved Questions and Business Knowledge

Design a controlled knowledge source for questions the receptionist may answer.

Potential topics:

- What Affiliate Media Hub does.
- Products and services actually offered.
- Website navigation.
- Business contact information.
- Customer inquiry procedures.
- Affiliate product information published on the approved website.
- Business hours.
- How callers can leave a message.

The receptionist must not invent:

- Product guarantees.
- Prices.
- Shipping commitments.
- Refund policies.
- Business partnerships.
- Customer account information.
- Financial commitments.
- Legal or professional advice.

If the answer is not in the approved knowledge base, the receptionist should take a message or escalate the call.

## 5. Call Escalation

Define which calls require owner attention.

Examples:

- Important customer complaints.
- Business partnership requests.
- Merchant or affiliate program inquiries.
- Legal notices.
- Financial matters.
- Urgent business problems.
- Requests for commitments or agreements.
- Questions outside the receptionist's authority.

Design escalation levels:

- Immediate attention.
- High priority.
- Normal follow-up.
- Informational.

The receptionist must not promise a callback time unless that commitment has been approved.

## 6. Live Transfer and Message Taking

Research whether the proposed telephone services support:

- Live call transfer.
- Transfer to the owner's existing phone.
- Message-taking when the owner is unavailable.
- Voicemail fallback.
- Notifications.
- Call summaries.
- Human takeover.
- Business-hours routing.

Identify which features are available, optional, or require additional costs.

Do not assume the owner wants calls transferred automatically.

Recommend safe default behavior when the owner is unavailable.

## 7. AI Voice and Conversation Quality

Evaluate voice and conversation requirements.

The receptionist should:

- Speak clearly.
- Sound professional and welcoming.
- Avoid interrupting callers.
- Allow callers time to finish speaking.
- Ask one clear question at a time.
- Confirm names and callback numbers when necessary.
- Handle accents and imperfect audio gracefully.
- Recognize when it does not understand.
- Offer message-taking rather than repeatedly guessing.

Research latency, voice quality, speech recognition, and interruption handling.

Do not promise human-level accuracy.

## 8. Telephone Technology Architecture

Research the components required:

- Telephone provider or telephony API.
- Business telephone number.
- Speech recognition.
- AI conversation engine.
- Text-to-speech voice.
- Call routing.
- Message storage.
- Notification system.
- Call logs and reporting.
- Integration with Gina Business Center.

Explain how these components communicate.

Consider whether an existing provider or application can meet the requirement.

Do not build a separate disconnected receptionist dashboard.

## 9. Provider and Cost Comparison

Research suitable providers and compare them.

Consider established telephone providers and AI voice platforms.

For each option document:

- Initial setup cost.
- Monthly phone number cost.
- Incoming call charges.
- Outgoing call charges, if applicable.
- AI voice costs.
- Speech recognition costs.
- Model usage costs.
- Recording and storage costs.
- Transfer costs.
- Usage limits.
- Cancellation terms.
- Geographic availability.
- Data handling and security.

Provide realistic example monthly costs for:

- Low call volume.
- Moderate call volume.
- Higher call volume.

Clearly state assumptions and distinguish published prices from estimates.

Do not select a provider or open an account.

## 10. Privacy, Recording, and Compliance

Research applicable requirements for:

- Call recording consent.
- AI disclosure.
- Caller privacy.
- Data retention.
- Access to recordings and transcripts.
- Secure storage.
- Caller information.
- Do-not-call and outbound calling restrictions if outbound features are considered.
- Applicable state and federal telephone requirements.

Do not assume that one state's rules apply everywhere.

Do not record calls until the legal and consent requirements have been reviewed and an approved recording policy exists.

Identify matters requiring professional legal review.

## 11. Gina Business Center Integration

Design a receptionist section inside the private business center.

The owner should eventually be able to view:

- Incoming call history.
- Caller information.
- Call summaries.
- Transcripts, if enabled.
- Messages.
- Priority level.
- Follow-up tasks.
- Escalations.
- Processing errors.
- Call statistics.

Design a handoff process to Susan for administration and Lauren for follow-up when appropriate.

Ziva should receive operational reports.

No agent may send external messages or make commitments without owner approval.

## 12. Testing Requirements

Design a test plan covering:

1. Normal incoming call.
2. Caller asking what the business does.
3. Customer product inquiry.
4. Caller leaving a message.
5. Caller providing an unclear callback number.
6. Urgent business matter.
7. Unsupported question.
8. Caller requesting a live person.
9. Owner unavailable.
10. Failed transfer.
11. Poor audio quality.
12. Caller interruption.
13. Caller requesting deletion of stored information.
14. System outage or provider failure.

Use simulated calls and test numbers before any public launch.

Record expected behavior, actual behavior, pass/fail, and evidence.

## 13. Reliability and Fallback

Design behavior for:

- Internet outage.
- AI service outage.
- Telephone provider outage.
- Failed speech recognition.
- Unavailable owner.
- Unavailable transfer destination.
- Missing caller details.
- Duplicate call records.

A failed AI conversation must not cause the caller's message to disappear.

Recommend a safe fallback such as voicemail or a conventional answering route where supported.

## 14. Owner Approval and Restrictions

The receptionist may:

- Answer approved questions.
- Collect messages.
- Summarize calls.
- Create internal follow-up recommendations.
- Notify authorized employees.

It may not independently:

- Spend money.
- Purchase products.
- Enter agreements.
- Promise refunds.
- Promise delivery dates.
- Make contractual commitments.
- Disclose private customer information.
- Send external messages.
- Publish or change business information.
- Change telephone settings or routing without approval.

All restricted actions require explicit [JOHN-APPROVAL].

## 15. Required Deliverables

Produce:

1. Telephone receptionist role definition.
2. Standard call script.
3. Call flow diagram.
4. Caller message record structure.
5. Approved knowledge-base design.
6. Escalation and transfer policy.
7. Telephone architecture diagram.
8. Provider comparison.
9. Low, moderate, and high usage cost estimates.
10. Privacy and compliance review.
11. Gina Business Center integration design.
12. Fourteen-case test plan.
13. Fallback and recovery plan.
14. Implementation sequence.
15. Decisions requiring owner approval.

## Owner Protection

This assignment authorizes research and design only.

Do not buy phone numbers, activate paid services, connect external accounts, record real calls, or publish a telephone number.

Wait for explicit owner approval before implementation.

End with a clear explanation of what is currently available, what must be built, expected costs, and the safest next step.
