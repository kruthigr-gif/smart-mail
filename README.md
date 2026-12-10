📧 Smart Mail
Real-Life Email Priority Prediction System

An ML-Powered Intelligent Email Classification & Inbox Management System

Turning email overload into intelligent prioritization.

A real-world Machine Learning application that analyzes actual Gmail messages, predicts their importance, and helps users organize their inbox using Natural Language Processing, metadata analysis, and supervised learning.

🚀 Overview
Managing an overloaded inbox is a daily challenge. Important emails containing deadlines, financial alerts, security notifications, meeting updates, and work assignments often get buried beneath promotional messages and routine notifications.

The Email Priority Prediction System solves this problem by transforming ordinary email messages into actionable priority insights.

Unlike traditional spam filters that simply separate spam from legitimate messages, this system evaluates the importance of each email and classifies it into five meaningful priority levels:

🔴 Critical – Highly important emails requiring immediate attention.
🟠 High – Important emails that should be addressed soon.
🟡 Medium – Emails requiring attention but not immediate action.
🟢 Low – General notifications and less important communication.
⚫ Spam – Unwanted or irrelevant messages.
The application integrates directly with Gmail through the official Gmail API and Google OAuth 2.0 authentication. It collects real email data, performs NLP preprocessing, extracts text and contextual features, trains multiple machine learning models, and predicts the priority of incoming or manually entered emails.

It also includes an optional confirmation-based Gmail labeling feature that helps users organize their actual inbox.

✨ Key Features
Feature	Description
📩 Real Gmail Integration	Collects actual emails through the official Gmail API.
🔐 OAuth 2.0 Authentication	Secure Google authentication without collecting Gmail passwords.
🧹 NLP Preprocessing	Cleans and prepares real email content for machine learning.
🧠 Multiple ML Algorithms	Compares Logistic Regression, Random Forest, SVM, and Naive Bayes.
📊 TF-IDF Feature Extraction	Converts email content into meaningful numerical representations.
📝 Metadata Analysis	Uses sender information, recipient count, time, and email length.
✍️ Manual Email Entry	Supports manually adding and labeling genuine emails.
🎯 Priority Prediction	Classifies messages into five priority levels.
📈 Model Evaluation	Evaluates models using accuracy, precision, recall, F1-score, and confusion matrices.
🏷️ Gmail Auto-Labeling	Optionally applies approved priority and category labels to Gmail messages.
🔒 Privacy-Focused Processing	Processes exported email data locally and uses least-privilege Gmail permissions.
🏗️ System Architecture
The system follows an end-to-end machine learning pipeline, starting with real email collection and ending with intelligent priority prediction and optional Gmail organization.


🔄 How It Works
1. Email Collection

The system retrieves actual Gmail messages using the official Gmail API. Alternatively, users can manually enter emails from Gmail, Outlook, or other email providers.

2. Data Storage

Collected messages are stored locally in CSV format with relevant email content and metadata.

3. Text Preprocessing

Raw email content is cleaned using NLP techniques to remove unnecessary formatting, URLs, email addresses, punctuation, digits, and stopwords.

4. Feature Extraction

The system extracts two categories of features:

Textual features using TF-IDF.
Contextual metadata such as recipient count, time of day, sender information, and email length.
5. Machine Learning Classification

Multiple supervised learning algorithms analyze the extracted features and predict the email's priority.

6. Prediction & Evaluation

The system displays the predicted priority and individual model predictions. Model performance is evaluated using standard classification metrics.

7. Gmail Organization

Users can optionally review and approve suggested Gmail labels before changes are applied to their mailbox.

🧠 Machine Learning & NLP
The project combines Natural Language Processing with structured metadata to understand email importance from both its content and context.

1. Text Preprocessing
Real-world email messages contain HTML formatting, hyperlinks, URLs, special characters, unnecessary spaces, and commonly occurring words.

The preprocessing pipeline includes:

Converting text to lowercase.
Removing URLs and hyperlinks.
Removing email addresses.
Removing numerical digits and punctuation.
Removing English stopwords.
Handling missing subject and body fields.
Combining subject and body into a cleaned-text representation.
This produces consistent textual input for downstream feature extraction.

2. TF-IDF Vectorization
Term Frequency–Inverse Document Frequency (TF-IDF) converts cleaned email text into numerical feature vectors.

It identifies words that are particularly informative within an email compared with the overall email collection.

For example:

Urgent
Deadline
Meeting
Invoice
Payment
Security
Unsubscribe
Offer
These terms can provide useful signals when identifying different email priorities.

3. Metadata Feature Extraction
Email content alone may not provide enough context to determine importance.

Therefore, the system also considers structured email information.

Metadata Feature	Purpose
Sender Information	Provides additional sender-related context.
Recipient Count	Helps distinguish individual communication from bulk messages.
Time of Day	Identifies when an email was received.
Subject Length	Captures subject-related information.
Body Length	Captures message size.
Complete Text Length	Represents overall email content length.
Email Source	Identifies the source of the email.
Combining textual and metadata features allows the classifiers to consider both the message content and its surrounding context.

🤖 Machine Learning Models
The system implements and compares four supervised machine learning algorithms.

Algorithm	Approach	Role
Logistic Regression	Linear classification	Baseline model with interpretable predictions.
Random Forest	Ensemble of decision trees	Captures relationships between text and metadata features.
Support Vector Machine (SVM)	Maximum-margin classification	Handles high-dimensional text representations.
Naive Bayes	Probabilistic classification	Provides a lightweight approach to text classification.
The email dataset is separated into:

Training Set: Used to train the classifiers.
Validation Set: Used to assess model behavior during development.
Test Set: Used for independent model evaluation.
Feature scaling is applied where required, and trained models and the scaler are saved for subsequent predictions.

The system also allows users to compare predictions from individual classifiers for the same email.

📊 Model Evaluation
Model performance is measured using multiple classification metrics.

Metric	What It Measures
Accuracy	Overall percentage of correctly classified emails.
Precision	How many predicted emails actually belong to the predicted class.
Recall	How effectively the model identifies emails belonging to a particular class.
F1-Score	Balance between precision and recall.
Confusion Matrix	Displays correct predictions and misclassifications across priority categories.
Confusion matrices help identify classification errors, such as confusing a Critical security alert with a High-priority work message.

The evaluation process helps compare different algorithms and understand their strengths and limitations.

🗂️ Data Sources: Real Emails and Curated Demo Data
The project supports three ways to provide email records:

Gmail: Export actual messages with 0a_gmail_collector.py. This requires your own Google OAuth Desktop App credentials.
Manual entry: Run 0b_manual_email_input.py to enter and label selected genuine emails from Gmail, Outlook, or another provider.
Curated demonstration data: Run 0_email_collector.py to create real_world_emails.csv, a local set of 33 illustrative email examples covering work, commerce, social, finance, personal, and other categories. This is generated example data, not a live collection from those services.
To try the curated examples:

py .\0_email_collector.py
The generated file is included in this repository for convenience. Replace it with manually labelled data or your own Gmail export for real inbox analysis. Gmail exports and other CSV files remain excluded from Git to protect email content.

📬 Real Gmail Integration
One of the most important aspects of this project is its integration with an actual Gmail account.

Rather than relying exclusively on synthetic or predefined datasets, the application can collect real inbox messages using Google's official APIs.

Gmail Data Collection
The Gmail collector uses:

Official Gmail API.
Google OAuth 2.0 authentication.
Read-only Gmail permissions by default.
Custom Gmail search queries.
Configurable maximum email export limits.
Local CSV storage.
Users can collect messages based on queries such as:

Inbox messages.
Unread emails.
Emails received within a specified period.
The exported dataset includes:

Message ID.
Sender address.
Recipients.
Subject.
Date.
Email body.
Time of day.
Recipient count.
Email source.
Existing Gmail labels.
Content category.
Manual Email Entry
The system also supports manually entering genuine emails.

Users can provide:

Sender address.
Subject.
Email body.
Time of day.
Number of recipients.
Email source.
Priority label.
This provides flexibility for users who want to work with selected emails or email services other than Gmail.

🏷️ Intelligent Gmail Labeling
Beyond predicting email priority, the system includes an optional Gmail organization feature.

It can identify and apply custom labels based on priority and email category.

Priority Labels
Urgent
Critical
High
Medium
Low
Spam
Category Labels
Important
Spam
Promotional
Personal
Work/Academic
Normal
Safety Mechanism
Gmail labeling is designed around explicit user approval.

Before modifying Gmail, the application:

Identifies suggested priority and category labels.
Previews the expected Gmail changes.
Requests explicit user confirmation.
Applies approved custom labels to a limited number of messages per run.
Important: The application only adds or updates custom Gmail labels. It does not send emails, delete messages, archive conversations, or mark messages as Gmail Spam.

This approach provides inbox organization while reducing the risk of unintended mailbox modifications.

🔐 Security & Privacy
Since email messages may contain sensitive personal and professional information, the project follows a privacy-conscious design.

Google OAuth 2.0 authentication instead of password collection.
Read-only Gmail access by default.
Separate permissions for optional mailbox modification.
Local storage of exported email data.
Explicit confirmation before Gmail labeling.
Limited Gmail labeling operations per run.
Security recommendations:

Never upload OAuth credentials or access tokens to GitHub.
Keep exported personal email datasets out of public repositories.
Use environment variables or secure local configuration for sensitive credentials.
Revoke and regenerate exposed credentials or tokens.
🛠️ Technology Stack
Area	Technologies
Programming Language	Python
Machine Learning	Scikit-learn
Natural Language Processing	NLP, TF-IDF, Text Preprocessing
Classification Algorithms	Logistic Regression, Random Forest, SVM, Naive Bayes
Data Processing	Pandas, NumPy
Email Integration	Gmail API
Authentication	Google OAuth 2.0
Data Storage	CSV
Model Evaluation	Accuracy, Precision, Recall, F1-Score, Confusion Matrix
🎯 Real-World Applications
This system can be useful in several practical environments.

🎓 Academic Email Management

Helps students distinguish examination notifications, assignment deadlines, faculty communication, and general announcements.

💼 Professional Inbox Management

Helps professionals identify work assignments, meeting updates, financial communications, and important business emails.

🔐 Security & Financial Alerts

Helps bring potentially important account notifications, payment messages, and security-related emails to attention.

📨 Promotional Email Identification

Helps distinguish promotional campaigns and bulk communications from individual conversations.

⚡ Productivity Enhancement

Reduces the effort required to manually inspect every message and locate important communications.

🔮 Future Enhancements
Potential extensions to make the system more intelligent and personalized include:

Personalized priority classification based on individual user preferences.
Continuous Gmail synchronization for newly received messages.
Email thread analysis for better contextual understanding.
Deep learning-based text classification.
Confidence scores and explanations for predictions.
Graphical dashboard for email analytics and visualization.
Automatic deadline and meeting detection.
Intelligent follow-up and reminder suggestions.
Adaptive learning from user-approved priority corrections.
💡 What Makes This Project Different?
Traditional spam filters primarily focus on identifying unwanted emails.

This project takes a broader approach by considering the actual importance of legitimate emails.

Its key strengths are:

Real-world data integration: Uses actual Gmail messages rather than depending only on predefined email datasets.
Multi-dimensional analysis: Combines NLP-based textual features with structured email metadata.
Algorithm comparison: Implements four different supervised learning approaches.
Practical functionality: Goes beyond model predictions by offering optional Gmail organization.
Privacy-conscious design: Uses OAuth authentication, least-privilege access, and confirmation-based mailbox modifications.
Flexible data collection: Supports both Gmail integration and manual email entry.
👩‍💻 Project Objective
The primary objective is to demonstrate how Machine Learning and Natural Language Processing can be applied to a real-world productivity problem.

By combining real email integration, intelligent feature extraction, supervised classification, model evaluation, and controlled Gmail automation, the project provides an end-to-end approach to intelligent inbox management.

From email overload to intelligent prioritization.


📧 Email Priority Prediction System

Making every important email easier to find.

Built with Python, Machine Learning, NLP, and Gmail API.
