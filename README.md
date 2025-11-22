# AI Ethics Audit: COMPAS Recidivism Risk Assessment

![AI Ethics PDF](Public/AI%20Ethics%20Assignment%20week%207.pdf)

#  Project Overview
This project conducts an ethical audit of a machine learning model trained on the COMPAS (Correctional Offender Management Profiling for Alternative Sanctions) dataset to assess racial bias in recidivism risk predictions. The analysis follows established AI ethics principles and implements bias detection and mitigation techniques.

# Objective
To identify, measure, and mitigate racial bias in algorithmic risk assessment tools used in criminal justice systems, ensuring fair and equitable treatment across different demographic groups.

# Dataset
COMPAS Recidivism Dataset

Source: ProPublica's analysis of COMPAS risk scores

Size: 5,278 defendants from Broward County, Florida (2013-2014)

Target Variable: Two-year recidivism (two_year_recid)

Protected Attribute: Race (African-American vs. Caucasian)

Features: Age, charge degree, priors count, risk score text

# Ethical Concerns Identified
# Initial Bias Findings

The audit revealed significant racial disparities in the model's predictions:

Higher False Positive Rates for African-American defendants

Disproportionate misclassification of low-risk African-American defendants as high-risk

Violation of equalized odds across racial groups

# Impact
These biases could lead to:

Unjust sentencing recommendations

Over-policing in minority communities

Reinforcement of existing systemic inequalities

Violation of fundamental rights to fair treatmen


#  Technical Implementation
Tools & Libraries
Python 3.x

AI Fairness 360 (AIF360) - IBM's comprehensive fairness toolkit

scikit-learn - Machine learning models

pandas & numpy - Data manipulation

matplotlib - Visualization

# Key Findings
# 1. Data Bias
Training data reflects historical biases in the criminal justice system

Imbalanced representation and outcomes across racial groups

Feature selection can inadvertently encode proxy variables for race

# 2. Algorithmic Fairness
Standard ML models can amplify existing societal biases

Fairness-unaware training leads to discriminatory outcomes

Multiple fairness definitions may conflict (fairness-accuracy trade-off)

# 3. Mitigation Effectiveness
Reweighing effectively reduces statistical disparities

No single technique eliminates all forms of bias

Continuous monitoring is essential for deployed systems

# Disclaimer: This audit demonstrates technical methods for bias detection and mitigation. The findings should not be construed as legal advice or definitive statements about the COMPAS algorithm. Real-world deployment requires careful consideration of legal, ethical, and domain-specific factors.