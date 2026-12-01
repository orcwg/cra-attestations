# Manufacturers' awareness and willingness to use attestations of free and open source software 

The survey could be organised in four pillars, as proposed below.

## 1\. Knowledge: Regulatory awareness and structural understanding (3-4 questions)

This area establishes a baseline of how well the organisation comprehends its obligations regarding free and open source software (FOSS) under the Cyber Resilience Act, identifying gaps in interpretation between engineering and legal teams.

* **Scope and applicability:** Evaluate whether manufacturers accurately understand how their products are classified (default self-assessment versus Annex III/IV high-scrutiny categories) and how that dictates their FOSS due diligence requirements.  
* **Article 13(5) clarity:** Assess the internal understanding of what constitutes "sufficient" due diligence when integrating third-party components.
* **Awareness of solutions:** Measure current familiarity with Article 25 voluntary attestations, Open Source Software Stewards, and proposed industry frameworks like the `orcwg/cra-attestations` initiative.

## 2\. Readiness: Operational maturity and current friction

This pillar investigates the organization's current preparedness for impending CRA deadlines and identifies the specific operational bottlenecks hindering secure FOSS integration today.

* **Timeline adaptation:** Assess how organisations have adapted to the active Article 14 vulnerability reporting requirements (enforced since September 2026\) and their progress toward the comprehensive December 2027 conformity deadlines.  
* **Process bottlenecks:** Pinpoint where the most significant friction occurs when vetting FOSS dependencies—whether it stems from a lack of upstream security documentation, unresponsive maintainers, or internal audit delays.  
* **Engineering vs. Compliance tension:** Explore the practical trade-offs being made today, such as how often compliance uncertainty forces Product Owners to abandon, fork, or heavily rework otherwise suitable open source components to meet internal risk thresholds.

## 3\. Validation: Trust mechanisms and attestation preferences

This area tests the market appetite for specific assurance models, determining exactly what evidence is required for a manufacturer to legally and technically trust an open source component.

* **The Two-Tier attestation model:** Gauge demand for the `orcwg/cra-attestations` approach by comparing the acceptability of Tier 1 lightweight, automated self-declarations against the need for Tier 2 heavyweight, third-party audited conformity assessments.  
* **Artefact requirements:** Identify which concrete deliverables are most critical. This contrasts machine-readable metadata needed by Product Owners for CI/CD automation (e.g., SBOMs, VEX/CSAF exploitability signals, Sigstore provenance) with the signed, formal declarations required by Compliance teams for Annex VII dossiers.  
* **Defensibility and Governance:** Understand the thresholds for legal trust, including how organisations view the validity of attestations provided by commercial competitors, open source foundations, or decentralised maintainers, and how they expect dispute resolution to be handled.

## 4\. Sustainability: Economic Viability and Upstream Incentives

This section explores the financial mechanics necessary to support the attestation ecosystem, testing the hypothesis that reducing internal compliance friction can unlock funding for upstream maintainers.

* **The Cost-Offset Hypothesis:** Measure whether manufacturers are willing to financially support open source projects or stewards if a provided attestation demonstrably lowers the manufacturer's own internal audit, conformity assessment, or engineering costs.  
* **Procurement Pathways:** Identify the most viable commercial mechanisms for funnelling money upstream, such as direct project sponsorship, paid assurance tiers, foundation memberships, or pooled industry funds.  
* **Internal Budget Alignment:** Determine which internal department—Product R\&D, Security, or Compliance—controls the budget that would theoretically pay for these attestations, and what procurement hurdles currently prevent paying non-commercial maintainers.
