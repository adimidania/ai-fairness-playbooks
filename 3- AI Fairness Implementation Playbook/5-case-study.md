# AI-Based Resume Screening System

## AI Scrum Toolkit

**Purpose:**
To demonstrate how a real-world AI team can apply the Fair AI Scrum Toolkit to identify, measure, and mitigate bias in a high-stakes use case; automated resume screening for recruitment.

### **Context**

A mid-sized HR tech company is building an **AI-powered resume screening system** designed to help recruiters shortlist candidates faster.

The system uses NLP and ML models to extract skills, experience, and education from resumes, then rank candidates for open roles.

However, during internal testing, the company discovered potential **bias toward male and younger candidates**, especially in technical positions. The leadership team decided to pilot the **Fair AI Scrum Toolkit** to embed fairness practices directly into their Scrum workflow.

### **1. Sprint 0: Kick-Off & Alignment**

**Activities:**

* Conducted a **Fairness Kick-off Workshop** (2 hours) with developers, product owners, and HR domain experts.
* Defined the fairness objective: *“Ensure gender and age fairness in candidate ranking with Equal Opportunity difference ≤ 0.05.”*
* Introduced the **SAFE and FAIR frameworks** to all team members.
* Appointed a **Fairness Champion** to track fairness actions throughout sprints.

**Output:**

* Documented fairness principles and metrics.
* Fairness fields added to the product backlog template in Jira.
* Defined initial baseline fairness report

### **2. Sprint 1: Embedding Fairness into Artifacts**

**User Story Example:**

```markdown
As a recruiter,
I want the AI model to rank candidates based solely on skills and job relevance,
So that hiring decisions remain fair and unbiased,
While ensuring equal opportunity across gender and age groups.
```

**SAFE Dimensions Applied:**

* **S:** Protected attributes (Gender, Age)
* **A:** Equal Opportunity (ΔTPR ≤ 0.05)
* **F:** Model training and feature selection
* **E:** Bias report generated per sprint

**Backlog Modifications:**

* Tagged high-risk backlog items (“Bias audit of training data”, “Re-weight training samples”).
* Dedicated 20% sprint capacity to fairness testing tasks.
* Added a fairness swimlane to visualize bias mitigation work.

**Definition of Done Update:**

* Added fairness unit tests to CI pipeline.
* Model cannot be merged unless bias metrics meet thresholds.
* Documented mitigation strategies for transparency.

### **3. Sprint 2: Fairness in Ceremonies**

**Sprint Planning:**

* Revisited fairness backlog items.
* Defined a measurable fairness sprint goal: *“Reduce gender bias in technical role predictions by 3%.”*

**Daily Stand-ups:**

* Team members included 1-minute fairness updates (“Bias tests failed for dataset A; investigating feature distribution.”).

**Sprint Review:**

* Fairness dashboard demoed alongside functional metrics.
* Stakeholders discussed trade-offs between precision and fairness.

**Retrospective:**

* Identified blockers (e.g., limited diversity in training data).
* Action item: Partner with HR team to obtain more balanced resumes for retraining.

### **4. Integration & Implementation**

**Scrum Master Actions:**

* Updated team ceremonies to include fairness checkpoints.
* Coordinated fairness reports with compliance and product leadership.

**Toolchain Integration:**

* Jira integrated with fairness checklist and SAFE tags.
* Fairness metrics automatically logged in the CI/CD pipeline.
* Fairness reports pushed to Confluence for review.

**Team Coaching:**

* Monthly “Fairness in Practice” session introduced; each sprint’s Fairness Champion presents lessons learned.

### **5. Validation & Results**

**Validation Checklist Outcomes:**

* ✅ Defined fairness metrics and documented principles.
* ✅ Fairness embedded in user stories, backlog, and DoD.
* ✅ Bias testing automated with CI/CD.
* ✅ Regular fairness discussions during reviews and retrospectives.
* ✅ Audit artifacts stored and shared organization-wide.

**Observed Results (after 3 sprints):**

* Equal Opportunity difference improved from **0.18 → 0.04**.
* Fairness awareness increased across team members (assessed in retrospective survey).
* Reduced false negatives for female applicants in technical roles by 8%.

### **6. Lessons Learned**

* Fairness conversations became **normalized** within Scrum ceremonies.
* The **Definition of Done** acted as a powerful enforcement tool; fairness wasn’t skipped.
* Rotating the Fairness Champion role improved collective ownership.
* Integrating fairness testing into CI/CD pipelines made fairness **visible and measurable**, not abstract.

### **7. Outcome**

After three sprints, the team achieved a **repeatable Fair AI Scrum process**; fairness became part of their development DNA.
The process was later adopted by other internal teams for different AI products (e.g., candidate matching, job recommendations), proving scalability of the Fair AI Scrum Toolkit.

## Organizational Integration & Governance

### **Context**

After embedding fairness practices through the **Fair AI Scrum Toolkit**, the company’s resume screening system showed clear improvements — better transparency in model behavior and early bias detection during sprints.
However, as adoption grew across departments (sales, recruiting, compliance), fairness management became fragmented.
To ensure **consistent oversight, traceability, and accountability**, leadership deployed the **Organizational Fairness Integration & Governance Toolkit**.

### **1. Establishing a Fairness Governance Framework**

**Actions Taken:**

* Formed a **Fairness Steering Committee** composed of:

  * Chief AI Ethics Officer (chair)
  * Head of Data Science
  * Legal Counsel
  * Product Manager (Resume Screening)
  * HR and Diversity representatives
* Created a **Fairness Governance Charter** defining scope, authority, and decision rules.
* Introduced **Governance Gates** within the MLOps pipeline:

  * *Data Intake Gate* — checks data representativeness before training
  * *Pre-Deployment Gate* — validates fairness metrics and thresholds
  * *Post-Deployment Gate* — monitors ongoing fairness drift

**Outputs:**

* The charter formally approved by leadership.
* Governance Gates embedded into the CI/CD workflow.
* Monthly fairness reviews scheduled with cross-functional teams.

### **2. Clarifying Roles and Accountability**

**Actions Taken:**

* Used the **Fairness Role Definition Template** to clarify who owns which parts of fairness work:

  * **Chief AI Ethics Officer** → *Accountable* for overall fairness strategy
  * **Fairness Program Manager** → *Responsible* for documentation and coordination
  * **Data Scientists** → *Responsible* for metric selection and testing
  * **Product Team** → *Consulted* on fairness trade-offs affecting user experience
  * **Legal** → *Consulted* for compliance review
  * **Engineering** → *Responsible* for implementing governance gates

**Outputs:**

* Clear RACI mapping across functions.
* Fairness ownership included in OKRs for data and product leads.
* Reduced confusion over “who approves” fairness thresholds.

### **3. Standardizing Fairness Documentation**

**Actions Taken:**

* Adopted organization-wide documentation templates:

  * **Fairness Decision Records (FDRs)** — capture key trade-offs and decisions
  * **Fairness Requirements Specs (FRS)** — define fairness objectives at project start
  * **Fairness Limitation Tracker (FLT)** — monitor known limitations and open issues

* Centralized all documents in a shared **Fairness Governance Repository** accessible to compliance, HR, and technical teams.

**Outputs:**

* Every major model iteration now has an FDR entry.
* The first governance report summarized 20+ logged fairness decisions.
* Fairness limitations surfaced during audits are now tracked until resolution.

### **4. Deploying Fairness Monitoring Dashboards**

**Actions Taken:**

* Expanded existing model monitoring to include fairness metrics by gender, age, and education level.

* Defined alert thresholds:

  * 🟢 **<2%** disparity → within acceptable range
  * ⚠️ **2–5%** → review required
  * 🔴 **>5%** → trigger governance escalation

* Connected alerts to Slack channels monitored by the Fairness Steering Committee.

**Outputs:**

* Detected and mitigated two post-deployment drifts within 48 hours.
* Product team now tracks fairness parity alongside accuracy and latency.
* Governance meetings use dashboard visuals to guide decisions.

### **5. Validating Governance Maturity**

**Governance Validation Checklist:**

* ✅ Active Fairness Steering Committee with minutes and decisions logged.
* ✅ FDRs used across all resume screening experiments.
* ✅ Governance Gates enforced before every release.
* ✅ Automated fairness monitoring integrated into the pipeline.

**Measured Impact:**

* Fairness-related issue resolution time reduced from **10 days to 2 days**.
* Improved demographic parity scores across all test regions.
* Bias-related incidents during hiring reduced by **40%**.

### **6. Lessons Learned**

* Governance **amplified the earlier Scrum-level fairness work** — moving from good intentions to measurable accountability.
* **FDRs** became critical for defending decisions during client audits.
* Having **clear escalation paths** improved response time and transparency.
* **Dashboards and gates** made fairness a continuous governance activity, not a one-off test.

### **7. Outcome**

The AI-Based Resume Screening System now operates under a **fully integrated fairness governance structure**, ensuring fairness is continuously tracked, discussed, and improved.
Scrum practices handle *fairness in daily development*, while the governance layer provides *organizational oversight*; ensuring all fairness decisions are documented, reviewed, and aligned with company ethics and compliance goals.

## Applying the Advanced Architecture Cookbook

### **Context**

After establishing strong **Scrum-level fairness practices** and **organizational governance**, the team sought to refine fairness at the **technical architecture layer** — ensuring the AI model itself was designed to be resilient against bias.

They adopted the **Advanced Architecture Cookbook**, focusing on fairness recipes for **text-based deep learning systems**, as their resume screener relied on NLP embeddings and ranking models.

The Cookbook helped the team translate fairness goals into **architecture-level design choices**, improving both performance and equity.

### **1. Architecture Review and Fairness Diagnosis**

**Actions Taken:**

* Conducted an **Architecture Fairness Audit** using the cookbook’s diagnostic checklist.
* Found that the model’s **text embeddings** (based on pretrained BERT) carried subtle gender associations — e.g., “leader” and “developer” vectors skewed male in similarity space.
* Used the *Representation Bias Detection Recipe* from the cookbook to quantify these associations via **WEAT (Word Embedding Association Test)**.

**Outputs:**

* Bias magnitude identified: **0.31 (moderate bias)**.
* Architecture flagged for representation adjustment before retraining.

### **2. Applying Fairness Recipes to Model Design**

**Actions Taken:**

* Replaced the original BERT base with a **debiased variant (Sentence-BERT with neutralized embeddings)**.
* Integrated the cookbook’s **Feature Fairness Layer** — a preprocessing module that:

  * Masks protected attributes in text features.
  * Regularizes embedding space using **Fairness Constraint Loss (λ = 0.2)**.
* Adopted the cookbook’s **Cross-Demographic Validation Recipe** to test model performance across age and gender subgroups before deployment.

**Outputs:**

* Equal Opportunity difference dropped from **0.08 → 0.03** after retraining.
* Model retained 98% of its original accuracy.
* Fairness constraint added as a configurable parameter in the training pipeline.

### **3. Fairness-Aware Evaluation and Stress Testing**

**Actions Taken:**

* Used the **Fairness Robustness Recipe** to simulate edge cases — e.g., resumes with gender-neutral vs. gendered names, or varying education paths.
* Added **Intersectional Evaluation Checks** for candidates who were both older and female, a previously under-tested group.

**Outputs:**

* Detected improved stability across subgroups — variance in True Positive Rate reduced by 70%.
* Stress tests confirmed the model now generalizes more fairly under different input patterns.

### **4. Integration with Governance and Scrum Layers**

**Actions Taken:**

* Cookbook recipes formally added to the **Fairness Governance Repository** as architectural standards.
* Fairness constraints and subgroup validation now part of the **“Definition of Ready”** in Scrum.
* FDRs updated to record architectural fairness interventions (e.g., debiasing layers, embedding neutrality tests).

**Outputs:**

* Consistent traceability from architecture design → governance → operational monitoring.
* Teams across products now reference the Cookbook for architectural reviews.

### **5. Measured Impact**

| Metric                       | Before Cookbook | After Cookbook |
| ---------------------------- | --------------- | -------------- |
| Equal Opportunity Difference | 0.08            | **0.03**       |
| WEAT Bias Score              | 0.31            | **0.12**       |
| Accuracy Retention           | —               | **98%**        |
| Intersectional TPR Variance  | High            | **↓ 70%**      |

### **6. Lessons Learned**

* The Cookbook **bridged the gap** between fairness principles and model architecture design.
* Bias can persist **even with good governance** — architecture-level audits catch what process layers may miss.
* Embedding-level fairness checks became a **new standard step** before model approval.
* Fairness constraints didn’t hurt performance; instead, they improved trust and interpretability.

### **7. Outcome**

By combining the **Fair AI Scrum Toolkit**, **Organizational Governance Framework**, and the **Advanced Architecture Cookbook**,
the team achieved **end-to-end fairness integration** — from sprint planning to architectural design and post-deployment monitoring.

The resume screening system now operates with:

* Continuous fairness testing,
* Architecture-level bias mitigation, and
* Transparent governance — making it one of the most robust, accountable HR AI systems in the company’s portfolio.

## Regulatory Compliance
After establishing governance and architectural fairness through the earlier toolkits, the resume-screening team turned its focus to **regulatory compliance and risk alignment**. Because their system directly impacted employment opportunities, it fell under **EU AI Act’s “high-risk” category (Annex III: Employment & Worker Management)** — requiring traceability, documentation, and audit readiness.

### **1. Risk Classification & Scoring**

The team conducted a structured **Total Risk Score (TRS)** assessment:

* **Probability (P):** 4 – model decisions directly influenced hiring outcomes
* **Severity (S):** 4 – potential discrimination could affect livelihoods
* **Exposure (E):** 3 – EU-wide job applicants
* **Mitigation (M):** 2 – fairness pipeline and human oversight already in place

[
TRS = (4 × 4) + 3 – 2 = 17 \Rightarrow Tier 2 (High Risk)
]

This classification automatically triggered **compliance gates**: a DPIA, a model card, and independent bias auditing before deployment.

### **2. Regulatory Mapping Integration**

Using the *Regulatory Mapping Framework*, the team mapped every development phase to specific **AI Act articles** and concrete tasks in their SDLC.
For instance:

* During **data ingestion**, they automated **bias scans** and stored reports in an encrypted S3 “conformity bucket” to meet **Art. 10(2)(f)**.
* At **model training**, MLflow automatically generated **technical documentation** and attached TRS results under **Art. 11**.
* The **admin dashboard** added a **manual override function** — satisfying **Art. 14 (Human Oversight)**.
* All logs were routed to an **Iceberg-based audit-trail** pipeline per **Art. 19 (Logging)**.

Compliance checkpoints were embedded into Jira and CI/CD, so every merge had to pass its **regulatory acceptance criteria** before release.

### **3. Documentation & Evidence Automation**

The compliance lead introduced **auto-generating artifacts**:

* **`TECH_DOC.md`** — technical documentation generated from model metadata.
* **`DPIA_ANNEX.yaml`** — privacy and data risk form, reviewed by the Data Protection Officer.
* **Model Card** — CI pipeline filled fairness metrics, TRS tier, and residual risk values.
* **Fairness Decision Record (FDR)** — documented trade-offs between demographic parity and selection accuracy.

These were automatically stored in a **Compliance Vault** with 10-year retention and hash-based integrity checks.

### **4. Audit-Trail & Evidence Graph**

Each model prediction, retraining, and human override created a **verifiable event record**.
The **Evidence Graph** allowed compliance officers to instantly reconstruct any decision’s lineage:

```
Decision #R582
├─ Model v3.4 (commit 19fbc)
│   ├─ Fairness Report: TPR gap = 0.05
│   └─ Dataset: applicant_dataset_v2.csv (hash 4a9f)
└─ Human Override: recruiter@firm.com → “approved”
```

This ensured full traceability — meeting **Art. 61 (Post-Market Monitoring)** and **Art. 18 (Record Keeping)**.

### **5. Compliance Review Sprint**

Every quarter, the team ran a **“Compliance Sprint”**, rechecking:

* Risk classification accuracy
* Documentation completeness
* Audit-trail retrievability
* Fairness drift and oversight logs

The sprint ended only when the **“Single Decision Trace Test”** passed — proving that any decision could be fully reconstructed in under one minute.

### **6. Outcome**

The toolkit transformed compliance from a legal afterthought into an **integrated engineering discipline**.
The hiring system could now demonstrate **end-to-end accountability** — from risk scoring and fairness validation to documentation and audit traceability.
When external auditors reviewed the system, they called it a *“model case for AI Act readiness”* — both compliant and human-centered.
