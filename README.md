# 🚀 Simple Email Notification System (AWS S3 + Lambda + SNS)

## 📌 Project Overview
This project demonstrates how to automate email notifications using AWS services whenever new data is uploaded to an Amazon S3 bucket.

It uses an **event-driven architecture** that triggers an AWS Lambda function when a new file is uploaded, and the Lambda function sends an email notification using **Amazon SNS**.

---

## 🧠 Objective
To automatically notify users via email whenever a new file is added to the S3 bucket — reducing manual checks and improving automation.

---

## 🏗️ Architecture
1. **Amazon S3** – Stores uploaded files.  
2. **AWS Lambda** – Triggered by S3 event to process notifications.  
3. **Amazon SNS** – Sends email notifications to subscribed users.  

**Workflow:**

Linkedin Link: https://www.linkedin.com/posts/md-faizan-bb9998234_aws-cloudcomputing-lambda-activity-7385482948495540224-tGMO?utm_source=share&utm_medium=member_desktop&rcm=ACoAADqFwb0B3mY-3tfXzS8MUobP_65azcolSNo