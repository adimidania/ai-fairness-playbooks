# Fairness Aware User Stories Examples

This section provides practical examples of how fairness can be explicitly integrated into user stories across different domains. Each example follows the SAFE Framework (Specific attributes, Actionable definition, Feature integration, Expected outcomes) to demonstrate how fairness goals, metrics, and validation steps can be embedded within standard Scrum artifacts. These examples serve as templates to guide teams in writing fairness-aware user stories tailored to their own context and risk level.

## I. Hiring 
### I.I. Candidate ranking
```markdown
**Story ID:** HR-233  
**Title:** Resume ranking for candidate screening  

**As a** recruiter,  
**I want** to view top candidates ranked by job-fit score,  
**So that** I can efficiently shortlist qualified applicants,  
**While ensuring** equitable ranking outcomes across gender and race intersections.

### SAFE Fairness Dimensions
- **S – Specific protected attributes:** Gender × Race  
- **A – Actionable fairness definition:** Equal Opportunity — difference in true positive rates (TPR) ≤ 0.05  
- **F – Feature integration points:** Model scoring output and candidate ranking visualization  
- **E – Expected outcome measures:**  
  - TPR difference ≤ 5% across gender × race groups  
  - UX review feedback from ≥5 recruiters representing diverse demographics

### Fairness Rationale
Resume-ranking models can amplify bias from textual or inferred features (e.g., education gaps, work history).  
Embedding fairness criteria early ensures candidates from all demographic intersections have comparable opportunities to appear in top rankings.

### Acceptance Criteria
1. **Functional:** Returns the top-10 ranked candidates correctly based on job-fit score.  
2. **Fairness:** Demonstrated Equal Opportunity gap ≤ 5% between gender × race groups, verified through disaggregated testing and audit log.
```

## II. Lending
### II.I. Loan Approval
```markdown
**Story ID:** FIN-112  
**Title:** Loan approval decisioning model  

**As a** loan officer,  
**I want** the AI system to evaluate and approve loan applications based on objective financial criteria,  
**So that** qualified applicants receive fair access to credit opportunities,  
**While ensuring** equitable approval outcomes across income, gender, and ethnicity groups.

### SAFE Fairness Dimensions
- **S – Specific protected attributes:** Gender × Ethnicity × Income level  
- **A – Actionable fairness definition:** Equal Opportunity — difference in true positive rates (loan approvals for qualified applicants) ≤ 0.05  
- **F – Feature integration points:** Model decision thresholds, creditworthiness scoring algorithm, and post-decision review process  
- **E – Expected outcome measures:**  
  - TPR difference ≤ 5% across gender × ethnicity × income groups  
  - Disparate impact ratio ≥ 0.9 across protected subgroups  
  - Fairness audit log generated for each model version

### Fairness Rationale
Loan approval algorithms can unintentionally penalize certain demographic groups due to biased historical data or proxy variables (e.g., ZIP codes, employment gaps).  
Embedding fairness constraints early ensures equitable credit access and compliance with financial fairness regulations (e.g., Equal Credit Opportunity Act).

### Acceptance Criteria
1. **Functional:** Model correctly predicts loan approval outcomes based on applicants’ financial reliability and risk score.  
2. **Fairness:**  
   - Equal Opportunity gap ≤ 5% across gender × ethnicity × income groups.  
   - Disparate impact ratio ≥ 0.9 verified through fairness audit and disaggregated test results.  
   - Audit artifacts stored under `/fairness_reports/loan_approval/`.
```

## III. Healthcare 
### III.I. Symptom checker 
```markdown
**Story ID:** HC-307  
**Title:** Symptom checker diagnosis recommendations  

**As a** patient user,  
**I want** the AI symptom checker to provide accurate and reliable condition suggestions based on my reported symptoms,  
**So that** I can make informed decisions about seeking medical care,  
**While ensuring** diagnostic accuracy and fairness across gender, age, and ethnicity groups.

### SAFE Fairness Dimensions
- **S – Specific protected attributes:** Gender × Age × Ethnicity  
- **A – Actionable fairness definition:** Equalized Odds — difference in false negative rates (missed conditions) ≤ 0.05 across protected groups  
- **F – Feature integration points:** Symptom data preprocessing, diagnosis prediction model, and result explanation interface  
- **E – Expected outcome measures:**  
  - False negative rate difference ≤ 5% across gender × age × ethnicity  
  - Fairness evaluation run on validation dataset representing all demographic groups  
  - Bias and calibration report generated for medical QA review

### Fairness Rationale
Medical AI tools can show diagnostic bias — for instance, underdiagnosing cardiac symptoms in women or older adults due to biased data distributions.  
Integrating fairness checks ensures equitable diagnostic accuracy, supports medical trustworthiness, and aligns with healthcare fairness and safety standards (e.g., EU AI Act, MDR compliance).

### Acceptance Criteria
1. **Functional:**  
   - AI symptom checker suggests top-3 most probable conditions based on entered symptoms and patient profile.  
2. **Fairness:**  
   - Equalized Odds gap (FNR difference) ≤ 5% across gender × age × ethnicity.  
   - Disaggregated performance results documented and reviewed by medical QA.  
   - Fairness and calibration report automatically generated at the end of model training.
```

## IV. Education
### IV.I. Grading recommendation 

```markdown
**Story ID:** EDU-421  
**Title:** Automated grading recommendation system  

**As a** course instructor,  
**I want** the AI system to generate grading recommendations based on students’ submitted work and predefined rubrics,  
**So that** I can ensure consistent, objective, and efficient evaluation across all learners,  
**While ensuring** grading fairness across gender, socioeconomic background, and language proficiency.

### SAFE Fairness Dimensions
- **S – Specific protected attributes:** Gender × Socioeconomic status × Language proficiency  
- **A – Actionable fairness definition:** Demographic Parity — predicted grade distribution differences ≤ 0.05 across protected groups  
- **F – Feature integration points:** Essay scoring model, feature extraction (e.g., grammar, vocabulary), and rubric alignment module  
- **E – Expected outcome measures:**  
  - Grade distribution parity difference ≤ 5% across gender × socioeconomic × language groups  
  - Model bias audit and rubric alignment check completed each sprint  
  - Fairness report shared with education QA reviewers

### Fairness Rationale
AI grading systems can inadvertently penalize students based on writing style, vocabulary, or linguistic background rather than content understanding.  
Embedding fairness early ensures equitable evaluation and aligns with academic integrity principles and institutional fairness standards.

### Acceptance Criteria
1. **Functional:**  
   - Model produces grading recommendations consistent with rubric criteria and validated against expert-graded samples.  
2. **Fairness:**  
   - Demographic parity difference ≤ 5% across gender × socioeconomic × language groups.  
   - Disaggregated fairness audit results stored and reviewed during sprint review.  
   - Rubric alignment and bias test evidence archived under `/fairness_reports/edu_grading/`.
```

## IV. Content Moderation
### IV.I. Toxicity detection
```markdown
**Story ID:** MOD-516  
**Title:** Toxicity detection and content moderation  

**As a** content moderator,  
**I want** the AI system to detect and flag toxic or harmful comments accurately,  
**So that** online discussions remain respectful and safe for all users,  
**While ensuring** equitable moderation performance across dialects, genders, and cultural groups.

### SAFE Fairness Dimensions
- **S – Specific protected attributes:** Gender × Ethnicity × Dialect × Cultural group  
- **A – Actionable fairness definition:** Equal Opportunity — difference in false positive rates (benign content incorrectly flagged) ≤ 0.05 across groups  
- **F – Feature integration points:** Text preprocessing, toxicity classification model, and moderation decision thresholds  
- **E – Expected outcome measures:**  
  - False positive rate (FPR) difference ≤ 5% across gender × ethnicity × dialect groups  
  - Fairness evaluation on multilingual and culturally diverse datasets  
  - Bias report generated and reviewed each sprint

### Fairness Rationale
Toxicity detection models can disproportionately flag benign speech from certain groups (e.g., dialects or identity terms) as offensive.  
Embedding fairness criteria ensures equitable content moderation, preserves free expression, and aligns with platform trust and safety commitments.

### Acceptance Criteria
1. **Functional:**  
   - AI model accurately identifies toxic content with ≥90% precision and recall on benchmark datasets.  
2. **Fairness:**  
   - False positive rate difference ≤ 5% across gender × ethnicity × dialect groups.  
   - Model retraining triggers fairness regression tests automatically.  
   - Disaggregated fairness report stored under `/fairness_reports/toxicity_detection/` and presented in sprint review.
```