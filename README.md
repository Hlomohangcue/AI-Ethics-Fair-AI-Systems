# AI Ethics Assignment - Project Overview

## 📁 Project Structure

```
AI Ethics wk-7/
├── written_answers/
│   └── AI_Ethics_Assignment.md          # Parts 1, 2, and 4 (PDF export)
├── code/
│   └── COMPAS_Fairness_Audit.ipynb     # Part 3: Practical Audit
├── bonus_task/
│   └── Healthcare_AI_Ethics_Policy.md   # Bonus: Healthcare Policy
└── README.md                             # This file
```

## 📋 Assignment Checklist

### Part 1: Theoretical Understanding (30%) ✅
- [x] Q1: Define algorithmic bias with examples
- [x] Q2: Explain transparency vs. explainability
- [x] Q3: GDPR's impact on AI development
- [x] Ethical principles matching exercise

### Part 2: Case Study Analysis (40%) ✅
- [x] Case 1: Amazon's biased hiring tool
  - [x] Identify sources of bias
  - [x] Propose three fixes
  - [x] Suggest fairness metrics
- [x] Case 2: Facial recognition in policing
  - [x] Discuss ethical risks
  - [x] Recommend deployment policies

### Part 3: Practical Audit (25%) ✅
- [x] Load and preprocess COMPAS dataset
- [x] Analyze racial bias using AI Fairness 360
- [x] Generate visualizations
- [x] Write 300-word report with remediation steps

### Part 4: Ethical Reflection (5%) ✅
- [x] Personal project reflection on ethical AI principles

### Bonus Task (10%) ✅
- [x] 1-page healthcare AI ethics policy
- [x] Patient consent protocols
- [x] Bias mitigation strategies
- [x] Transparency requirements

## 🚀 Getting Started

### 1. Setup Environment

```powershell
# Create virtual environment
python -m venv venv

# Activate virtual environment
.\venv\Scripts\Activate.ps1

# Install required packages
pip install aif360 pandas numpy matplotlib seaborn scikit-learn jupyter
```

### 2. Run the Jupyter Notebook

```powershell
# Navigate to code directory
cd code

# Launch Jupyter Notebook
jupyter notebook COMPAS_Fairness_Audit.ipynb
```

### 3. Export Written Answers to PDF

**Option 1: Using VS Code**
1. Open `AI_Ethics_Assignment.md`
2. Right-click in editor
3. Select "Markdown Preview"
4. In preview, right-click → "Open in Browser"
5. Print → Save as PDF

**Option 2: Using Pandoc**
```powershell
# Install pandoc (if not installed)
# Download from: https://pandoc.org/installing.html

# Convert to PDF
pandoc written_answers/AI_Ethics_Assignment.md -o AI_Ethics_Assignment.pdf --pdf-engine=wkhtmltopdf
```

**Option 3: Using an online converter**
- Upload `AI_Ethics_Assignment.md` to https://www.markdowntopdf.com/
- Download the generated PDF

## 📊 Key Resources

### Datasets
- **COMPAS Dataset**: Automatically loaded from ProPublica's GitHub in the notebook
- **Alternative download**: https://github.com/propublica/compas-analysis

### Libraries
- **AI Fairness 360**: IBM's toolkit for bias detection and mitigation
  - Documentation: https://aif360.readthedocs.io/
  - GitHub: https://github.com/Trusted-AI/AIF360

### Frameworks
- **EU Ethics Guidelines for Trustworthy AI**: https://digital-strategy.ec.europa.eu/en/library/ethics-guidelines-trustworthy-ai
- **ProPublica's COMPAS Analysis**: https://www.propublica.org/article/machine-bias-risk-assessments-in-criminal-sentencing

## 📝 Submission Guidelines

### For PDF Submission (Group Peer Reviews)
1. Export `AI_Ethics_Assignment.md` to PDF
2. Name it: `AI_Ethics_Group_[YourGroupName].pdf`
3. Submit via the designated platform

### For GitHub Submission (Code & Visualizations)
```powershell
# Initialize git repository (if not already initialized)
git init

# Add files
git add .

# Commit
git commit -m "AI Ethics Assignment: COMPAS Fairness Audit"

# Create GitHub repository and push
# Follow GitHub's instructions for pushing to a new repository
```

### For Bonus Task (PLP Academy Community Article)
1. Copy content from `Healthcare_AI_Ethics_Policy.md`
2. Format as an article for the community
3. Share in the #AIEthicsAssignment channel

## 🎯 Grading Rubric Reference

| Criteria | Weight | Location in Submission |
|----------|--------|------------------------|
| Theoretical Accuracy | 30% | Parts 1 & 2 in written answers |
| Case Study Depth & Solutions | 40% | Part 2 in written answers |
| Technical Audit Execution | 25% | Part 3 Jupyter notebook |
| Reflection & Creativity | 5% | Part 4 in written answers |

## 💡 Tips for Success

1. **Run all notebook cells**: Ensure all code executes without errors before submission
2. **Visualizations**: Make sure all plots are clearly labeled and interpretable
3. **Analysis depth**: Don't just report numbers—interpret what they mean for fairness
4. **Citations**: Reference sources appropriately (ProPublica, AIF360 documentation)
5. **Group collaboration**: Divide work but review together for consistency

## 🔍 What to Look For in Your Analysis

### Red Flags for Bias:
- False positive rate difference > 10% between groups
- Disparate impact ratio < 0.8 or > 1.25
- Selection rates differ significantly by race
- Confusion matrices show asymmetric errors

### Signs of Fairness:
- Equal opportunity difference ≈ 0
- Equalized odds across demographic groups
- Calibration: scores mean the same thing for all groups
- Statistical parity (or justified deviations)

## 📚 Additional Reading (Optional)

- Angwin, J., et al. (2016). "Machine Bias." ProPublica.
- Barocas, S., & Selbst, A. D. (2016). "Big Data's Disparate Impact." California Law Review.
- Obermeyer, Z., et al. (2019). "Dissecting racial bias in an algorithm used to manage the health of populations." Science.
- Buolamwini, J., & Gebru, T. (2018). "Gender Shades: Intersectional Accuracy Disparities in Commercial Gender Classification."

## ❓ Troubleshooting

### Notebook Won't Load Dataset
- Check internet connection (loads from ProPublica's GitHub)
- Download CSV manually and update file path in notebook
- Verify pandas is installed: `pip install pandas`

### AI Fairness 360 Installation Issues
```powershell
# Try with specific version
pip install aif360==0.6.1

# If errors persist, create fresh environment
python -m venv fresh_env
.\fresh_env\Scripts\Activate.ps1
pip install --upgrade pip
pip install aif360 pandas numpy matplotlib seaborn scikit-learn
```

### PDF Export Issues
- Ensure markdown preview works in VS Code
- Use online converter as fallback
- Check that all images/visualizations are embedded

## 🤝 Group Collaboration Tips

1. **Divide responsibilities**:
   - Member 1: Parts 1 & 4 (theory & reflection)
   - Member 2: Part 2 (case studies)
   - Member 3: Part 3 (practical audit & code)
   - All: Review and edit together

2. **Use version control**: Commit changes regularly with descriptive messages

3. **Document assumptions**: If you make decisions (e.g., threshold choices), document reasoning

4. **Peer review**: Each member should review others' work before final submission

## 📧 Questions?

- **PLP Academy Community**: Post in #AIEthicsAssignment
- **AI Fairness 360 Help**: Check GitHub issues or documentation
- **Technical Issues**: Stack Overflow or course instructors

---

**Good luck with your assignment! Build AI that's fair, transparent, and human-centric! 🌟**
