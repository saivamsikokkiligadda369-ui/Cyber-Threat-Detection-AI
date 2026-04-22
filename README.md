Cyber Threat Detection System using AI Technology
Overview
This project implements an AI-driven security framework designed to detect and classify network threats in real-time. By leveraging a hybrid approach combining Machine Learning (Voting Classifier) and Deep Learning (LSTM), the system achieves high accuracy in identifying malicious patterns and anomalies within network traffic.

Key Features
Hybrid AI Architecture: Combines an Ensemble Voting Classifier with Long Short-Term Memory (LSTM) networks to minimize false positives.

Real-time Detection: Capable of processing network logs to identify threats as they occur.

Interactive Dashboard: A visualization layer to monitor system status and view threat analysis results.


Secure Coding: Developed with a focus on backend stability and data integrity.

Tech Stack

Language: Python.

Libraries: Scikit-learn (Voting Classifier), TensorFlow/Keras (LSTM), Pandas, NumPy.


Environment: Linux / Windows.


Frontend: Python-based dashboard or React (optional/as per implementation).

System Architecture
The system follows a three-stage pipeline to ensure robust threat identification:

Data Preprocessing: Cleaning and normalizing raw network traffic data.

Feature Engineering: Extracting relevant security features for model training.

Hybrid Modeling: * Voting Classifier: Aggregates predictions from multiple base learners.

LSTM: Analyzes sequential patterns to detect sophisticated, time-based attacks.

Installation
Clone the repository:

Bash
git clone https://github.com/saivamsikokkiligadda369-ui/Cyber-Threat-Detection.git
cd Cyber-Threat-Detection
Install dependencies:

Bash
pip install -r requirements.txt
Run the application:

Bash
python main.py
Dataset
The model was trained and validated using standard cybersecurity datasets (e.g., NSL-KDD or CICIDS), focusing on various attack vectors like DoS, R2L, and U2R.

Author

Sai Vamsi Kokkiligadda 


GitHub: saivamsikokkiligadda369-ui 


Education: B.Tech in CSE - Cyber Security