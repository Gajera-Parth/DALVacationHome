# DALVacationHome

#### DALVacationHome is a serverless, multi-cloud vacation home booking platform developed using AWS and GCP. The system supports guests, registered customers, and property agents, providing secure authentication, virtual assistance, booking workflows, messaging, notifications, and data analytics. The application follows an event-driven serverless architecture and was developed as part of the CSCI 5410 — Serverless Data Processing course at Dalhousie University.

## Features

### Multi-Factor Authentication

* Implemented using AWS Cognito, AWS Lambda, and DynamoDB

* Three-step authentication process:

    1. Username and password

    2. Security question and answer

    3. Caesar cipher verification

* User information stored in DynamoDB

### Virtual Assistant

* Built using AWS Lex, AWS Lambda, and DynamoDB

* Provides guided navigation for users

* Retrieves room and booking details using booking reference codes

* Forwards customer concerns to property agents

### Customer–Agent Messaging

* Implemented using GCP Pub/Sub and Cloud Functions

* Forwards customer inquiries to available property agents

* Logs conversations into Firestore or DynamoDB

### Notification Service

* Developed using AWS SNS and AWS SQS

* Sends email notifications for:

    * Registration

    * Login

    * Booking confirmation

    * Booking failure

* Booking approval workflow triggered through SQS + Lambda

### Feedback and Analytics

* Sentiment analysis using Google Natural Language API

* Feedback stored in DynamoDB

* Dashboards for property agents created using Looker Studio

### Frontend Application

* Developed using React

* Deployed on GCP Cloud Run

* Interfaces with serverless backend services across AWS and GCP

---

### Technology Stack
#### AWS

* Cognito

* Lambda

* DynamoDB

* SNS

* SQS

* Lex

#### GCP

* Pub/Sub

* Cloud Functions

* Firestore

* Cloud Run

* Natural Language API

#### Frontend

* React

* Deployment on Cloud Run

---

### Project Background

#### This project was developed as part of the CSCI 5410 — Serverless Data Processing course. The objective was to build a fully functional cloud-based data processing system using a combination of AWS and GCP services, following a modular constraint-based architecture.

### Authors and Acknowledgment

#### Developed by Team 11 - CSCI 5410, Dalhousie University. Special thanks to the course instructors and TAs for project guidance.