### **Ops 401 Reading 16 - Cloud Identity and Access Management (IAM) with AWS**

### **Reading**

#### [Anatomy of a Cloud Breach: How 100 Million Credit Card Numbers Were Exposed](https://www.zscaler.com/resources/white-papers/capital-one-data-breach.pdf)

#### **Why topic matters**

- Its important as a cybersecurity professional to be aware of and fully understand significant breaches.

#### **Reading Notes**

- **What were the three commands used for the attack?**
    - Get Credentials - obtained creds and role necessary to access the AWS WAF
    - List Buckets - lists files and folders
    - Download Files - retrieves files and folders

- **What misconfiguration of AWS components allowed the attacker to access sensitive data?**
    - Misconfiguration in the Web Application Firewall (WAF) allowed the attacker to privilege escalate and use Server-Side Request Forgery (SRRF)
    - IAM role had unnecessary elevated permissions to access S3 buckets

- **What are two of the AWS Governance practices that could have prevented such attack?**
    - Review all paths and permissions to ensure least privilege concept is implemented
    - Use AWS security services to review events and automate security (CloudTrail, CloudWatch, lambda)

#### **Things I want to know more about**

- What are other recent significant breaches have taken place?