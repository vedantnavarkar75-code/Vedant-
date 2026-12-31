# Consent and Withdrawal Workflow — Template

**Case study:** NovaHR Technologies Private Limited (fictional)  
**Status:** Educational design; not a live consent system.

## 1. Design principles

Where consent is the applicable ground for processing:
- Make the request clear, specific and understandable.
- Identify the purpose and relevant personal data.
- Avoid pre-ticked boxes and manipulative interface patterns.
- Do not bundle unrelated purposes into one choice.
- Make withdrawal as easy as giving consent, subject to the Act and applicable Rules.
- Explain the consequences of refusing or withdrawing consent where relevant.
- Keep a record of the notice version and the user's action.

Consent should not be requested for processing that relies on a different applicable statutory ground. Assess each purpose separately.

## 2. Example consent screen (illustrative)

**Purpose:** [Describe one specific purpose]

**Personal data involved:** [List the relevant categories]

**Why it is needed:** [Explain the purpose in plain language]

[ ] I consent to the processing described above for this purpose.

Buttons:
- **Agree**
- **Do not agree**

Do not make the consent box pre-selected. Do not make unrelated service features conditional on optional consent unless legally justified.

## 3. Consent record fields

| Field | Example / instruction |
|---|---|
| Record ID | Unique internal reference |
| Data Principal reference | Use a pseudonymous identifier in the demo |
| Purpose | Specific purpose |
| Data categories | Categories covered by the consent |
| Notice version | Version shown at the time |
| Action | Granted / refused / withdrawn |
| Timestamp | Date and time with timezone |
| Collection channel | Web / app / other |
| Withdrawal channel | Available route |
| Evidence reference | Secure record reference; do not expose personal data in this public repository |

## 4. Withdrawal workflow

1. Data Principal submits a withdrawal request through [channel].
2. Organisation verifies the request proportionately.
3. Request is routed to the responsible team.
4. Processing based on that consent is stopped, subject to applicable law and any other valid ground for processing.
5. Relevant processors are informed where required.
6. The outcome and timestamp are recorded.
7. The Data Principal is informed of the outcome.

## 5. Anti-dark-pattern review

- [ ] Agree and refuse choices are presented fairly.
- [ ] No pre-ticked consent.
- [ ] No confusing or misleading wording.
- [ ] No unnecessary repeated prompts.
- [ ] Withdrawal route is easy to find and use.
- [ ] Optional purposes are separated.
- [ ] No false urgency or shame-based language.
- [ ] Interface behaviour matches the notice.

## 6. Important limitation

This template does not implement consent capture, identity verification, audit logging or withdrawal propagation. Those features would require a tested technical implementation and appropriate security controls.
