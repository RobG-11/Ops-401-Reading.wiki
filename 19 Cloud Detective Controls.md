### **Ops 401 Reading 19 - Cloud Detective Controls**

### **Reading**

#### [What is Amazon GuardDuty?](https://docs.aws.amazon.com/guardduty/latest/ug/what-is-guardduty.html)

### **Video**

#### [Threat Detection on AWS: An Introduction to Amazon GuardDuty](https://www.youtube.com/watch?v=czsuZXQvD8E)

#### **Why topic matters**

- AWS GuardDuty is a powerful tool that can provide real time monitoring and alerts

#### **Reading Notes**

- **What are some of the IoCs that GuardDuty can detect?**
    - Malicious IP addresses an domains
    - Signature based detection, deviation from baseline
    - Can identify escalation of privileges, exposed creds, unusual login events

- **What are some of the data sources which GuardDuty can use?**
    - AWS CloudTrail, VPC flow logs, DNS logs, Audit logs, S3 logs, Lambda logs

- **How does GuardDuty use access behavior to spot potential malicious activity?**
    - Compares access behavior with an establiished baseline and notifies upon deviation

#### **Things I want to know more about**

- How is Amazon GuardDuty kept secure, as this is a central location for logs which could be valuable to an attacker