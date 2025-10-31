# Advanced Architecture Cookbook
## I. Introduction

Deep learning systems sit at the heart of modern AI applications; powering everything from vision and language to recommendation and multimodal understanding. But these architectures introduce **unique fairness challenges** that can’t be solved with simple pre-processing or dataset balancing. Biases can emerge deep within network layers, through gradient dynamics, loss optimization, or during transfer learning.

### Why This Matters

* Bias in deep networks often hides inside **latent representations** that are invisible at the dataset or output level.
* Standard fairness interventions fail when applied naively to multi-layer systems — especially when internal activations encode demographic signals.
* Addressing fairness at the **architectural and training level** allows teams to design models that are fair by construction, not by correction.

### Outcomes (what you should produce)

By the end of implementing the **Advanced Architecture Fairness Cookbook**, your team should be able to *demonstrate* fairness engineering competence through concrete artifacts, experiments, and plans. Specifically, you will deliver:

1. **Architecture-specific fairness test suites and results**

   * A runnable test suite per architecture (LLM, RecSys, Vision, Multi-Modal) that includes unit-style checks, slice evaluations, and end-to-end fairness scenario tests.
   * Test results with clear baselines, post-mitigation outcomes, and per-slice breakdowns that show improvements or trade-offs.

2. **Quantitative comparisons and analysis**

   * Before / after comparisons for each recipe showing key metrics (e.g., parity gaps, false-positive/negative differences, exposure equity, representation leakability).
   * A short analysis for each comparison describing statistical significance, confidence intervals (where applicable), and practical meaning for product outcomes.

3. **Validation & monitoring plans**

   * A deployment-ready monitoring plan that lists which metrics to track in production, alert thresholds, drift detection rules, and escalation paths.
   * A schedule for periodic fairness audits and a lightweight playbook for responding to alerts (retrain, rollback, targeted data collection).

4. **Reproducible experiment artifacts**

   * Code notebooks or pipeline configs that reproduce training runs, mitigation experiments, and evaluation reports.
   * Seeded datasets, preprocessing recipes, and model checkpoints (or pointers to them) so experiments are auditable and reproducible.

5. **Decision records and trade-off documentation**

   * A small set of Fairness Decision Records (FDRs) capturing choices made (why a particular recipe was used, parameters, rejected alternatives, and stakeholders involved).
   * Explicit documentation of trade-offs (e.g., accuracy vs parity), business rationale, and any residual limitations.

6. **Architecture-aligned mitigation playbooks**

   * For each architecture, a one-page playbook that prescribes which recipes to try first, which diagnostics to run, and how to prioritize interventions based on impact and cost.

7. **Stakeholder-ready summary deliverables**

   * An executive one-pager summarizing the top risks, measured improvements, recommended next steps, and resource needs.
   * A technical appendix with full metrics, experiment logs, and reproducibility instructions for auditors or reviewers.

### What teams will *learn* and be able to demonstrate

* How bias emerges differently across architectures and at which pipeline stages it’s most effective to intervene.
* How to design experiments that isolate the source of unfairness (data, representation, optimization, or serving).
* How to interpret fairness metrics in context — connecting numbers to user and business impact.
* How to turn a mitigation from a research idea into a deployable, monitored change.
* How to document fairness decisions so that future teams can reproduce and justify them.

### How to use this cookbook

* New to fairness in advanced architectures? Start with **Section II: Estimated Time & Effort**.
* Focusing on a specific model type? Begin with **Section IV: Architecture Suites**.
* Looking for shared fairness tools or cross-model consistency? Go to **Section VI: Cross-Architecture Fairness Primitives**.
* Implementing organization-wide validation and continuous monitoring? Jump to **Section VIII: Continuous Monitoring & Improvement**.

This cookbook is designed to serve both as an **educational guide** for teams learning to embed fairness in deep architectures and as a **reference manual** for mature organizations standardizing fairness engineering practices.

### Quick Links

1. [Introduction](#i-introduction)
2. [Estimated Time & Effort](#ii-estimated-time--effort)
3. [Who Should Do This](#iii-who-should-do-this)
4. [Identifying Your Architecture Type(s)](#iii-identifying-your-architecture-types)
5. [Fairness Recipe Framework](#v-fairness-recipe-framework)
6. [Architecture Suites (LLM, RecSys, Vision, Multi-Modal)](#vi-architecture-suites)
7. [Validation & Metrics Framework](#vii-validation--metrics-framework)
8. [Cross-Architecture Fairness Primitives](#viii-cross-architecture-fairness-primitives)
9. [Documentation & Usability Guide](#ix-documentation--usability-guide)
10. [Continuous Monitoring & Improvement](#x-continuous-monitoring--improvement)

## II. Estimated Time & Effort

#### **Small teams or research groups (≤2 development units)**

*Estimated duration:* **2–3 weeks**
Ideal for teams applying fairness recipes to a single model architecture.

**Focus:**

* Select one architecture (e.g., LLM or Vision) and apply fairness recipes end-to-end.
* Validate results using baseline fairness metrics.
* Document recipes, parameter choices, and fairness trade-offs.

This phase usually involves 1–2 engineering sprints with a focus on hands-on experimentation and validation.

#### **Medium organizations (3–6 teams)**

*Estimated duration:* **4–6 weeks**
Designed for organizations managing multiple model types or pipelines.

**Focus:**

* Implement and test fairness recipes across at least two architectures (e.g., LLM + RecSys).
* Establish cross-architecture alignment through shared fairness primitives.
* Create fairness validation benchmarks and compare results across systems.

Typically completed within two full sprints, with technical and fairness leads collaborating on evaluation reports.

#### **Large organizations or multi-domain AI labs (7+ teams)**

*Estimated duration:* **8–10 weeks**
Best suited for enterprises or R&D labs integrating fairness at scale across many architectures.

**Focus:**

* Standardize fairness recipes across all model families (LLM, RecSys, Vision, Multi-Modal).
* Build internal libraries of reusable fairness primitives and validation functions.
* Deploy continuous monitoring dashboards to track fairness metrics post-deployment.
* Conduct system-wide audits of fairness outcomes and document results for compliance or publication.

This stage often spans three to four sprints and includes training sessions, tooling integration, and periodic audit reviews.

## III. Who Should Do This

**Core Roles:**

* **ML Engineers / Deep Learning Researchers** – Implement fairness recipes and monitor performance trade-offs.
* **Fairness & Ethics Leads** – Oversee fairness across architectures and ensure consistency of validation standards.
* **Data Scientists / Curators** – Analyze datasets for bias sources and create balanced or counterfactual training data.
* **Product Managers or Technical Program Leads** – Align fairness recipes with product objectives and deployment readiness.
* **Evaluation and QA Teams** – Validate models against fairness benchmarks before release.

**Extended Participants:**

* **UX Researchers and Design Teams** – Review fairness implications in user-facing outputs (e.g., model explanations, recommendations).
* **Compliance or Risk Teams** – Ensure fairness recipes and validation metrics align with internal policies or regulatory frameworks.
* **Operations / Monitoring Engineers** – Integrate fairness metrics into MLOps dashboards for ongoing tracking.

These roles work collaboratively to ensure fairness is treated as a **core engineering quality** — measured, maintained, and improved over time.




## IV. Identifying Your Architecture Type(s)

Fairness interventions are not one-size-fits-all.
Architectures like **Large Language Models (LLMs)**, **Recommendation Systems (RecSys)**, **Vision Models**, and **Multi-Modal Models** each introduce *distinct fairness challenges* that go beyond those covered in the core Fairness Playbook.

Each requires *different testing, documentation, and recipe.*

Before moving forward, **identify and document** the architecture type(s) your system uses. This will guide which fairness recipes and evaluation techniques you should apply later in the cookbook.

```markdown
**System Name:**
**Version / Release:**
**Primary Architecture Type(s):**
☐ Large Language Model (LLM)
☐ Recommendation System (RecSys)
☐ Vision Model
☐ Multi-Modal
☐ Other (specify): ___________

**Core Components:**
(e.g., embedding model, ranking layer, fine-tuned head, retriever, prompt engine)

**Primary Fairness Risks Identified:**
(e.g., gendered completions, exposure bias, dataset imbalance)

**Targeted Fairness Metrics:**
(e.g., demographic parity, exposure equity, counterfactual consistency)

**Linked Fairness Recipes:**
(Which sections or tools from this cookbook you plan to use)
```

> **Tip:** *Document every assumption.*
Undocumented fixes almost always regress in the next release.

## V. Architectural Fairness Recipes

This section provides a set of practical, architecture-specific fairness recipes for deep learning systems. Each recipe defines the challenge, the intervention, and the intended outcome.

### V.I. Large Language Models
Large Language Models learn from massive and imperfect datasets, their outputs often mirror or amplify social biases found in language, media, and online content.

Fairness in LLMs therefore requires looking beyond the dataset itself to the *interactions* — prompts, reasoning steps, and conversational context — that shape each output.

This section provides **architecture-specific fairness recipes** designed to guide teams through diagnosing, mitigating, and monitoring bias in generative systems.

#### Common Fairness Issues

LLMs face unique bias dynamics because they *generate* responses using patterns learned from human language. Common fairness challenges include:

* **Stereotype amplification:**
  The model reinforces social stereotypes (e.g., associating genders or ethnicities with roles or traits).

* **Representation imbalance:**
  Minority groups or less dominant cultures receive less detailed, respectful, or accurate coverage in generated content.

* **Toxic or exclusionary generation:**
  Output includes subtly or overtly harmful wording, slurs, or unequal framing.

* **Cultural bias in reasoning:**
  The model defaults to Western, English-centric, or majority norms in moral, ethical, or value-based reasoning.

* **Fairness drift over conversation:**
  Bias accumulates across multi-turn dialogues — early neutrality can erode as the conversation evolves.

* **Feedback and adaptation bias:**
  Reinforcement from user feedback loops may overfit to dominant preferences, further marginalizing underrepresented views.

#### Frequent Mistakes

Teams often apply fairness ideas from traditional machine learning to LLMs without adjusting for generative complexity. Common pitfalls include:

* **Using classification metrics for generation tasks** — accuracy-based metrics like parity or FPR/FNR don’t map well to open-ended text.
* **Ignoring prompt sensitivity** — small changes in prompt wording can alter fairness outcomes dramatically, yet many teams fail to test across variants.
* **Over-correcting with censorship** — removing too much content or neutralizing cultural context, leading to loss of nuance or representation.
* **Skipping human evaluation** — automated fairness metrics catch only surface bias; they miss tone, framing, and subtle exclusion patterns.
* **Neglecting documentation and reproducibility** — fairness interventions often remain untracked, making it impossible to compare or justify changes later.

#### Why LLMs Are Special

As mentioned above, LLMs are *foundation models*, meaning their fairness properties emerge from the **entire pipeline**; data, training dynamics, prompting, and deployment context. They require architecture-aware reasoning because:

* **Fairness depends on generation context, not just labels.**
  The same model can produce equitable or biased output depending on prompt framing, temperature, or sampling strategy.

* **Bias interacts with reasoning chains.**
  The path the model takes (its chain of thought) can reveal or amplify stereotypes even if the final answer seems neutral.

* **Retraining is expensive and opaque.**
  You often can’t “fix” bias through full retraining; instead, you must intervene through fine-tuning, adapters, or prompt-level steering.

* **Evaluation is open-ended.**
  There is no single “correct” answer — fairness must be judged through *comparative and contextual* tests.

* **Deployment risk is interactive.**
  Users co-create outputs with LLMs, so fairness issues can arise dynamically in ways unseen during offline testing.

Because of these properties, fairness in LLMs must blend **prompt engineering**, **fine-tuning**, **guardrails**, and **evaluation frameworks** into one coherent architecture.

#### Recipe Summary

Each fairness recipe below tackles a distinct layer of the LLM lifecycle; from input design to real-world monitoring:

1. **Prompt Engineering for Fairness**
   Design structured prompts and templates that explicitly encourage equitable, stereotype-free reasoning. Includes fairness, self-critique, counterfactual, and chain-of-thought prompting.

2. **Fairness-Aware Fine-Tuning**
   Apply fairness objectives during adaptation: use balanced data, counterfactual augmentation, bias-focused adapters, and fairness-regularized loss functions.

3. **Safety Guardrail Architecture**
   Build layered defenses around the model: input filters, output screening, fairness rules, and continuous user feedback loops.

4. **Evaluation & Monitoring Framework**
   Move beyond accuracy — use red-teaming, human evaluation, benchmark suites (e.g., CrowS-Pairs, StereoSet), and continuous dashboards to track fairness over time.

Each recipe is designed to be **modular, testable, and reproducible**, so teams can adapt them across products while preserving traceability and governance links.

### V.II. Recommendation Systems
Recommendation systems personalize content — what users see, hear, buy, or learn — and therefore *shape visibility, opportunity, and influence*.

Unlike classification models, recommenders interact with user behavior, creating **feedback loops** that can amplify bias and reduce diversity over time.

#### Common Fairness Issues

Recommender systems introduce fairness challenges that emerge through *exposure* rather than explicit decision-making. Key issues include:

* **Exposure bias:**
  Some users or providers consistently receive less visibility, regardless of content quality.

* **Popularity bias:**
  Items that are already popular dominate rankings, suppressing new or niche creators.

* **Feedback reinforcement:**
  The system learns from clicks — so if biased exposure exists, it gets reinforced in the data collected.

* **Two-sided inequality:**
  Both consumers and providers may experience unfair treatment — users see limited content, while creators are unequally promoted.

* **Diversity collapse:**
  The model converges on a narrow subset of popular or predictable recommendations, reducing variety and representation.

* **Cold start disadvantage:**
  New users or items lack interaction data, making them nearly invisible in rankings.

* **Position and presentation effects:**
  Items ranked higher or displayed more prominently receive most attention, regardless of true relevance or fairness goals.

In short, bias in recommendation systems isn’t just about *what* is recommended; it’s about *who gets seen* and *who never gets the chance to be seen*.

#### Frequent Mistakes

Teams frequently misapply traditional fairness or optimization logic to recommenders, leading to hidden fairness failures. Common mistakes include:

* **Applying classification-style metrics** like demographic parity to ranking outcomes — ignoring that recommenders output *ordered lists*, not single predictions.
* **Ignoring exposure as a variable** — evaluating fairness only at the data or model level, not at the *visibility* level where impact happens.
* **Focusing on user fairness only** — forgetting that providers (e.g., sellers, artists, job posters) also need equitable opportunity.
* **Over-correcting with global constraints** — enforcing equal exposure uniformly, which destroys personalization and harms user satisfaction.
* **Measuring diversity only superficially** — counting different items shown without considering viewpoint, temporal, or provider diversity.
* **Failing to model feedback loops** — retraining on biased click data without correction, which worsens inequity over time.
* **Neglecting exploration** — purely exploitative algorithms never discover new or underrepresented content.

Fairness mistakes in recommenders often start subtly — but once feedback loops kick in, they compound quickly.

#### Why Recommendation Systems Are Special

Recommenders are **interactive, evolving ecosystems**; fairness must therefore be treated as a *dynamic system property*, not a static metric.
They differ from other AI architectures in several ways:

* **Feedback dependence:**
  Every recommendation influences the next dataset, making fairness a moving target.

* **Exposure-driven impact:**
  Visibility (not just accuracy) determines who benefits from the system’s outputs.

* **Multi-stakeholder optimization:**
  Fairness must balance competing interests: users, content providers, and the platform itself.

* **Relevance–diversity trade-offs:**
  Improving fairness can reduce short-term engagement metrics — but enhance long-term trust and satisfaction.

* **Exploration–exploitation tension:**
  Fairness requires occasionally showing less-known items to gather balanced feedback.

* **Personalized fairness:**
  The “right” level of diversity or exposure may differ by user — fairness becomes context-aware rather than uniform.

Because of these dynamics, fairness in recommendation systems requires architecture-specific techniques that **balance personalization, exposure, and diversity** in one adaptive loop.

#### Recipe Summary

Each fairness recipe below targets a key stage in the recommendation pipeline — from ranking to feedback collection:

1. **Fairness-Aware Re-ranking**
   Post-process model outputs to rebalance visibility across users or providers without fully retraining. Combine fairness constraints with relevance scores for adaptive ranking.

2. **Exposure and Diversity Balancing**
   Use multi-objective optimization to trade off engagement metrics against exposure equity. Implement diversity metrics at content, provider, and temporal levels.

3. **Feedback Loop Correction**
   Detect and mitigate feedback reinforcement by reweighting training data, applying counterfactual logging, or introducing exploration to gather fairer signals.

4. **Personalized Fairness Constraints**
   Adjust fairness objectives dynamically per user or cohort — maintaining relevance while achieving proportional exposure.

5. **Monitoring and Governance**
   Deploy fairness dashboards tracking exposure parity, diversity indices, and feedback bias over time. Integrate alerts and audit trails for transparency.

Each recipe is designed to **work incrementally** within existing recommendation pipelines — enabling teams to measure, compare, and evolve fairness practices without destabilizing personalization quality.

### V.III. Vision and Multi-Modal Models

Vision and multi-modal models perceive the world through images, video, and combined sensory data such as text, sound, or context.
Because they *see*, *interpret*, and *fuse* data from multiple modalities, they face fairness challenges that go beyond bias in datasets; they involve **how perception itself is learned and combined**.

#### Common Fairness Issues

Vision and multi-modal models introduce unique bias dynamics because they interpret the physical and social world through data that reflects real-world inequalities. Common challenges include:

* **Representation imbalance:**
  Over- or under-representation of certain groups, environments, or visual conditions (e.g., lighter skin tones, Western contexts, urban settings).

* **Lighting and environmental bias:**
  Performance drops under varied illumination, camera quality, or background conditions tied to geography or socioeconomic status.

* **Stereotype encoding:**
  Visual features or co-occurring text reinforce cultural or gendered stereotypes (e.g., associating certain roles or clothing styles with demographics).

* **Attention and saliency bias:**
  Models consistently focus on biased regions — such as facial features or attire — that correlate with protected attributes.

* **Fusion dominance:**
  In multi-modal setups, one modality (often text or audio) overwhelms the others, suppressing fairness corrections from visual cues.

* **Contextual leakage:**
  Background or co-present objects unintentionally reveal sensitive attributes (e.g., flags, symbols, neighborhood cues).

* **Temporal bias:**
  Video and sequential models propagate bias frame-to-frame, amplifying small perception differences over time.

#### Frequent Mistakes

Teams often adapt fairness approaches from text or tabular ML directly to vision tasks, missing how visual systems create and amplify bias. Common pitfalls include:

* **Applying label-based parity metrics** to perception tasks where bias appears in *representation quality*, not classification rates.
* **Ignoring data acquisition bias** — assuming dataset balancing alone ensures fairness while lens, lighting, and context remain skewed.
* **Neglecting attention auditing** — failing to inspect where models focus visually, which often hides unequal treatment.
* **Over-correcting with heavy augmentation** — synthetic balancing that distorts realism or degrades feature fidelity.
* **Omitting intersectional testing** — models may perform well per single attribute (gender or race) but poorly on combinations (e.g., darker-skinned women).
* **Skipping environment and modality evaluation** — fairness under one lighting or fusion condition doesn’t generalize to others.

#### Why Vision and Multi-Modal Models Are Special

Unlike text-only systems, these models must *perceive* fairness through **representation learning**.
They are special because:

* **Fairness depends on perception, not just prediction.**
  Bias often originates in what the model sees or encodes — not only in the final label or output.

* **Modality interactions create hidden amplification.**
  A biased visual encoder can distort language grounding, and vice versa.

* **Data realism matters more than balance.**
  Perfect numerical parity in training sets doesn’t guarantee equal visual quality or clarity across groups.

* **Interpretability is visual.**
  Fairness requires analyzing saliency maps, activation heatmaps, or cross-modal attention — not just metrics.

* **Retraining is costly and fragile.**
  Vision and fusion systems are compute-heavy; fairness improvements often rely on *targeted architectural adjustments* instead of full retraining.

* **Deployment conditions vary.**
  Lighting, device type, or camera placement can change fairness outcomes in production — fairness must therefore include *environmental robustness testing*.

Because of these characteristics, fairness in vision and multi-modal systems must combine **representation audits**, **fusion balancing**, **attention regularization**, and **environment-aware evaluation** into a cohesive architectural strategy.

#### Recipe Summary

Each fairness recipe below targets a specific stage of the vision or multi-modal pipeline — from perception to fusion to deployment monitoring:

1. **Representation Debiasing**
   Introduce fairness during feature extraction using adversarial debiasing, balanced augmentation, or domain-invariant encoders.
   Focus on ensuring embeddings remove protected-attribute information without losing task performance.

2. **Attention Regularization**
   Add fairness constraints to visual or cross-modal attention maps, encouraging equal focus distribution across demographic and environmental subgroups.
   Techniques include attention entropy maximization, saliency alignment, or fairness-weighted loss terms.

3. **Fair Fusion Strategies**
   Adjust how modalities combine — use balanced weighting, late fusion, or fairness-regularized fusion layers to prevent text or image dominance.
   Evaluate fusion outputs for group-wise parity and interpretability.

4. **Environment & Context Robustness**
   Test fairness under diverse environmental conditions: lighting, background, pose, and sensor variation.
   Incorporate domain adaptation, adversarial robustness, or synthetic environment balancing to ensure equitable performance.

5. **Evaluation & Monitoring Framework**
   Move beyond accuracy: visualize fairness heatmaps, conduct intersectional breakdowns, and monitor modality-level performance drift.
   Include human review of saliency and context sensitivity, and continuously test fairness across changing deployment settings.

Each recipe is designed to be **modular, testable, and reproducible**, allowing teams to adapt fairness interventions across visual and multi-modal architectures while maintaining transparency and governance traceability.

## VI. Integration

### Confirm Your Architecture Choice

Before applying any fairness recipe:

* Identify your architecture (LLM, RecSys, Vision, Multi-Modal, or hybrid).
* Document why you classified it that way (e.g., “content ranking and personalization → RecSys”).
* List key inputs and outputs.
* Note if your model uses multiple data types (text + image → Multi-Modal).

> 💡 *Tip:* Wrong architecture mapping = wrong fairness recipe. Confirm with another team member before continuing.

### Record Your Fairness Assumptions

Before testing, teams must write down:

* What fairness problem they’re trying to fix (e.g., “exposure imbalance between creators”).
* The expected fairness goal or metric (e.g., “reduce demographic parity gap to ≤ 0.05”).
* Any known trade-offs (e.g., “slight accuracy drop expected”).
* Which data splits, user groups, or categories are being compared.

> 💡 *Keep this in a short “Fairness Setup Note” — one page is enough.*

### Run Focused Fairness Experiments

Don’t apply recipes blindly; test them first.

* Start small: run the recipe on a subset of data or one feature.
* Compare before/after fairness metrics.
* Document any side effects (accuracy, relevance, diversity, etc.).
* Keep a copy of experiment logs and parameters.

> ✅ **Success means:** you can show at least one measurable fairness improvement that doesn’t break core performance.

### Document Results Clearly

For every fairness experiment or fix, record:

* What was tested (model name, data, recipe).
* What changed (metrics before/after).
* What was learned (e.g., “improved balance but reduced precision 1.2%”).
* Next action (keep, adjust, or roll back).

> 💡 Store these in your “Fairness Decision Record (FDR)” folder.

### Verify and Share

Once tests are done:

* Have a second reviewer check your assumptions and results.
* Present fairness outcomes in a short team sync or dashboard update.

### Keep Improving

* Re-test fairness after major data or model updates.
* Share working recipes so others can reuse them.
* Track fairness results over time (e.g., monthly trend charts).

> 💡 Every 3–6 months, review whether the fairness goals and recipes still make sense for your model.

## VII. Validation
Before moving to the next toolkit, go through this quick validation checklist. Every “yes” should be backed by evidence or documentation.

**Architecture & Setup**

* [ ] Did we correctly identify the architecture type (LLM, RecSys, Vision, Multi-Modal)?
* [ ] Did we document the assumptions, data sources, and main fairness risks?

**Testing & Results**

* [ ] Did we run fairness tests on multiple data slices or user groups?
* [ ] Did we measure and record fairness metrics (e.g., parity gap, exposure balance)?
* [ ] Did we compare before-and-after results for fairness interventions?
* [ ] Did we review any trade-offs (accuracy, relevance, diversity, etc.)?

**Documentation & Transparency**

* [ ] Did we create or update our Fairness Decision Record (FDR)?
* [ ] Did we clearly summarize fairness outcomes (improvements, open issues)?
* [ ] Did we tag this recipe as “Validated for Architecture X”?

**Review & Sustainability**

* [ ] Did another person or team review our fairness results?
* [ ] Did we schedule a re-validation date (e.g., in 3–6 months)?
* [ ] Did we store validation data and metrics for traceability?

✅ **You can move to the next toolkit if** at least **75% of these items** are consistently practiced and reviewed.

⚠️ **If not:** Pause and address missing steps first.

---

### ⏭️ Next Action: Proceed to [**Regulatory Compliance Guide**](./4-regulatory-compliance-guide.md)



