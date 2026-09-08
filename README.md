# Terraform AWS Infrastructure Project

This project provisions a scalable AWS infrastructure using Terraform.

---

## 🚀 What I Built

- S3 bucket for static website hosting  
- CloudFront distribution for global content delivery  
- Origin Access Identity (OAI) for secure S3 access  
- Remote backend using S3  
- DynamoDB table for state locking  

---

## 🧠 Architecture Overview

<img width="874" height="765" alt="Next js Architectural Diagram" src="https://github.com/user-attachments/assets/00b6dfc3-87ae-48d7-9f4d-9fc46fbcfcfc" />


- CloudFront serves content globally  
- S3 stores static website files  
- OAI restricts direct public access to S3  
- Terraform backend stores state in S3 with DynamoDB locking  

---

## ⚙️ Technologies Used

- Terraform  
- AWS S3  
- AWS CloudFront  
- AWS DynamoDB  

---

## 📂 Project Structure

```
terraform-portfolio-project/
│
├── app/                    # Next.js application
│
├── terraform/              # Infrastructure as Code
│   ├── main.tf
│   ├── backend.tf
│
├── .gitignore
└── README.md
```

## 🛠️ How to Use

```bash
terraform init
terraform plan
terraform apply
terraform destroy

---

## 📌 Key Learning

- Infrastructure as Code using Terraform  
- Debugging AWS resource dependencies  
- Managing remote state with S3 and DynamoDB  
- Deploying secure static websites with CloudFront  

---

## 👤 Author

Yusuf Olamilekan Oyedele

