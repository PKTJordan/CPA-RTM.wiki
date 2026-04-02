# Rules and Regulations Applicable for CPAs Using AI

*A reference guide to the federal regulations, professional standards, and state laws that govern AI use in CPA practice*

---

> **IMPORTANT DISCLAIMER**
> This document is provided by PK Tech for informational purposes only and does not constitute legal advice. PK Tech is a managed IT services provider, not a law firm. The information contained herein reflects publicly available guidance from federal agencies, professional standards bodies, and state regulators as of the date of publication, but requirements can change. CPA firms should consult qualified legal counsel to confirm obligations specific to their practice, the states in which they operate, and any applicable regulatory requirements before making decisions about AI adoption, AI tool selection, or AI use in client engagements.

---

## Introduction

This document serves as a centralized reference for Certified Public Accountants (CPAs) and accounting professionals navigating the use of artificial intelligence (AI) tools in their practice. As AI adoption accelerates across the profession, CPAs face obligations under federal law, professional standards, and state regulations that govern how AI may be used in client engagements, tax practice, audit work, and data handling.

This document is maintained as a living reference. All cited sources link to official government (.gov), professional organization (.org), or otherwise authoritative sources.

---

## Quick Reference: Regulations and Standards Applicable to CPAs Using AI

The table below summarizes the primary rules that apply when CPAs use AI tools. Always apply the most stringent requirement when multiple rules overlap.

| Regulation / Standard | How It Applies to CPAs Using AI | Authority |
|---|---|---|
| IRS Circular 230 (31 CFR Part 10) | Competence, diligence, and accuracy standards apply fully to AI-assisted tax work. The practitioner — not the AI tool — remains responsible for all advice and return positions. | IRS |
| IRS Publication 4557 | AI tools that process taxpayer data must meet the same administrative, technical, and physical safeguard standards as any other system in the firm. Annual security plan review is required. | IRS |
| FTC Safeguards Rule (16 CFR Part 314) | Tax preparers classified as financial institutions under GLBA must include AI tools in their written information security program (WISP). | FTC / GLBA |
| SEC Cybersecurity Disclosure Rules (17 CFR Parts 229, 249) | CPAs advising public company clients must understand AI-related cybersecurity risks that may trigger material incident disclosure obligations. | SEC |
| NIST AI Risk Management Framework (AI RMF 1.0) | Voluntary but widely adopted framework for identifying and managing AI-related risks. Recommended baseline for firms evaluating or deploying AI tools. | NIST |
| AICPA Code of Professional Conduct | Integrity, objectivity, due care, and client confidentiality standards (ET 1.300, 1.310, 0.300, 1.700) apply in full to AI-assisted work. Uploading client data to AI tools without a data processing agreement may violate ET 1.700.001. | AICPA |
| AICPA Statements on Standards for Tax Services (SSTSs) | Members remain responsible for all tax return positions regardless of AI involvement. SSTS No. 1 applies to any position taken using AI-generated analysis. | AICPA |
| AICPA Statements on Auditing Standards (SASs) | AI tools used in engagements are treated as audit tools under GAAS. The auditor retains full responsibility for procedures and conclusions. | AICPA |
| PCAOB AS 1105 | Existing audit evidence standards apply when AI tools are used in public company audits. No AI-specific standard yet; IT general control standards apply. | PCAOB |
| California CCPA / CPRA | AI processing of personal data belonging to California residents must comply with consumer privacy rights, including purpose limitation and data minimization. | CA DOJ |
| Colorado AI Act (SB 24-205) | CPAs using AI in high-risk decisions affecting consumers (e.g., credit assessments, tax filing recommendations) may be subject to state-level requirements. | CO AG |
| Gramm-Leach-Bliley Act (GLBA) | CPA firms providing financial or tax services must cover AI tools in their information security programs and protect nonpublic personal information (NPI). | FTC |
| HIPAA | AI vendors that process protected health information (PHI) on behalf of a covered entity require a Business Associate Agreement (BAA) and must meet HIPAA security standards. | HHS |

---

## Federal Regulations and Agency Guidance

### Internal Revenue Service (IRS)

**Circular 230 (31 C.F.R. Part 10)**
Circular 230 governs the practice of attorneys, CPAs, enrolled agents, and other practitioners before the IRS. While it does not address AI directly, its standards of competence, diligence, and accuracy apply to AI-assisted tax work. A practitioner remains responsible for the accuracy of any advice or return prepared with AI assistance.

Relevant sections: Section 10.22 (Diligence as to Accuracy), Section 10.33 (Best Practices), Section 10.34 (Standards with Respect to Tax Returns)

**References:** [Circular 230 (IRS)](https://www.irs.gov/tax-professionals/circular-230-tax-professionals) | [31 CFR Part 10 (eCFR)](https://www.ecfr.gov/current/title-31/subtitle-A/part-10)

---

**IRS Ongoing Guidance on Generative AI**
The IRS has acknowledged the use of AI in tax administration and is actively evaluating its use by practitioners. CPAs should monitor the IRS Newsroom and Tax Pro Center for updated guidance.

**References:** [IRS Strategic Operating Plan (AI Initiatives)](https://www.irs.gov/about-irs/strategic-plan) | [IRS Tax Pro Center](https://www.irs.gov/tax-professionals)

---

**IRS Data Safeguards (Publication 4557)**
Publication 4557 outlines data safeguard requirements for tax preparers handling taxpayer information. When AI tools process taxpayer data, preparers must ensure those tools meet the same safeguard standards as any other system.

**References:** [IRS Publication 4557 (PDF)](https://www.irs.gov/pub/irs-pdf/p4557.pdf)

---

**FTC Safeguards Rule (16 C.F.R. Part 314)**
Tax preparers are considered "financial institutions" under the Gramm-Leach-Bliley Act (GLBA). The FTC's Safeguards Rule requires a written information security program (WISP). AI tools that handle customer financial data fall within scope of that requirement.

**References:** [FTC Safeguards Rule (FTC.gov)](https://www.ftc.gov/business-guidance/privacy-security/gramm-leach-bliley-act) | [16 CFR Part 314 (eCFR)](https://www.ecfr.gov/current/title-16/chapter-I/subchapter-C/part-314)

---

### Securities and Exchange Commission (SEC)

**AI Use in Financial Reporting and Auditing**
The SEC has issued statements on the use of AI by registrants and their auditors. Under existing securities law, management and auditors retain full responsibility for the accuracy of financial disclosures regardless of AI involvement. Staff Accounting Bulletins (SABs) and interpretive releases address auditor responsibilities in this area.

**References:** [SEC Division of Corporation Finance Guidance](https://www.sec.gov/divisions/corpfin/guidance)

---

**SEC Cybersecurity Disclosure Rules (17 C.F.R. Parts 229 and 249)**
Effective December 2023, public companies must disclose material cybersecurity incidents and describe their cybersecurity risk management programs. CPAs advising public clients on AI-related cybersecurity risks should be familiar with these requirements.

**References:** [SEC Final Rule 33-11216 (PDF)](https://www.sec.gov/rules/final/2023/33-11216.pdf)

---

### Federal Trade Commission (FTC)

**FTC Guidance on AI Use**
The FTC has issued guidance stating that companies using AI are responsible for ensuring their AI tools operate in a fair, transparent, and non-deceptive manner. CPAs in advisory roles should be aware of this guidance when recommending AI tools to clients.

**References:** [Aiming for Truth, Fairness, and Equity in Your Company's Use of AI (FTC)](https://www.ftc.gov/business-guidance/blog/2021/04/aiming-truth-fairness-equity-your-companys-use-ai)

---

### Executive Orders and National AI Policy

**Executive Order 14110 on Safe, Secure, and Trustworthy AI (October 2023)**
This order directs federal agencies to develop standards for AI safety and security. While directed at federal agencies, it signals the regulatory direction that will affect professional service providers.

**References:** [Executive Order 14110 (Federal Register)](https://www.federalregister.gov/documents/2023/11/01/2023-24283/safe-secure-and-trustworthy-development-and-use-of-artificial-intelligence)

---

**NIST AI Risk Management Framework (AI RMF 1.0)**
NIST published the AI RMF to help organizations manage risks associated with AI systems. CPAs managing AI risk for clients or within their own firms can use this framework as a baseline.

**References:** [NIST AI RMF 1.0 (PDF)](https://www.nist.gov/system/files/documents/2023/01/26/AI%20RMF%201.0.pdf) | [NIST AI RMF Overview](https://www.nist.gov/artificial-intelligence/ai-risk-management-framework)

---

## Professional Standards

### AICPA

**AICPA Code of Professional Conduct**
The AICPA Code applies in full to AI-assisted work. Key principles include:

- **ET Section 1.300.001 (Integrity and Objectivity):** Members must be free from conflicts of interest and must not misrepresent facts. AI outputs must be reviewed for accuracy before use.
- **ET Section 1.310.001 (Acts Discreditable):** Using AI in a manner that produces false or misleading results and presenting those results as professional work may constitute a discreditable act.
- **ET Section 0.300.050 (Due Care):** Members must maintain competence. Using AI tools without understanding their limitations may violate the due care standard.
- **ET Section 1.700.001 (Confidential Client Information):** Members are prohibited from disclosing confidential client information without client consent. Uploading client data to third-party AI tools without a proper data processing agreement or client consent may violate this section.

**References:** [AICPA Code of Professional Conduct](https://pub.aicpa.org/codeofconduct/ethicsresources.aspx)

---

**AICPA Statements on Standards for Tax Services (SSTSs)**
The SSTSs establish standards for members in tax practice. When AI is used to prepare or review returns, the member remains responsible for ensuring that all positions meet the standards required by SSTS No. 1 (Tax Return Positions).

**References:** [Statements on Standards for Tax Services (AICPA)](https://www.aicpa.org/resources/download/statements-on-standards-for-tax-services-effective-january-1-2024)

---

**AICPA Statements on Auditing Standards (SASs)**
Auditors using AI-assisted tools remain fully responsible for audit procedures and conclusions under GAAS. The AICPA has noted that AI tools qualify as "audit tools" subject to the same oversight requirements as any other technology used in an engagement.

**References:** [AICPA Clarified Statements on Auditing Standards](https://www.aicpa.org/research/standards/auditattest/clarifiedsas.html)

---

**AICPA Resources on AI in Accounting**
The AICPA has published guidance and toolkits for practitioners evaluating AI adoption, including considerations for client confidentiality, quality management, and professional responsibility.

**References:** [Considerations for Implementing AI in Accounting (AICPA-CIMA)](https://www.aicpa-cima.com/professional-insights/download/considerations-for-implementing-ai-in-accounting)

---

### PCAOB

**PCAOB Standards and AI in Audits**
The PCAOB has not yet issued AI-specific standards, but existing standards on the use of the work of specialists and on IT general controls apply when auditors use AI tools. The PCAOB has signaled it is monitoring AI use in audits.

**References:** [PCAOB AS 1105 (Audit Evidence)](https://pcaobus.org/Standards/Auditing/Pages/AS1105.aspx) | [PCAOB News and Releases](https://pcaobus.org/News/Releases)

---

### NASBA

**CPA Licensure and Continuing Education**
NASBA and state boards are beginning to incorporate AI literacy into CPE requirements. CPAs should verify their state board's current CPE guidance, as some states are adding technology-related CPE requirements.

**References:** [NASBA State Board Directory](https://nasba.org/stateboards/)

---

## State-Level Regulations

State-level AI regulation is an evolving area. CPAs must comply with both state CPA licensing requirements and any applicable state AI or privacy laws. Selected examples:

### California

**California Consumer Privacy Act (CCPA) / California Privacy Rights Act (CPRA)**
California residents have rights over their personal data, including data processed by AI systems. CPAs handling California client data must ensure AI tools comply with CCPA/CPRA requirements, including purpose limitation and data minimization.

**References:** [California Consumer Privacy Act (CA DOJ)](https://oag.ca.gov/privacy/ccpa)

---

**California AI Legislation**
California has been active in AI regulation. CPAs in California or serving California clients should monitor the California Legislature for AI-related bills.

**References:** [California Legislature](https://leginfo.legislature.ca.gov)

---

### Colorado

**Colorado Privacy Act and Colorado AI Act (SB 24-205)**
Colorado enacted one of the first state AI laws specifically addressing high-risk AI systems. CPAs using AI in decisions that could have significant effects on consumers (such as credit assessments or tax filing) should assess whether their tools qualify as high-risk under this law.

**References:** [Colorado Privacy Act (CO AG)](https://coag.gov/resources/colorado-privacy-act/)

---

### Virginia, Texas, and Other States

Many states have enacted or are considering consumer data privacy laws that affect how AI may process personal information. CPAs should review the applicable laws in each state where they maintain clients.

**References:** [U.S. State Privacy Legislation Tracker (IAPP)](https://iapp.org/resources/article/us-state-privacy-legislation-tracker/)

---

## Data Privacy and Security

### Gramm-Leach-Bliley Act (GLBA)

CPAs who provide financial or tax services are covered financial institutions under GLBA. They are required to implement a written information security program (WISP) that covers all systems handling nonpublic personal information (NPI), including AI tools.

**References:** [Gramm-Leach-Bliley Act (FTC)](https://www.ftc.gov/business-guidance/privacy-security/gramm-leach-bliley-act) | [16 CFR Part 314 (eCFR)](https://www.ecfr.gov/current/title-16/chapter-I/subchapter-C/part-314)

---

### HIPAA

CPAs working with healthcare clients may encounter protected health information (PHI). If AI tools process PHI, those tools and any third-party vendors must comply with HIPAA. A Business Associate Agreement (BAA) is required from any AI vendor handling PHI on behalf of a covered entity.

**References:** [HIPAA for Professionals (HHS)](https://www.hhs.gov/hipaa/for-professionals/index.html)

---

### IRS Publication 4557 (Data Safeguards for Tax Professionals)

Tax return preparers must protect taxpayer data using administrative, technical, and physical safeguards. AI tools used in tax preparation must be evaluated against these requirements. Annual data security plan review is required.

**References:** [IRS Publication 4557 (PDF)](https://www.irs.gov/pub/irs-pdf/p4557.pdf)

---

## About PK Tech

PK Tech is a managed IT services provider (MSP) holding AICPA SOC 2 Type II attestation, specializing in serving CPA firms and financial services organizations. We help accounting firms build secure, compliant IT environments that support their regulatory and client service obligations.

For more information, visit [pktech.net](https://pktech.net).

---

## Acronyms

| Acronym | Full Name | Description |
|---|---|---|
| AICPA | American Institute of Certified Public Accountants | The national professional organization for CPAs in the United States that sets ethical and technical standards for the profession. |
| BAA | Business Associate Agreement | A contract required under HIPAA between a covered entity and a vendor that handles protected health information on its behalf. |
| CCPA | California Consumer Privacy Act | A California state law that grants consumers rights over their personal data and imposes obligations on businesses that collect or process it. |
| CPE | Continuing Professional Education | Ongoing education required to maintain a CPA license. |
| CPRA | California Privacy Rights Act | A 2020 California ballot initiative that significantly expanded the CCPA and created the California Privacy Protection Agency. |
| DPA | Data Processing Agreement | A contract governing how a vendor may process personal data on behalf of a controller, required under GDPR and many state privacy laws. |
| FTC | Federal Trade Commission | A U.S. federal agency responsible for consumer protection and enforcing data security laws including the Safeguards Rule. |
| GAAS | Generally Accepted Auditing Standards | Standards issued by the AICPA that govern the conduct of audits of non-public companies in the United States. |
| GLBA | Gramm-Leach-Bliley Act | A federal law requiring financial institutions, including tax preparers, to protect consumer financial information and implement data security programs. |
| HIPAA | Health Insurance Portability and Accountability Act | A federal law establishing standards for the protection of protected health information. |
| IRS | Internal Revenue Service | The U.S. federal tax collection agency responsible for administering the Internal Revenue Code. |
| NASBA | National Association of State Boards of Accountancy | An organization representing the 55 U.S. boards of accountancy that regulate the CPA profession. |
| NIST | National Institute of Standards and Technology | A federal agency that develops technology standards, including the AI Risk Management Framework. |
| NPI | Nonpublic Personal Information | Personally identifiable financial information that is not publicly available, protected under GLBA. |
| PCAOB | Public Company Accounting Oversight Board | A nonprofit corporation established by SOX to oversee the audits of public companies and SEC-registered broker-dealers. |
| PHI | Protected Health Information | Individually identifiable health information protected under HIPAA. |
| SAB | Staff Accounting Bulletin | Interpretive guidance issued by the SEC staff on accounting and financial reporting topics. |
| SAS | Statement on Auditing Standards | Authoritative guidance issued by the AICPA's Auditing Standards Board governing audit engagements of non-public entities. |
| SEC | Securities and Exchange Commission | The U.S. federal agency that regulates securities markets and oversees public company financial reporting. |
| SOC 2 | Service Organization Control 2 | An AICPA auditing standard that evaluates a service organization's controls related to security, availability, processing integrity, confidentiality, and privacy. |
| SOX | Sarbanes-Oxley Act | A 2002 federal law that established audit and financial reporting requirements for public companies and created the PCAOB. |
| SSTS | Statements on Standards for Tax Services | AICPA standards governing the conduct of members engaged in tax practice. |
| WISP | Written Information Security Plan | A documented data security program required under the FTC Safeguards Rule for tax preparers and other financial institutions. |

---

## Changes and Updates

- **v1.0 (2026-04-01):** Initial document created. Includes federal regulations (IRS Circular 230, FTC Safeguards Rule, SEC cybersecurity rules, EO 14110, NIST AI RMF), professional standards (AICPA Code, SSTSs, SASs, PCAOB), state regulations (California, Colorado), and data privacy requirements (GLBA, HIPAA, AICPA confidentiality).
  - **v1.1 (2026-04-01):** Removed document retention quick reference section (not relevant to AI wiki). Removed table of contents. Updated reference style to inline pipe-separated links. Added PK Tech disclaimer and subtitle. Updated acronym table to three-column format; added SOC 2; removed retention-only entries.
  - **v1.2 (2026-04-01):** Fixed IRS AI guidance reference to point to IRS Strategic Operating Plan instead of generic newsroom URL. Added quick reference table summarizing regulations, CPA applicability, and authority. Removed AI and CPA from acronym table.
