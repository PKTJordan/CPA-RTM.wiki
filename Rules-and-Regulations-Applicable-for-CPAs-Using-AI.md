*A reference guide to the federal regulations, professional standards, and state laws that govern AI use in CPA practice*

---

> **IMPORTANT DISCLAIMER**
> This document is provided by PK Tech for informational purposes only and does not constitute legal advice. PK Tech is a managed IT services provider, not a law firm. The information contained herein reflects publicly available guidance from federal agencies, professional standards bodies, and state regulators as of the date of publication, but requirements can change. CPA firms should consult qualified legal counsel to confirm obligations specific to their practice, the states in which they operate, and any applicable regulatory requirements before making decisions about AI adoption, AI tool selection, or AI use in client engagements.

---

## Introduction

This document covers the federal regulations, professional standards, and state laws that CPAs must understand and comply with when using AI tools. These requirements apply across tax, audit, and client advisory work regardless of which AI tools a firm uses.

---

## Long Story Short - Here's the Takeaways

**1. Treat AI vendors like any other vendor with access to client data.**
Before connecting any AI tool to real client data, get a signed data processing agreement and confirm the vendor does not train their models on your client data. An AI tool with access to client financials or tax information carries the same obligations as any other third-party data processor. No agreement means you are likely in violation of AICPA ET 1.700.001 and GLBA before you have produced a single output.

**2. Put your AI use policy in writing.**
Your WISP already needs to cover AI tools under the FTC Safeguards Rule. Beyond that, state laws in Utah, Colorado, Texas, and Connecticut each impose specific requirements around disclosure, risk assessment, and appeals. A written policy tells your staff which tools are approved, what client data can go into them, and what the review process looks like before work product leaves the firm. Without it, every staff member is making those calls individually, and the firm owns the results.

**3. A human must verify AI output. This is not optional.**
Circular 230 holds you responsible for every return position and every piece of advice, regardless of how it was prepared. The AICPA Code prohibits presenting inaccurate results as professional work. The IRS's own AI policy requires human verification before AI-generated content is used or presented. The signature on the return is yours. AI does not change that.

---

## Quick Reference: Regulations and Standards Applicable to CPAs Using AI

The table below summarizes the primary rules that apply when CPAs use AI tools. Always apply the most stringent requirement when multiple rules overlap.

| Regulation / Standard | How It Applies to CPAs Using AI |
|---|---|
| IRS Circular 230 (31 CFR Part 10) | Competence, diligence, and accuracy standards apply fully to AI-assisted tax work. The practitioner (not the AI tool) remains responsible for all advice and return positions. |
| IRS IRM 10.24.1 | Establishes IRS policy prohibiting input of sensitive information into unauthorized AI systems and requiring human verification of AI-generated content before use or presentation. |
| IRS Publication 4557 | AI tools that process taxpayer data must meet the same administrative, technical, and physical safeguard standards as any other system in the firm. Annual security plan review is required. |
| FTC Safeguards Rule / GLBA (16 CFR Part 314) | CPAs classified as financial institutions under GLBA must include AI tools in their WISP. Covers all systems handling nonpublic personal information (NPI). |
| SEC Cybersecurity Disclosure Rules (17 CFR Parts 229, 249) | Applies to CPAs auditing or advising SEC-registered public companies. AI-related cybersecurity incidents and risk programs may trigger material disclosure obligations. Not applicable to CPAs whose practice does not involve public company clients. |
| AICPA Code of Professional Conduct | Integrity, objectivity, due care, and client confidentiality standards (ET 1.300, 1.310, 0.300, 1.700) apply in full to AI-assisted work. Uploading client data to AI tools without a data processing agreement may violate ET 1.700.001. |
| AICPA SSTSs | Members remain responsible for all tax return positions regardless of AI involvement. SSTS No. 1 applies to any position taken using AI-generated analysis. |
| AICPA SASs | AI tools used in engagements are subject to the same oversight requirements as any other technology the auditor deploys. The auditor retains full responsibility for procedures and conclusions. |
| PCAOB AS 1105 | Existing audit evidence standards apply when AI tools are used in public company audits. No AI-specific standard yet; IT general control standards apply. |
| CA CCPA / CPRA | AI processing of personal data belonging to California residents must comply with consumer privacy rights, including purpose limitation and data minimization. |
| Colorado AI Act (SB 24-205) | CPA firms deploying AI that makes or substantially influences consequential decisions affecting Colorado consumers must implement a risk management program, conduct impact assessments, and provide consumers notice, data correction rights, and a human appeal process. |
| Utah AI Policy Act (SB 149) | CPAs in regulated professions must disclose use of generative AI to clients when asked. Disclosure is required when AI is used for text, audio, or visual communication in the course of providing professional services. |
| Texas TRAIGA (HB 149) | Prohibits specific harmful AI uses including manipulation and discrimination. Narrower in scope than other state laws; does not impose comprehensive requirements on CPA firms but prohibits deceptive or harmful AI practices that could arise in client-facing work. |
| Connecticut PA 25-113 | Amends the CT Data Privacy Act to require disclosure when personal data is used to train LLMs. Applies to any firm subject to CTDPA, including professional service firms that use client data to train or fine-tune AI models. |
| HIPAA | AI vendors that process protected health information on behalf of a covered entity require a Business Associate Agreement and must meet HIPAA security standards. Relevant for CPAs serving healthcare clients. |

---

## Federal Regulations and Agency Guidance

### Internal Revenue Service (IRS)

**Circular 230 (31 C.F.R. Part 10)**
Circular 230 governs the practice of attorneys, CPAs, enrolled agents, and other practitioners before the IRS. While it does not address AI directly, its standards of competence, diligence, and accuracy apply to AI-assisted tax work. A practitioner remains responsible for the accuracy of any advice or return prepared with AI assistance.

Relevant sections: Section 10.22 (Diligence as to Accuracy), Section 10.33 (Best Practices), Section 10.34 (Standards with Respect to Tax Returns)

**References:** [Circular 230 (IRS)](https://www.irs.gov/tax-professionals/circular-230-tax-professionals)

---

**IRS Internal Revenue Manual 10.24.1 (AI Governance Policy)**
Effective February 2026, IRM 10.24.1 establishes the IRS's official policy for AI governance, covering development, procurement, and use of AI systems. While the policy applies directly to IRS employees and contractors, it reflects IRS expectations that are relevant context for practitioners. Key provisions: users may not input sensitive information into unauthorized AI systems, and AI-generated content must be verified by a human before use or presentation. CPAs working with IRS data or systems should be aware of these standards.

**References:** [IRS IRM 10.24.1 (IRS)](https://www.irs.gov/irm/part10/irm_10-024-001r)

---

**IRS Data Safeguards (Publication 4557)**
Publication 4557 outlines data safeguard requirements for tax preparers handling taxpayer information. When AI tools process taxpayer data, preparers must ensure those tools meet the same safeguard standards as any other system.

**References:** [IRS Publication 4557 (PDF)](https://www.irs.gov/pub/irs-pdf/p4557.pdf)

---

**FTC Safeguards Rule (16 C.F.R. Part 314)**
Tax preparers are considered "financial institutions" under the Gramm-Leach-Bliley Act (GLBA). The FTC's Safeguards Rule requires a written information security program (WISP). AI tools that handle customer financial data fall within scope of that requirement.

**References:** [FTC Safeguards Rule (FTC)](https://www.ftc.gov/business-guidance/privacy-security/gramm-leach-bliley-act) | [16 CFR Part 314 (eCFR)](https://www.ecfr.gov/current/title-16/chapter-I/subchapter-C/part-314)

---

### Securities and Exchange Commission (SEC)

**Applicability Note:** The SEC rules in this section apply specifically to CPAs who audit or advise SEC-registered public companies, or who work in registered investment advisory roles. CPAs in private practice without public company clients are generally not subject to SEC reporting requirements directly.

**AI Use in Financial Reporting and Auditing**
The SEC has issued statements on the use of AI by registrants and their auditors. Under existing securities law, management and auditors retain full responsibility for the accuracy of financial disclosures regardless of AI involvement. Staff Accounting Bulletins (SABs) and interpretive releases address auditor responsibilities in this area.

**References:** [SEC Division of Corporation Finance Guidance](https://www.sec.gov/divisions/corpfin/guidance)

---

**SEC Cybersecurity Disclosure Rules (17 C.F.R. Parts 229 and 249)**
Effective December 2023, public companies must disclose material cybersecurity incidents and describe their cybersecurity risk management programs. CPAs auditing or advising public clients on AI-related cybersecurity risks must be familiar with what triggers a material disclosure obligation under these rules.

**References:** [SEC Final Rule 33-11216 (PDF)](https://www.sec.gov/rules/final/2023/33-11216.pdf)

---

### Federal Trade Commission (FTC)

**FTC Guidance on AI Use**
The FTC has issued guidance stating that companies using AI are responsible for ensuring their AI tools operate in a fair, transparent, and non-deceptive manner. CPAs in advisory roles should be aware of this guidance when recommending AI tools to clients.

**References:** [Aiming for Truth, Fairness, and Equity in Your Company's Use of AI (FTC)](https://www.ftc.gov/business-guidance/blog/2021/04/aiming-truth-fairness-equity-your-companys-use-ai)

---

## Professional Standards

### American Institute of Certified Public Accountants (AICPA)

**AICPA Code of Professional Conduct**
The AICPA Code applies in full to AI-assisted work. Key principles include:

- **ET Section 1.300.001 (Integrity and Objectivity):** Members must be free from conflicts of interest and must not misrepresent facts. AI outputs must be reviewed for accuracy before use.
- **ET Section 1.310.001 (Acts Discreditable):** Using AI in a manner that produces false or misleading results and presenting those results as professional work may constitute a discreditable act.
- **ET Section 0.300.050 (Due Care):** Members must maintain competence. Using AI tools without understanding their limitations may violate the due care standard.
- **ET Section 1.700.001 (Confidential Client Information):** Members are prohibited from disclosing confidential client information without client consent. Uploading client data to third-party AI tools without a proper data processing agreement or client consent may violate this section.

**References:** [AICPA Code of Professional Conduct (AICPA-CIMA)](https://www.aicpa-cima.com/topic/ethics/code-of-professional-conduct)

---

**AICPA Statements on Standards for Tax Services (SSTSs)**
The SSTSs establish standards for members in tax practice. When AI is used to prepare or review returns, the member remains responsible for ensuring that all positions meet the standards required by SSTS No. 1 (Tax Return Positions).

**References:** [Statements on Standards for Tax Services (AICPA-CIMA)](https://www.aicpa-cima.com/resources/article/statements-on-standards-for-tax-services)

---

**AICPA Statements on Auditing Standards (SASs)**
Auditors using AI-assisted tools remain fully responsible for audit procedures and conclusions under GAAS. AI tools used in an engagement are subject to the same oversight requirements as any other technology the auditor deploys.

**References:** [AICPA Auditing Standards (AICPA-CIMA)](https://www.aicpa-cima.com/resources/landing/standards-and-statements)

---

**AICPA Resources on AI in Accounting**
The AICPA has published guidance and toolkits for practitioners on AI adoption, covering client confidentiality obligations, quality management, and professional responsibility considerations.

**References:** [AI in Accounting and Finance: Navigating Rapid Change (AICPA-CIMA)](https://www.aicpa-cima.com/professional-insights/article/ai-in-accounting-and-finance-navigating-rapid-change)

---

### Public Company Accounting Oversight Board (PCAOB)

**PCAOB Standards and AI in Audits**
No AI-specific PCAOB standard exists yet, but existing standards on the use of specialists and IT general controls apply when auditors use AI tools. The PCAOB has publicly stated it is monitoring AI use in audits and may issue targeted guidance.

**References:** [PCAOB AS 1105 (Audit Evidence)](https://pcaobus.org/Standards/Auditing/Pages/AS1105.aspx) | [PCAOB News and Releases](https://pcaobus.org/News/Releases)

---

## State-Level Regulations

State-level AI and privacy laws vary significantly and are changing quickly. CPAs must comply with both state licensing requirements and any state AI or privacy laws applicable to their clients. Selected examples:

### California

**California Consumer Privacy Act (CCPA) / California Privacy Rights Act (CPRA)**
California residents have rights over their personal data, including data processed by AI systems. CPAs handling California client data must ensure AI tools comply with CCPA/CPRA requirements, including purpose limitation and data minimization.

**References:** [California Consumer Privacy Act (CA DOJ)](https://oag.ca.gov/privacy/ccpa)

---

### Colorado

**Colorado Privacy Act and Colorado AI Act (SB 24-205)**
Effective February 1, 2026, this law imposes specific obligations on any firm that deploys AI making or substantially influencing consequential decisions about Colorado consumers. Financial and legal services decisions are explicitly listed as consequential, which means AI tools used for tax recommendations, financial planning, or client assessments are directly in scope.

If your firm uses AI in any of those contexts, you are required to:

- Maintain a written risk management program covering each AI system used in consequential decisions
- Complete an impact assessment before deploying the system and annually after that
- Notify clients when AI was a substantial factor in a decision affecting them
- Give clients the ability to correct inaccurate data the AI used in its decision
- Offer a human review process for any adverse decision driven by AI
- Report discovered algorithmic discrimination to the Colorado AG within 90 days

A CPA firm using AI to generate tax strategy recommendations, flag audit risk, or assess client financial situations for planning purposes should treat those use cases as in scope and build compliance documentation accordingly.

**References:** [Colorado AI Act SB 24-205 (CO Legislature)](https://leg.colorado.gov/bills/sb24-205) | [Colorado Privacy Act (CO AG)](https://coag.gov/resources/colorado-privacy-act/)

---

### Utah

**Utah Artificial Intelligence Policy Act (SB 149)**
Effective May 1, 2024, Utah requires professionals in state-licensed occupations to disclose the use of generative AI to clients when asked. This applies directly to CPAs. When a client asks whether AI was used to generate text, audio, or visual content delivered as part of a professional service, the CPA must answer truthfully.

**References:** [Utah SB 149 (Utah Legislature)](https://le.utah.gov/~2024/bills/static/SB0149.html)

---

### Texas

**Texas Responsible Artificial Intelligence Governance Act (TRAIGA, HB 149)**
Effective January 1, 2026, Texas TRAIGA prohibits specific harmful AI practices including manipulation, deceptive impersonation, and discriminatory use of AI against consumers. The law is narrower than Colorado's or Utah's and does not impose broad disclosure or risk assessment requirements on CPA firms. However, CPAs using AI in client-facing communications or decision support should verify their tools do not engage in practices prohibited under TRAIGA.

**References:** [Texas HB 149 (Texas Legislature)](https://capitol.texas.gov/BillLookup/History.aspx?LegSess=89R&Bill=HB149)

---

### Connecticut

**Connecticut Public Act 25-113 (AI Disclosure Amendment to CTDPA)**
Effective July 1, 2026, Connecticut amended its Data Privacy Act to require disclosure when personal data is used to train large language models (LLMs). CPA firms subject to the Connecticut Data Privacy Act that use client data to train or fine-tune AI models must comply with this disclosure requirement. Firms that use off-the-shelf AI tools without training on client data are less likely to be directly affected.

**References:** [Connecticut PA 25-113 (CT General Assembly)](https://www.cga.ct.gov/2025/ACT/PA/PDF/2025PA-00113-R00SB-00001-PA.PDF)

---

### Other States

Many additional states have enacted or are actively considering consumer data privacy and AI-specific laws. CPAs should review applicable laws in each state where they maintain clients.

**References:** [U.S. State Privacy Legislation Tracker (IAPP)](https://iapp.org/resources/article/us-state-privacy-legislation-tracker/)

---

## Data Privacy and Security

### Gramm-Leach-Bliley Act (GLBA)

CPAs who provide financial or tax services are covered financial institutions under GLBA. They are required to implement a written information security program (WISP) that covers all systems handling nonpublic personal information (NPI), including AI tools.

**References:** [Gramm-Leach-Bliley Act (FTC)](https://www.ftc.gov/business-guidance/privacy-security/gramm-leach-bliley-act) | [16 CFR Part 314 (eCFR)](https://www.ecfr.gov/current/title-16/chapter-I/subchapter-C/part-314)

---

### Health Insurance Portability and Accountability Act (HIPAA)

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

## Changes and Updates

- **v1.0 (2026-04-01):** Initial publication. Covers federal regulations (IRS Circular 230, IRM 10.24.1, Publication 4557, FTC Safeguards Rule, SEC cybersecurity disclosure rules, FTC AI guidance), professional standards (AICPA Code of Conduct, SSTSs, SASs, PCAOB AS 1105), state laws (California CCPA/CPRA, Colorado AI Act, Utah AI Policy Act, Texas TRAIGA, Connecticut PA 25-113), and data privacy requirements (GLBA, HIPAA). SEC section scoped to public company engagements only.
  - **v1.1 (2026-04-02):** Removed effective date column from quick reference. Tightened takeaways section. Fixed em dash in IRM 10.24.1 heading. Removed NASBA section. Expanded Colorado SB 24-205 with specific CPA obligations.
