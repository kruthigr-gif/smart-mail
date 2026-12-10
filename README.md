# Smart Mind – Intelligent Email Priority Classification

MailMind is a machine learning-based email prioritization system that classifies emails into **Critical, High, Medium, Low, and Spam** categories using Natural Language Processing (NLP) and machine learning.

It integrates with Gmail through the **Gmail API and Google OAuth 2.0**, allowing users to analyze their emails and optionally apply priority labels after confirmation.

## Key Features

- **Gmail Integration:** Secure Gmail access using Google OAuth 2.0 and the Gmail API.
- **Manual Email Input:** Analyze emails from Gmail, Outlook, or other providers by entering their content manually.
- **Email Preprocessing:** Clean and prepare email subject and body text for machine learning.
- **NLP-Based Classification:** Use TF-IDF to extract meaningful text features.
- **Metadata Analysis:** Incorporate sender information, recipient count, email length, and time-related features.
- **Multiple ML Models:** Train and compare four machine learning algorithms.
- **Priority Prediction:** Classify emails into five priority categories.
- **Model Evaluation:** Evaluate model performance using accuracy, precision, recall, F1-score, and confusion matrices.
- **Optional Gmail Labeling:** Apply custom Gmail labels after user confirmation.

## Email Priority Categories

| Category | Description |
|---|---|
| Critical | Emails requiring immediate attention |
| High | Important emails that should be addressed soon |
| Medium | Emails requiring normal attention |
| Low | Emails with low urgency |
| Spam | Unwanted or irrelevant emails |

## System Architecture

```mermaid
flowchart TD
    A[Email Input] --> B{Input Source}
    B --> C[Gmail API]
    B --> D[Manual Email Entry]
    B --> E[Demo Dataset]
    C --> F[Email Collection]
    D --> F
    E --> F
    F --> G[Data Preprocessing]
    G --> H[Text Cleaning]
    H --> I[TF-IDF Feature Extraction]
    I --> J[Metadata Feature Extraction]
    J --> K[ML Model Training]
    K --> L[Email Priority Prediction]
    L --> M[Model Evaluation]
    L --> N[Optional Gmail Labeling]
```

## Project Workflow

### 1. Email Collection

MailMind supports three email input methods:

- **Gmail Collector:** Retrieves emails through the Gmail API after Google OAuth authentication.
- **Manual Input:** Allows users to enter email details manually.
- **Demo Dataset:** Generates 33 illustrative email records for testing and demonstration.

The demo dataset is illustrative and is not collected from live Gmail accounts.

### 2. Data Preprocessing

The collected emails are prepared for machine learning through:

- Converting text to lowercase.
- Removing URLs and email addresses.
- Removing digits and punctuation.
- Removing stopwords.
- Combining email subjects and bodies.
- Extracting relevant email metadata.

### 3. Feature Extraction

MailMind combines two types of features:

**Text Features**
- TF-IDF vectorization.
- Subject and body text.
- Important words and terms.

**Metadata Features**
- Sender information.
- Recipient count.
- Time of day.
- Subject length.
- Body length.
- Complete email text length.
- Email source.

### 4. Machine Learning Models

Four machine learning algorithms are implemented and evaluated:

1. Logistic Regression
2. Random Forest
3. Support Vector Machine (SVM)
4. Naive Bayes

The workflow includes training, validation, testing, and model saving. Scaling is applied where required.

### 5. Prediction and Evaluation

The trained models predict one of five email priority categories.

Model performance is evaluated using:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

### 6. Gmail Labeling

Users can optionally apply custom priority labels to Gmail messages after reviewing and confirming the action.

MailMind does not send, delete, archive, or mark emails as spam.

## Project Structure

| File | Purpose |
|---|---|
| `0_email_collector.py` | Generates the illustrative demo email dataset |
| `0a_gmail_collector.py` | Collects emails using the Gmail API |
| `0b_manual_email_input.py` | Accepts manually entered emails |
| `1_data_preprocessing_realemails.py` | Cleans and preprocesses email data |
| `GMAIL_API_SETUP.md` | Gmail API and OAuth setup instructions |
| `REAL_EMAILS_INTEGRATION_GUIDE.md` | Real email integration guide |
| `EXECUTION_WORKFLOW_REALEMAILS.md` | Execution workflow documentation |
| `START_HERE_REALEMAILS.md` | Getting started guide |
| `requirements-gmail.txt` | Gmail integration dependencies |

## Technology Stack

| Area | Technologies |
|---|---|
| Programming Language | Python |
| Machine Learning | Scikit-learn |
| NLP | TF-IDF |
| Data Processing | Pandas, NumPy |
| Email Integration | Gmail API |
| Authentication | Google OAuth 2.0 |
| Data Storage | CSV |

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/kruthigr-gif/smart-mail.git
cd smart-mail
```

### 2. Install Dependencies

```bash
pip install -r requirements-gmail.txt
```

### 3. Configure Gmail API

Follow the instructions in `GMAIL_API_SETUP.md` to configure Google OAuth 2.0 and enable Gmail API access.

Use the minimum required Gmail permissions. Read-only access is the default; additional permission is required for optional labeling.

### 4. Run the Project

Start with the relevant collection script:

```bash
python 0_email_collector.py
```

For Gmail collection:

```bash
python 0a_gmail_collector.py
```

For manual email entry:

```bash
python 0b_manual_email_input.py
```

Continue with preprocessing and the model training and prediction workflow documented in the repository.

## Privacy and Security

- Gmail access uses Google OAuth 2.0.
- Email processing is performed locally.
- Gmail access is read-only by default.
- Gmail labeling is optional and requires additional permission and user confirmation.
- Email contents and OAuth credentials should not be committed to a public repository.

## Applications

- Prioritizing important professional emails.
- Identifying urgent communication.
- Organizing personal inboxes.
- Filtering unwanted emails.
- Supporting efficient email management.

## Future Enhancements

- Personalized email priority classification.
- Automatic email synchronization.
- Email thread and conversation analysis.
- Deep learning-based classification.
- Explainable predictions and confidence analysis.
- Interactive email management dashboard.
- Deadline and urgency detection.
- Adaptive learning from user feedback.

## Project Objective

The goal of MailMind is to reduce the time spent manually sorting emails by combining NLP, machine learning, and secure Gmail integration to make email prioritization more intelligent and efficient.
