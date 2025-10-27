# AWS Tag-Based Access Control in IAM

This project demonstrates how to design and implement **Tag-Based Access Control (TBAC)** in AWS Identity and Access Management (IAM) using S3 buckets and IAM user tags — without using Terraform or CloudFormation.

---

## 🧩 Project Overview

The goal of this setup is to ensure that **IAM users can only access S3 buckets** that belong to their department.  
Access is granted **only if the `Department` tag on the user matches the `Department` tag on the S3 bucket**.

---

## 🔒 Concept

Tag-based access uses **IAM condition keys** like `aws:ResourceTag` and `aws:PrincipalTag` to compare tags between users and resources.

Example condition:
```json
"Condition": {
  "StringEquals": {
    "aws:ResourceTag/Department": "${aws:PrincipalTag/Department}"
  }
}
```

---

## 🏗️ Architecture

1. **IAM Users**: Each user is tagged with a `Department` (e.g., `HR`, `Finance`, `IT`).
2. **S3 Buckets**: Each bucket is tagged with a matching `Department`.
3. **IAM Policy**: Allows access only when the user's tag and bucket tag match.
4. **Testing**: Try accessing buckets with different tags to verify restriction.

---

## 🚀 Usage Steps

1. Create IAM users (e.g., `user_hr`, `user_it`).
2. Add the tag `Department=HR` or `Department=IT` to each user.
3. Create S3 buckets (e.g., `company-hr-data`, `company-it-data`).
4. Add the same `Department` tag to each S3 bucket.
5. Attach `TagBasedAccessPolicy.json` to the IAM users.
6. Test access using the AWS CLI or Console.

---

## 🧪 Example Test

- User `user_hr` with tag `Department=HR` can access bucket `company-hr-data`.
- User `user_hr` **cannot** access bucket `company-it-data` (tag mismatch).

---

## 📂 Project Structure

```
aws-tag-based-access-control/
├── README.md
├── policies/
│   └── TagBasedAccessPolicy.json
└── notes/
    └── implementation-steps.md
```

---

## 🧠 Author

Created by Zaman Ulla — Demonstrating AWS IAM Tag-Based Access Control.
