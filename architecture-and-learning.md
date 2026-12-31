# Project Architecture and Key Learnings

## 1. Project overview

The DPDPA Statutory Compliance Toolkit is a documentation-led legal-tech prototype. It translates selected statutory topics into structured worksheets and model documents for a fictional SaaS HR/payroll company.

## 2. Proposed modules

### A. Statutory mapping
A table links Act provisions and applicable Rules to possible controls, evidence, owners and research sources.

### B. Privacy notice builder (planned)
A future form may collect organisation details, categories of personal data, purposes, contact information and rights/grievance channels, then assemble a draft notice. The output must be reviewed by a qualified person before use.

### C. Consent workflow (planned)
A demonstration may show a clear consent choice, a record of the choice, and a withdrawal route. It must not imply that consent is required where another lawful ground applies.

### D. RoPA worksheet
A CSV template records processing activity, data categories, purposes, data subjects, recipients, retention, security measures and legal basis.

### E. Compliance checklist
A checklist helps identify missing documentation and follow-up questions. It is not an automated legal determination.

## 3. Data flow (illustrative)

1. Business customer configures an HR/payroll workspace.
2. Employee information is entered or imported.
3. NovaHR processes information for the documented service purpose.
4. Access is limited to authorised roles.
5. Data is retained or erased according to documented instructions and applicable legal requirements.
6. Requests, grievances and security incidents are routed to designated owners.

This is a conceptual flow, not a description of an implemented production system.

## 4. Technical status

Current version: documentation prototype.

- No live database.
- No real personal data.
- No production authentication or access control.
- No automated legal advice.
- No actual consent-recording backend.
- No live statutory filing or breach-notification integration.

If a working interface is later added, document the technology stack, validation, storage, security, testing and limitations accurately.

## 5. Key learning objectives

- Interpret statutory provisions and distinguish Act requirements from Rules.
- Identify Data Fiduciary and Data Processor roles based on actual processing.
- Translate legal requirements into operational controls and evidence.
- Draft privacy notices and consent workflows.
- Map data processing and retention.
- Identify legal uncertainty and verify primary sources.
- Communicate technical assumptions and limitations transparently.

## 6. Further development plan

1. Verify and complete the statutory mapping.
2. Add official-source references and a commencement tracker.
3. Review the model notice and consent workflow.
4. Populate the RoPA with fictional examples.
5. Add tests or a simple interface only if implemented.
6. Obtain legal/mentor review before treating documents as operational templates.
