The Healthcare Chatbot is a Python-based application designed to help users identify possible health problems based on their symptoms. The chatbot interacts with users, asks about their discomfort, and analyzes the symptoms using a dataset of common health issues.
Based on the input, the system predicts the possible health problem, determines the severity level, and suggests home remedies or medical consultation if required.

Features
🤖 Interactive chatbot conversation
🔍 Symptom-based health problem detection
⚠️ Pain level–based severity prediction
💊 Home remedy suggestions
🛡️ Prevention tips
🚑 Emergency warning for severe conditions

Technologies Used
Python
Pandas
Regular Expressions (Regex)
Difflib (Fuzzy Matching)
CSV Dataset

How to Run
Install required library
pip install pandas
Download the dataset file.
Run the Python program
python healthcare_chatbot.py

How It Works
User describes their health condition.
Chatbot asks for the affected body part.
User rates pain level (1–5).
System analyzes symptoms using the dataset.
Chatbot suggests:
Possible health problem
Severity level
Home remedies
Prevention tips
Doctor consultation if needed
