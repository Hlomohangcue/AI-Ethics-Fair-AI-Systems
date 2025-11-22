# AI Ethics Assignment: Designing Responsible and Fair AI Systems
## Group Submission

---

## Part 1: Theoretical Understanding (30%)

### 1. Short Answer Questions

#### Q1: Define algorithmic bias and provide two examples of how it manifests in AI systems.

**Answer:**

Algorithmic bias refers to systematic and repeatable errors in a computer system that create unfair outcomes, such as privileging or discriminating against particular groups of people. It occurs when an AI system reflects the implicit values, assumptions, or prejudices of those who design, develop, or train it, or when biased data is used in the training process.

**Two Examples:**

1. **Healthcare Diagnostic Systems**: An AI system trained primarily on medical data from male patients may underperform in diagnosing conditions in female patients. For example, heart attack prediction models historically trained on male symptoms may fail to recognize atypical symptoms more common in women, leading to misdiagnosis or delayed treatment.

2. **Credit Scoring Systems**: Algorithms that use zip codes or proxy variables correlated with race as features may systematically deny loans or offer worse terms to minority communities, perpetuating historical discriminatory lending practices (redlining), even without explicitly using race as a variable.

---

#### Q2: Explain the difference between transparency and explainability in AI. Why are both important?

**Answer:**

**Transparency** refers to openness about how an AI system is built, operated, and deployed. It includes disclosure of:
- Data sources and collection methods
- Model architecture and algorithms used
- Development process and testing procedures
- Stakeholders involved in development
- Limitations and potential failure modes

**Explainability** (or interpretability) refers to the ability to understand and articulate how an AI system makes specific decisions. It focuses on:
- Understanding the reasoning behind individual predictions
- Identifying which features influenced a particular outcome
- Providing human-understandable justifications for decisions

**Why Both Are Important:**

- **Transparency** builds trust at the system level by allowing external scrutiny, regulatory compliance, and accountability. It enables stakeholders to assess whether proper safeguards exist.

- **Explainability** is crucial for individual accountability and contestability. When an AI decision affects someone negatively (e.g., loan denial, medical diagnosis), they have the right to understand why and challenge potentially erroneous decisions.

Together, they enable:
- Debugging and improving AI systems
- Meeting regulatory requirements (e.g., GDPR's "right to explanation")
- Building public trust in AI technologies
- Identifying and correcting biases
- Ensuring human oversight remains meaningful

---

#### Q3: How does GDPR (General Data Protection Regulation) impact AI development in the EU?

**Answer:**

The GDPR significantly impacts AI development in the EU through several key provisions:

**1. Data Minimization and Purpose Limitation:**
- AI systems must only collect and process personal data necessary for specified, explicit purposes
- Restricts using data for secondary AI training purposes without consent
- Challenges the "more data is better" approach common in machine learning

**2. Right to Explanation (Article 22):**
- Individuals have the right not to be subject to solely automated decision-making with legal or significant effects
- Requires explanation of automated decisions affecting individuals
- Pushes developers toward more interpretable models over black-box approaches

**3. Privacy by Design and Default (Article 25):**
- Requires implementing data protection measures from the outset of system design
- Encourages techniques like federated learning, differential privacy, and anonymization
- AI systems must minimize personal data processing by default

**4. Data Protection Impact Assessments (DPIAs):**
- Mandatory for high-risk AI systems using personal data
- Requires identifying and mitigating privacy risks before deployment
- Adds development time and compliance costs

**5. Consent Requirements:**
- Explicit, informed consent needed for data collection and processing
- Special protections for sensitive categories (health, biometric data)
- Makes acquiring training data more challenging

**6. Right to Erasure ("Right to be Forgotten"):**
- Individuals can request deletion of their personal data
- Poses challenges for AI models where data cannot be easily "unlearned"
- Drives research into machine unlearning techniques

**Impact on Development:**
- Higher compliance costs and longer development cycles
- Increased focus on privacy-preserving AI techniques
- Shift toward explainable AI (XAI) methods
- Greater emphasis on data governance and documentation
- Competitive disadvantage for EU companies vs. regions with laxer regulations (though this is changing globally)

---

### 2. Ethical Principles Matching

**Match the following principles to their definitions:**

| Principle | Definition | Correct Match |
|-----------|------------|---------------|
| **A) Justice** | Fair distribution of AI benefits and risks | **4** |
| **B) Non-maleficence** | Ensuring AI does not harm individuals or society | **1** |
| **C) Autonomy** | Respecting users' right to control their data and decisions | **2** |
| **D) Sustainability** | Designing AI to be environmentally friendly | **3** |

**Answers:**
- **B → 1**: Non-maleficence means "do no harm" - ensuring AI systems don't cause harm to individuals or society
- **C → 2**: Autonomy respects individual agency and the right to make informed choices about data and AI interactions
- **D → 3**: Sustainability addresses environmental impacts of AI (energy consumption, carbon footprint)
- **A → 4**: Justice ensures fair distribution of AI benefits and prevents disproportionate harms to vulnerable groups

---

## Part 2: Case Study Analysis (40%)

### Case 1: Biased Hiring Tool

**Scenario:** Amazon's AI recruiting tool penalized female candidates by downgrading resumes containing words like "women's" (e.g., "women's chess club captain") and favoring male candidates based on patterns learned from historical hiring data dominated by male hires, particularly in technical roles.

#### Task 1: Identify the source of bias (e.g., training data, model design)

**Sources of Bias:**

1. **Training Data Bias (Primary Source):**
   - The model was trained on resumes submitted to Amazon over a 10-year period, during which the tech industry (and Amazon specifically) hired predominantly male candidates
   - Historical hiring decisions reflected existing gender imbalances and potentially discriminatory practices
   - The training data essentially encoded the message: "successful candidates look like this" where "this" was predominantly male
   - Underrepresentation of successful female candidates in training data created a skewed baseline

2. **Feature Engineering Bias:**
   - The model learned to assign importance to keywords and patterns that correlated with gender
   - Words associated with women's activities or institutions were negatively weighted
   - Skills and experiences common in male resumes were overvalued
   - The system may have picked up on gendered language patterns (e.g., women using more communal language, men using more agentic language)

3. **Lack of Fairness Constraints:**
   - No explicit fairness metrics or constraints were built into the model design
   - No demographic parity or equal opportunity objectives in the optimization function
   - Model optimized solely for predicting historical hiring patterns without questioning whether those patterns were fair

4. **Feedback Loop Risk:**
   - If deployed, the biased system would have perpetuated and amplified existing inequalities
   - By hiring more candidates similar to historical hires, it would generate even more skewed training data for future iterations

#### Task 2: Propose three fixes to make the tool fairer

**Fix 1: Data Preprocessing and Augmentation**

- **Approach:** Balance the training dataset and remove biased patterns
- **Implementation:**
  - Use stratified sampling to ensure equal representation of successful male and female candidates
  - Remove explicitly gendered words and indicators (pronouns, gendered titles, gender-specific organizations) from resumes before training
  - Apply data augmentation techniques to create synthetic examples of underrepresented groups
  - Include resumes from successful external hires to dilute internal historical bias
- **Rationale:** Addresses the root cause by ensuring the model learns from balanced, representative data

**Fix 2: Fairness-Aware Machine Learning**

- **Approach:** Incorporate fairness constraints directly into the model
- **Implementation:**
  - Use adversarial debiasing: train a secondary model to predict gender from resume features, then penalize the primary model if it learns patterns that enable gender prediction
  - Implement fairness constraints (e.g., demographic parity, equalized odds) in the optimization objective
  - Use reweighting techniques to give more importance to underrepresented groups during training
  - Apply post-processing calibration to ensure equal acceptance rates across gender groups at each score threshold
- **Rationale:** Actively prevents the model from learning discriminatory patterns rather than passively hoping it won't

**Fix 3: Human-in-the-Loop with Structured Auditing**

- **Approach:** AI assists rather than replaces human decision-making, with continuous monitoring
- **Implementation:**
  - Use the AI system only for initial screening to create a diverse long-list, not for final decisions
  - Require human review of all hiring decisions with explicit diversity goals
  - Implement continuous fairness auditing: track hiring outcomes by gender, analyze score distributions, monitor for disparate impact
  - Create a feedback mechanism where human reviewers can flag potentially biased recommendations
  - Establish a diverse review committee for contested cases
- **Rationale:** Recognizes that AI systems are imperfect and combines machine efficiency with human judgment and accountability

#### Task 3: Suggest metrics to evaluate fairness post-correction

**Metric 1: Demographic Parity (Statistical Parity)**

- **Definition:** The proportion of candidates selected should be similar across gender groups
- **Formula:** P(Ŷ=1|Gender=Female) ≈ P(Ŷ=1|Gender=Male)
- **Evaluation:** Calculate acceptance rate for female vs. male candidates; ratio should be close to 1.0
- **Threshold:** Aim for ratio between 0.8 and 1.25 (following the 80% rule from disparate impact doctrine)

**Metric 2: Equal Opportunity Difference**

- **Definition:** Among qualified candidates, selection rates should be equal across groups
- **Formula:** P(Ŷ=1|Y=1,Gender=Female) - P(Ŷ=1|Y=1,Gender=Male) ≈ 0
- **Evaluation:** Compare true positive rates for female vs. male candidates
- **Threshold:** Absolute difference should be < 0.1
- **Rationale:** Ensures the system doesn't miss qualified female candidates more often than male candidates

**Metric 3: Equalized Odds**

- **Definition:** Both true positive and false positive rates should be equal across groups
- **Formula:** 
  - P(Ŷ=1|Y=1,Gender=Female) ≈ P(Ŷ=1|Y=1,Gender=Male) AND
  - P(Ŷ=1|Y=0,Gender=Female) ≈ P(Ŷ=1|Y=0,Gender=Male)
- **Evaluation:** Calculate TPR and FPR for both groups; both should be similar
- **Rationale:** Ensures both qualified and unqualified candidates are treated similarly regardless of gender

**Metric 4: Calibration**

- **Definition:** Among candidates assigned the same score, the proportion who are qualified should be similar across groups
- **Formula:** P(Y=1|Ŷ=s,Gender=Female) ≈ P(Y=1|Ŷ=s,Gender=Male) for all scores s
- **Evaluation:** Group candidates by predicted score ranges; check if actual success rates are similar across genders within each score range
- **Rationale:** Ensures the scores mean the same thing for all groups

**Metric 5: Disparate Impact Ratio**

- **Definition:** Ratio of selection rates for protected vs. unprotected groups
- **Formula:** [P(Ŷ=1|Gender=Female) / P(Ŷ=1|Gender=Male)]
- **Evaluation:** Should be ≥ 0.8 (80% rule from US employment law)
- **Threshold:** < 0.8 indicates potential discrimination
- **Rationale:** Legal standard used in employment discrimination cases

**Additional Monitoring:**

- **Intersectional Analysis:** Examine fairness metrics across intersecting categories (e.g., race and gender combined)
- **Longitudinal Tracking:** Monitor metrics over time to detect drift
- **Score Distribution Analysis:** Compare score distributions across groups to identify systematic differences
- **Feedback Analysis:** Track hiring manager feedback on recommendations, segmented by candidate demographics

---

### Case 2: Facial Recognition in Policing

**Scenario:** A facial recognition system used by law enforcement misidentifies minorities at higher rates due to training data bias (predominantly trained on lighter-skinned faces) and algorithmic limitations in recognizing diverse facial features. This results in disproportionate false matches for Black, Hispanic, and Asian individuals.

#### Task 1: Discuss ethical risks

**1. Wrongful Arrests and Criminal Justice Harms**

- **Risk:** False positives lead to innocent people being arrested, detained, and prosecuted
- **Real Examples:** 
  - Robert Williams (Black man, Detroit) - wrongfully arrested based on false facial recognition match
  - Multiple documented cases of misidentification leading to wrongful detention
- **Cascading Effects:** 
  - Arrest records that persist even after exoneration
  - Legal fees, lost work time, psychological trauma
  - Erosion of presumption of innocence
  - Disproportionate impact on already over-policed communities

**2. Privacy Violations**

- **Mass Surveillance:** Facial recognition enables tracking individuals' movements without consent or warrants
- **Chilling Effects:** People may avoid public spaces, protests, or political activities fearing surveillance
- **Data Misuse:** Biometric data collected for one purpose may be repurposed or breached
- **Lack of Consent:** Individuals cannot opt out of public surveillance
- **Association Mapping:** Systems can identify social networks and associations, revealing sensitive information

**3. Amplification of Systemic Discrimination**

- **Reinforcing Bias:** Higher false positive rates for minorities lead to more scrutiny, creating a feedback loop
- **Over-Policing:** Minority communities already face disproportionate law enforcement; biased AI amplifies this
- **Undermining Trust:** Discriminatory technology further damages police-community relations
- **Structural Inequality:** Technology embeds and legitimizes existing discriminatory practices under guise of objectivity

**4. Due Process Violations**

- **Opaque Decision-Making:** Defendants may not know facial recognition was used in their case
- **Inability to Contest:** Proprietary algorithms prevent meaningful challenge to evidence
- **Reliability Questions:** Systems often lack rigorous accuracy testing under real-world conditions
- **Right to Face Accusers:** AI systems cannot be cross-examined

**5. Misplaced Trust in Technology**

- **Automation Bias:** Officers may over-rely on AI matches despite known error rates
- **Deskilling:** Reduced emphasis on traditional investigative techniques
- **Accountability Gaps:** Difficult to determine responsibility when AI is involved in errors

**6. Societal and Psychological Harms**

- **Dignity Violations:** Being misidentified as a criminal undermines human dignity
- **Fear and Anxiety:** Minorities may feel constantly watched and vulnerable to arbitrary detention
- **Social Sorting:** Creates categories of "suspicious" people based on algorithmic assessments
- **Normalization of Surveillance:** Shifts societal expectations about privacy

#### Task 2: Recommend policies for responsible deployment

**Policy 1: Strict Accuracy Thresholds and Demographic Testing**

**Requirements:**
- Minimum accuracy standards: ≥99.5% accuracy across ALL demographic groups before deployment
- Mandatory disaggregated testing: Report false positive and false negative rates separately for:
  - Gender categories
  - Racial/ethnic groups
  - Age groups
  - Any intersectional categories
- Independent validation: Testing must be conducted by third-party auditors, not vendors
- Regular re-testing: Annual accuracy audits with updated, diverse datasets
- Transparency: Publish all accuracy metrics publicly
- Automatic suspension: System must be disabled if accuracy falls below thresholds

**Policy 2: Limited Use Cases and Human Oversight**

**Use Restrictions:**
- **Permitted:** Identifying victims of trafficking, finding missing children/endangered persons, verifying identity for voluntary access control
- **Prohibited:** Real-time mass surveillance, identifying protesters, immigration enforcement, minor crimes, school surveillance
- **Investigative Only:** Facial recognition can only generate leads, never serve as sole basis for arrest or search warrant
- **Human Review Required:** 
  - Trained officer must manually verify all matches
  - Secondary identification evidence required before action
  - Documentation of verification process mandatory
- **Warrant Requirement:** Court approval needed for facial recognition searches except in emergencies

**Policy 3: Transparency and Accountability Framework**

**Implementation:**
- **Public Notice:** Signs and online disclosure when facial recognition is deployed
- **Registry:** Public database of all agencies using facial recognition, including systems used and policies governing use
- **Notification:** Individuals must be informed if they were identified via facial recognition, especially in criminal cases
- **Contestability:** Clear process for individuals to challenge facial recognition-based identifications
- **Audit Trail:** Log all facial recognition searches with officer identity, justification, results, and actions taken
- **Oversight Body:** Independent civilian board with authority to review usage and impose penalties for misuse
- **Vendor Transparency:** Require disclosure of training data, algorithm details, and known limitations

**Policy 4: Data Protection and Privacy Safeguards**

**Protections:**
- **Consent-Based Enrollment:** Only individuals who voluntarily provide biometric data or those with criminal convictions can be in databases
- **Database Restrictions:** Prohibit using DMV photos, social media images, or other sources without explicit consent
- **Data Minimization:** Delete facial recognition data after investigation concludes
- **Security Standards:** Encryption, access controls, regular security audits
- **Breach Notification:** Immediate public disclosure if biometric data is compromised
- **Retention Limits:** Maximum 30-day retention for surveillance footage unless part of active investigation

**Policy 5: Community Engagement and Democratic Control**

**Process:**
- **Public Comment:** Mandatory public hearings before adoption of facial recognition technology
- **Impact Assessment:** Community impact assessment focusing on affected populations
- **Local Control:** City councils or elected bodies must approve deployment (not just police departments)
- **Sunset Clauses:** Authorization expires after 3 years, requiring re-approval with demonstrated benefit
- **Community Oversight:** Representatives from civil rights organizations on oversight boards
- **Right to Ban:** Communities can opt out of facial recognition use in their jurisdictions

**Policy 6: Training and Accountability for Officers**

**Requirements:**
- **Bias Training:** Education on algorithmic bias, false positive rates, and discriminatory impacts
- **Technical Literacy:** Training on system limitations and proper interpretation of results
- **Legal Training:** Understanding of constitutional rights and evidentiary standards
- **Disciplinary Measures:** Clear consequences for misuse or over-reliance on facial recognition
- **Whistleblower Protection:** Shield officers who report misuse from retaliation

**Policy 7: Continuous Improvement and Research**

**Mandates:**
- **Bias Mitigation Research:** Funding for improving accuracy across demographic groups
- **Alternative Methods:** Invest in less invasive investigative techniques
- **Outcome Tracking:** Analyze arrest outcomes to detect patterns of discrimination
- **Technology Assessment:** Regular evaluation of whether benefits justify privacy and fairness costs
- **Moratorium Option:** Temporary ban if evidence shows persistent discrimination

**Additional Recommendations:**

- **Legal Framework:** Federal/state legislation specifically regulating law enforcement use of facial recognition
- **Liability:** Allow civil suits against agencies and vendors for harms caused by false identifications
- **International Cooperation:** Coordinate standards with other democracies to prevent regulatory arbitrage
- **Sunset for Certain Uses:** Consider whether certain uses (e.g., crowd surveillance) should be permanently prohibited

---

## Part 4: Ethical Reflection (5%)

### Reflection: Ensuring Ethical AI Principles in Personal Projects

*Prompt: Reflect on a personal project (past or future). How will you ensure it adheres to ethical AI principles?*

**Project Context:**

[For a hypothetical project: Developing an AI-powered mental health chatbot to provide preliminary emotional support and resource recommendations to students experiencing stress or anxiety]

**Ethical Principles and Implementation:**

**1. Non-Maleficence (Do No Harm):**

Mental health is a sensitive domain where AI errors can have serious consequences. To prevent harm, I would:
- Implement clear disclaimers that the chatbot is not a replacement for professional therapy
- Design escalation protocols that detect crisis language (suicidal ideation, self-harm) and immediately connect users to human counselors or crisis hotlines
- Avoid making diagnostic claims or prescribing treatments
- Regular testing to prevent harmful or inappropriate responses
- Fail-safe mechanisms that default to human support when uncertain

**2. Autonomy and Informed Consent:**

Users deserve agency over their mental health data and decisions:
- Transparent disclosure about the AI nature of the system at first interaction
- Clear explanation of what data is collected and how it's used
- Opt-in consent for data collection, with functional service even if users decline
- Easy opt-out mechanisms at any time
- No manipulation or nudging tactics; information provided to support user decision-making, not replace it

**3. Privacy and Confidentiality:**

Mental health data is deeply personal and sensitive:
- End-to-end encryption for all conversations
- Minimal data collection: only store what's necessary for service improvement
- Anonymization techniques to separate user identity from conversation content
- Strict access controls: limit who can view raw conversation data
- No sharing with third parties (advertisers, insurers) under any circumstances
- Compliance with HIPAA (if in healthcare context) and GDPR requirements
- Transparent privacy policy in plain language

**4. Justice and Fairness:**

Mental health support should be accessible and equitable:
- Test the chatbot across diverse demographic groups to ensure equivalent quality of support
- Ensure language models don't embed cultural biases (e.g., Western-centric views of mental health)
- Provide multilingual support to serve non-English speakers
- Design for accessibility (screen readers, simple language options)
- Make the service free or low-cost to ensure economic accessibility
- Address potential biases in detecting crisis situations across different communication styles

**5. Transparency and Explainability:**

Users should understand how the system works:
- Clearly identify responses as AI-generated, not human counselor advice
- Explain in simple terms how the chatbot generates recommendations (e.g., "based on patterns in your conversation and validated mental health resources")
- Provide references/sources for any coping strategies or information shared
- Open about limitations: what the chatbot can and cannot do
- Publish methodology and evaluation results for community scrutiny

**6. Accountability and Oversight:**

Clear responsibility for outcomes:
- Establish a review board including mental health professionals, ethicists, and student representatives
- Implement continuous monitoring: track user satisfaction, escalation rates, and reported issues
- Create a clear complaint mechanism for users who experience harm
- Regular audits by independent mental health experts
- Version control and documentation to trace any problematic responses to their source
- Insurance and liability planning for potential harms

**7. Beneficence (Positive Impact):**

Ensure the project genuinely helps:
- Pilot testing with small user groups and mental health professionals before broad release
- Measure outcomes: do users report feeling better? Do they follow through on resource recommendations?
- Continuous improvement based on user feedback and effectiveness data
- Partner with campus counseling centers rather than replacing them
- Design the chatbot to build users' own coping skills rather than creating dependency

**Implementation Safeguards:**

- **Development Phase:** Involve mental health professionals, students with lived experience, and ethicists from the start
- **Testing Phase:** Extensive testing with diverse user groups; red-teaming to find edge cases where the system might fail dangerously
- **Deployment:** Gradual rollout with intensive monitoring; quick rollback capability if issues arise
- **Maintenance:** Regular retraining to prevent model drift; updates based on latest mental health research

**Personal Commitment:**

I recognize that in sensitive domains like mental health, moving fast and breaking things is not acceptable. My commitment is to prioritize user safety and wellbeing over feature velocity or scale. If at any point the project cannot meet ethical standards, I would pause or halt development rather than risk harm. Ethics is not a constraint to work around but the foundation of building technology that genuinely serves human flourishing.

---

## Conclusion

This assignment has reinforced that ethical AI is not merely a checklist exercise but an ongoing commitment to human dignity, fairness, and accountability. Technical excellence without ethical grounding creates tools that can amplify harm rather than prevent it. As future AI practitioners, our responsibility extends beyond model performance metrics to the real-world impacts on individuals and communities, particularly those most vulnerable to algorithmic harm.

---

**Group Members:**
- [Name 1]
- [Name 2]
- [Name 3]

**Date:** November 22, 2025
