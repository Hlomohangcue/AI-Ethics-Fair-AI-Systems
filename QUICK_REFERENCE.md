# AI Ethics Assignment - Quick Reference Guide

## 📊 Assignment Overview

**Theme**: Designing Responsible and Fair AI Systems  
**Total Weight**: 100% + 10% Bonus  
**Deadline**: 7 days from assignment date  
**Group Work**: Yes (Peer Groups)

---

## 🎯 Parts at a Glance

| Part | Title | Weight | Deliverable | File Location |
|------|-------|--------|-------------|---------------|
| 1 | Theoretical Understanding | 30% | Written answers | `written_answers/AI_Ethics_Assignment.md` |
| 2 | Case Study Analysis | 40% | Written analysis | `written_answers/AI_Ethics_Assignment.md` |
| 3 | Practical Audit | 25% | Jupyter Notebook | `code/COMPAS_Fairness_Audit.ipynb` |
| 4 | Ethical Reflection | 5% | Written reflection | `written_answers/AI_Ethics_Assignment.md` |
| Bonus | Healthcare Policy | +10% | Policy document | `bonus_task/Healthcare_AI_Ethics_Policy.md` |

---

## 📝 Part 1: Theoretical Understanding (30%)

### Short Answer Questions
1. **Algorithmic Bias**: Definition + 2 examples
2. **Transparency vs. Explainability**: Differences + importance
3. **GDPR Impact**: How it affects AI development in EU

### Matching Exercise
Match 4 ethical principles to definitions:
- Justice
- Non-maleficence
- Autonomy
- Sustainability

**Status**: ✅ COMPLETED

---

## 🔍 Part 2: Case Study Analysis (40%)

### Case 1: Amazon's Biased Hiring Tool
**Tasks**:
1. Identify sources of bias (training data, model design, etc.)
2. Propose 3 fixes to improve fairness
3. Suggest metrics to evaluate fairness

**Key Concepts**: Training data bias, feature engineering, fairness constraints

### Case 2: Facial Recognition in Policing
**Tasks**:
1. Discuss ethical risks (wrongful arrests, privacy violations)
2. Recommend responsible deployment policies

**Key Concepts**: False positives, due process, surveillance, community impact

**Status**: ✅ COMPLETED

---

## 💻 Part 3: Practical Audit (25%)

### Dataset: COMPAS Recidivism Dataset

**Analysis Steps**:
1. Load and preprocess data
2. Calculate fairness metrics using AI Fairness 360
3. Generate visualizations
4. Write 300-word report

### Key Metrics to Calculate
- False Positive Rate (FPR) by race
- False Negative Rate (FNR) by race
- Disparate Impact Ratio
- Equal Opportunity Difference
- Average Odds Difference
- Selection Rate by race

### Required Visualizations
1. Score distribution by race
2. Confusion matrices (by race)
3. Error rate comparisons
4. Risk category breakdowns

**Deliverable**: Jupyter Notebook with code, visualizations, and report

**Status**: ✅ COMPLETED

---

## 🤔 Part 4: Ethical Reflection (5%)

**Prompt**: Reflect on a personal project (past or future). How will you ensure it adheres to ethical AI principles?

**Should Address**:
- Non-maleficence (do no harm)
- Autonomy and consent
- Privacy protection
- Fairness and justice
- Transparency
- Accountability

**Example Project Used**: AI-powered mental health chatbot for students

**Status**: ✅ COMPLETED

---

## 🏆 Bonus Task: Healthcare AI Ethics Policy (+10%)

**Deliverable**: 1-page policy guideline for ethical AI in healthcare

**Required Components**:
1. **Patient Consent Protocols**
   - Informed consent requirements
   - Right to opt-out
   - Data use permissions
   - Protections for vulnerable populations

2. **Bias Mitigation Strategies**
   - Training data diversity
   - Algorithmic fairness testing
   - Continuous monitoring
   - Intervention procedures

3. **Transparency Requirements**
   - Explainability standards
   - Clinical validation
   - Provider training
   - Public reporting

**Status**: ✅ COMPLETED

---

## 🛠️ Technical Setup

### Required Tools
- Python 3.7+ (3.8-3.10 recommended)
- Jupyter Notebook
- AI Fairness 360 (IBM toolkit)

### Installation
```powershell
# Create virtual environment
python -m venv venv
.\venv\Scripts\Activate.ps1

# Install packages
pip install -r requirements.txt
```

### Key Libraries
- `aif360`: Bias detection and mitigation
- `pandas`: Data manipulation
- `numpy`: Numerical computing
- `matplotlib`, `seaborn`: Visualization
- `scikit-learn`: Machine learning utilities

---

## 📤 Submission Requirements

### 1. PDF Submission (Peer Review)
**File**: `AI_Ethics_Group_[YourGroupName].pdf`  
**Contents**: Parts 1, 2, and 4 (written answers)  
**Source**: `written_answers/AI_Ethics_Assignment.md`

### 2. GitHub Submission (Code)
**Repository**: Public or shared with instructors  
**Contents**:
- Jupyter notebook (`COMPAS_Fairness_Audit.ipynb`)
- Requirements file
- README with setup instructions
- All supporting files

### 3. Community Article (Bonus)
**Platform**: PLP Academy Community  
**Channel**: #AIEthicsAssignment  
**Content**: Healthcare AI Ethics Policy

---

## ⚖️ Grading Rubric

| Criteria | Weight | What's Assessed |
|----------|--------|-----------------|
| **Theoretical Accuracy** | 30% | Understanding of bias, transparency, GDPR, ethical principles |
| **Case Study Depth & Solutions** | 40% | Analysis depth, solution quality, policy recommendations |
| **Technical Audit Execution** | 25% | Code quality, fairness metrics, visualizations, report |
| **Reflection & Creativity** | 5% | Thoughtfulness, personal engagement, practical application |
| **Bonus Task** | +10% | Policy comprehensiveness, professionalism, implementability |

---

## 🎓 Key Learning Objectives

By completing this assignment, you will:

1. **Understand** core AI ethics principles (fairness, transparency, accountability)
2. **Identify** sources of algorithmic bias in real-world systems
3. **Analyze** bias using quantitative fairness metrics
4. **Propose** concrete solutions to mitigate discrimination
5. **Apply** ethical frameworks to policy development
6. **Develop** technical skills with bias detection tools (AI Fairness 360)

---

## 💡 Pro Tips

### For High Scores

1. **Go Beyond Surface Level**
   - Don't just define concepts—explain why they matter
   - Provide specific examples with numbers and context
   - Make connections between different parts of the assignment

2. **Demonstrate Critical Thinking**
   - Analyze trade-offs between different fairness definitions
   - Acknowledge complexities (e.g., impossibility of satisfying all fairness metrics)
   - Consider real-world implementation challenges

3. **Technical Excellence**
   - Code should be clean, well-commented, and reproducible
   - Visualizations should be publication-quality
   - Report should interpret results, not just report numbers

4. **Show Creativity**
   - Unique insights in case study analysis
   - Thoughtful personal reflection
   - Comprehensive bonus policy

### Common Pitfalls to Avoid

❌ Treating fairness metrics as just numbers without interpretation  
❌ Proposing vague solutions without implementation details  
❌ Code that doesn't run or has errors  
❌ Ignoring intersectionality (e.g., only considering race, not race + gender)  
❌ Writing in overly technical jargon without explanation  
❌ Superficial reflection that doesn't engage with ethical dilemmas  

---

## 📚 Essential Resources

### Datasets & Tools
- **COMPAS Dataset**: https://github.com/propublica/compas-analysis
- **AI Fairness 360**: https://aif360.readthedocs.io/
- **AIF360 GitHub**: https://github.com/Trusted-AI/AIF360

### Reading Materials
- **ProPublica**: "Machine Bias" article
- **EU AI Ethics Guidelines**: https://digital-strategy.ec.europa.eu/en/library/ethics-guidelines-trustworthy-ai
- **IBM Research**: AI Fairness 360 papers

### Community Support
- **PLP Academy**: #AIEthicsAssignment channel
- **Stack Overflow**: For technical issues
- **AI Fairness 360 GitHub Issues**: For toolkit-specific questions

---

## ✅ Completion Status

### Current Progress
- [x] Part 1: Theoretical Understanding
- [x] Part 2: Case Study Analysis  
- [x] Part 3: Practical Audit (Jupyter Notebook)
- [x] Part 4: Ethical Reflection
- [x] Bonus Task: Healthcare AI Ethics Policy
- [x] README and documentation files
- [ ] PDF export of written answers
- [ ] GitHub repository creation
- [ ] Community article posting

### Next Steps
1. **Review all content** for completeness and quality
2. **Run Jupyter notebook** from top to bottom to ensure no errors
3. **Export PDF** of written answers document
4. **Create GitHub repository** and push all files
5. **Prepare community article** from bonus task
6. **Submit** all components before deadline

---

## 🚀 You're Almost Done!

All major components are completed. Follow the `SUBMISSION_CHECKLIST.md` to finalize your submission.

**Questions?** Check:
1. `README.md` - Comprehensive project overview
2. `SETUP_GUIDE.md` - Technical setup instructions
3. `SUBMISSION_CHECKLIST.md` - Pre-submission review

---

**Build AI that's fair, transparent, and human-centric! 🌟**
