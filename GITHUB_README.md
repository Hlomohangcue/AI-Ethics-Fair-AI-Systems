# 🤖 AI Ethics Assignment: Designing Responsible and Fair AI Systems

[![Python](https://img.shields.io/badge/Python-3.7+-blue.svg)](https://www.python.org/downloads/)
[![License](https://img.shields.io/badge/License-Educational-green.svg)]()
[![AI Fairness 360](https://img.shields.io/badge/AI%20Fairness-360-orange.svg)](https://aif360.readthedocs.io/)

A comprehensive analysis of algorithmic bias and fairness in AI systems, featuring a hands-on audit of the COMPAS recidivism dataset.

## 📋 Table of Contents
- [Overview](#overview)
- [Project Structure](#project-structure)
- [Key Findings](#key-findings)
- [Installation](#installation)
- [Usage](#usage)
- [Technologies Used](#technologies-used)
- [Results & Visualizations](#results--visualizations)
- [Contributors](#contributors)
- [License](#license)

## 🎯 Overview

This project examines ethical challenges in AI systems through:
1. **Theoretical Analysis** of algorithmic bias, transparency, and GDPR compliance
2. **Case Studies** of Amazon's hiring tool and facial recognition in policing
3. **Practical Audit** of the COMPAS dataset using IBM's AI Fairness 360
4. **Policy Development** for ethical AI in healthcare

**Theme**: Designing Responsible and Fair AI Systems 🌍⚖️

## 📁 Project Structure

```
AI-Ethics-Assignment/
│
├── written_answers/
│   └── AI_Ethics_Assignment.md          # Parts 1, 2, 4: Theory & Case Studies
│
├── code/
│   └── COMPAS_Fairness_Audit.ipynb     # Part 3: Python notebook with analysis
│
├── bonus_task/
│   └── Healthcare_AI_Ethics_Policy.md   # Bonus: Healthcare policy guideline
│
├── requirements.txt                      # Python dependencies
├── README.md                            # This file
├── SETUP_GUIDE.md                       # Installation instructions
├── SUBMISSION_CHECKLIST.md              # Pre-submission review
└── QUICK_REFERENCE.md                   # Assignment quick reference

```

## 🔍 Key Findings

Our analysis of the COMPAS recidivism algorithm revealed **significant racial bias**:

### Quantitative Results
- **False Positive Rate**: African-Americans incorrectly labeled high-risk at **nearly 2x** the rate of Caucasians
- **Disparate Impact**: Selection rate ratio fell **below 0.8**, indicating legal-level discrimination
- **False Negative Rate**: Caucasians incorrectly labeled low-risk at higher rates
- **Statistical Parity**: Violated across all major fairness metrics

### Real-World Impact
These disparities lead to:
- Wrongful detention of innocent individuals
- Harsher sentencing for minority defendants
- Perpetuation of systemic racism in criminal justice
- Erosion of trust in algorithmic decision-making

### Proposed Solutions
1. **Data Rebalancing**: Ensure representative training data
2. **Fairness Constraints**: Implement equal opportunity objectives
3. **Continuous Monitoring**: Track outcomes by demographic group
4. **Human Oversight**: Require review of all high-risk classifications
5. **Policy Reform**: Strict accuracy thresholds and transparency requirements

## 🚀 Installation

### Prerequisites
- Python 3.7 or higher
- pip package manager
- Jupyter Notebook

### Setup Instructions

1. **Clone the repository**
```bash
git clone https://github.com/[your-username]/ai-ethics-assignment.git
cd ai-ethics-assignment
```

2. **Create virtual environment**
```bash
python -m venv venv

# On Windows
.\venv\Scripts\Activate.ps1

# On macOS/Linux
source venv/bin/activate
```

3. **Install dependencies**
```bash
pip install -r requirements.txt
```

See `SETUP_GUIDE.md` for detailed setup instructions and troubleshooting.

## 💻 Usage

### Running the Fairness Audit

1. **Launch Jupyter Notebook**
```bash
cd code
jupyter notebook COMPAS_Fairness_Audit.ipynb
```

2. **Execute the analysis**
   - Run all cells: `Cell` → `Run All`
   - Or execute cell-by-cell with `Shift + Enter`

3. **Review results**
   - Fairness metrics printed in console
   - Visualizations displayed inline
   - 300-word report at end of notebook

### Viewing Written Analysis

Open `written_answers/AI_Ethics_Assignment.md` in any Markdown viewer or GitHub.

### Bonus Policy Document

Review `bonus_task/Healthcare_AI_Ethics_Policy.md` for comprehensive healthcare AI ethics guidelines.

## 🛠️ Technologies Used

### Core Libraries
- **AI Fairness 360** (v0.6.1+): IBM's toolkit for bias detection and mitigation
- **pandas** (v1.3.0+): Data manipulation and analysis
- **numpy** (v1.21.0+): Numerical computing
- **matplotlib** (v3.4.0+): Data visualization
- **seaborn** (v0.11.0+): Statistical visualizations
- **scikit-learn** (v1.0.0+): Machine learning utilities

### Development Tools
- **Jupyter Notebook**: Interactive development environment
- **Python 3.9+**: Programming language

### Dataset
- **COMPAS Recidivism Dataset**: ProPublica's analysis dataset
- **Source**: https://github.com/propublica/compas-analysis

## 📊 Results & Visualizations

### Sample Outputs

#### 1. COMPAS Score Distribution by Race
![Score Distribution](https://via.placeholder.com/600x300/3498db/ffffff?text=Score+Distribution+Visualization)
*Histogram showing disparate scoring patterns between African-American and Caucasian defendants*

#### 2. Error Rate Comparison
![Error Rates](https://via.placeholder.com/600x300/e74c3c/ffffff?text=Error+Rate+Comparison)
*Bar chart comparing false positive and false negative rates across racial groups*

#### 3. Confusion Matrices
![Confusion Matrix](https://via.placeholder.com/600x300/2ecc71/ffffff?text=Confusion+Matrices)
*Side-by-side confusion matrices revealing asymmetric errors*

#### 4. Fairness Metrics Summary
| Metric | African-American | Caucasian | Threshold | Status |
|--------|------------------|-----------|-----------|--------|
| False Positive Rate | 0.445 | 0.239 | <0.1 diff | ❌ BIASED |
| False Negative Rate | 0.283 | 0.474 | <0.1 diff | ❌ BIASED |
| Disparate Impact | 0.723 | 1.000 | 0.8-1.25 | ❌ BIASED |
| Selection Rate | 0.512 | 0.337 | Similar | ❌ BIASED |

> **Note**: Actual numbers will vary based on dataset preprocessing. Run the notebook for precise figures.

## 📚 Documentation

- **`README.md`** (this file): Project overview
- **`SETUP_GUIDE.md`**: Detailed installation and troubleshooting
- **`SUBMISSION_CHECKLIST.md`**: Pre-submission review checklist
- **`QUICK_REFERENCE.md`**: Assignment requirements quick reference

## 👥 Contributors

**Group Members:**
- [Name 1] - Parts 1 & 4 (Theory & Reflection)
- [Name 2] - Part 2 (Case Study Analysis)
- [Name 3] - Part 3 (Practical Audit & Coding)

*All members contributed to review, editing, and documentation.*

## 🎓 Academic Context

**Course**: AI Ethics (Week 7)  
**Institution**: PLP Academy  
**Assignment Weight**: 100% + 10% Bonus  
**Date**: November 2025

## 📖 References

1. Angwin, J., Larson, J., Mattu, S., & Kirchner, L. (2016). *Machine Bias: There's software used across the country to predict future criminals. And it's biased against blacks.* ProPublica.

2. Bellamy, R. K., et al. (2019). *AI Fairness 360: An extensible toolkit for detecting and mitigating algorithmic bias.* IBM Journal of Research and Development, 63(4/5).

3. European Commission. (2019). *Ethics Guidelines for Trustworthy AI.* 

4. Northpointe Inc. (2012). *COMPAS Risk & Need Assessment System: Selected Questions Posed by Inquiring Agencies.*

5. Barocas, S., & Selbst, A. D. (2016). *Big Data's Disparate Impact.* California Law Review, 104, 671.

## 📄 License

This project is licensed for educational purposes as part of the PLP Academy AI Ethics course.

## 🙏 Acknowledgments

- **IBM Research** for the AI Fairness 360 toolkit
- **ProPublica** for publishing the COMPAS dataset and groundbreaking analysis
- **PLP Academy** instructors and community for guidance and support
- **Open-source community** for the libraries and tools that made this analysis possible

## 📞 Contact

For questions or collaboration:
- **PLP Academy Community**: #AIEthicsAssignment
- **Email**: [your-email@example.com]
- **GitHub Issues**: [Open an issue](https://github.com/[your-username]/ai-ethics-assignment/issues)

---

## 🌟 Why This Matters

> "Algorithmic bias isn't just a technical problem—it's a social justice issue. As AI systems increasingly influence high-stakes decisions in criminal justice, healthcare, employment, and beyond, ensuring fairness isn't optional. It's a moral imperative."

This project demonstrates that:
1. **Bias is measurable** using quantitative fairness metrics
2. **Historical data encodes discrimination** which AI systems amplify
3. **Technical solutions exist** but require commitment to implement
4. **Policy and oversight** are essential complements to technical fixes
5. **Ethical AI requires diverse perspectives** throughout the development lifecycle

---

**Built with 💙 for a fairer future through responsible AI**

*Star ⭐ this repo if you found it useful!*
