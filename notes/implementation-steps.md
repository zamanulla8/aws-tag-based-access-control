# Implementation Steps – AWS Tag-Based Access Control

Follow these steps to implement and test the tag-based access model in AWS.

---

### Step 1: Create IAM Users
- Go to **IAM > Users > Add User**
- Example users: `user_hr`, `user_it`
- Assign Console or Programmatic access

---

### Step 2: Tag the Users
- For each user, go to **Tags** and add:
  - Key: `Department`
  - Value: `HR` (for HR user) or `IT` (for IT user)

---

### Step 3: Create S3 Buckets
- Create S3 buckets such as:
  - `company-hr-data`
  - `company-it-data`
- Under the **Tags** section, add:
  - Key: `Department`
  - Value: same as the user’s department (e.g., `HR`, `IT`)

---

### Step 4: Attach the IAM Policy
- Go to **IAM > Policies > Create Policy**
- Choose **JSON** tab and paste contents from `TagBasedAccessPolicy.json`
- Save as `TagBasedAccessPolicy`
- Attach this policy to both users

---

### Step 5: Testing
- Log in as `user_hr` and try to access `company-hr-data`
  - ✅ Should succeed
- Try accessing `company-it-data`
  - ❌ Should fail (tag mismatch)

---

### Step 6: Optional – Verify via AWS CLI
```bash
aws s3 ls
aws s3 ls s3://company-hr-data
aws s3 ls s3://company-it-data
```

---

### 🎯 Outcome
You’ve implemented a scalable, tag-based IAM permission model to control access dynamically by department.
