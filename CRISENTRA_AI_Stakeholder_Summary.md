# CRISENTRA AI
## AI-Powered Disaster Message Analysis & Triage

**Project Overview**

CRISENTRA AI is an AI-powered disaster-message analysis system designed to support emergency-response teams in organizing and assessing large volumes of incoming disaster-related messages.

### 1. The Problem

During natural disasters and emergencies, people share messages requesting rescue, reporting injuries, identifying missing individuals and communicating infrastructure damage. Reviewing and categorizing these messages manually can be challenging when message volumes are high.

### 2. The Proposed Solution

CRISENTRA AI uses Natural Language Processing (NLP) and machine learning to analyze disaster-related messages and support the triage process.

Its key capabilities include:

- **Message Classification:** Categorizes messages into 10 humanitarian categories, including rescue, injured, missing, requests and infrastructure.
- **Information Extraction:** Identifies relevant information from message content.
- **Actionability Assessment:** Evaluates whether a message contains actionable information.
- **Completeness Assessment:** Checks whether sufficient information is available.
- **Priority Assessment:** Helps identify messages that may require greater attention.
- **Interactive Dashboard:** Presents analysis results to support easier review.

### 3. Technical Approach & Model Performance

| Component | Implementation |
|---|---|
| Dataset | HumAID – 43,409 messages |
| NLP Model | Fine-tuned RoBERTa |
| Programming | Python |
| Deep Learning | PyTorch |
| Model Accuracy | 79.00% |
| Test F1-score | 76.11% |
| Interface | React, TypeScript and Streamlit |

### 4. Potential Business Value

The system demonstrates how automated message classification and priority assessment can help disaster-response teams:

- Organize incoming messages into meaningful categories.
- Identify potentially urgent humanitarian needs for review.
- Reduce the effort involved in manually sorting messages.
- Access structured information through a centralized interface.

These are potential operational benefits; response-time reductions and improvements in rescue outcomes have not yet been measured.

### 5. Limitations & Responsible Use

CRISENTRA AI is designed as a decision-support system. Its predictions and priority assessments should be reviewed by human responders before operational decisions are made. Model performance may also vary across languages, disaster types and real-world message conditions.

### 6. Conclusion

CRISENTRA AI demonstrates the application of Python, NLP, deep learning and interactive data visualization to a real-world humanitarian challenge.

**Project Vision:** Explainable Technology for Automated Crisis Triage and Intelligence Computing.
