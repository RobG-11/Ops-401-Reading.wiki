### **Ops 401 Reading 02 - Cloud Security Principles and Frameworks**

### **Reading**

#### [Compute Abstractions on AWS: A Visual Story](https://aws.amazon.com/blogs/architecture/compute-abstractions-on-aws-a-visual-story/)
#### [13 Compliance Frameworks For Cloud-Based Organizations](https://www.horangi.com/blog/13-compliance-frameworks-for-cloud-based-organizations)
#### [Welcome to the Cloud Security Alliance](https://cloudsecurityalliance.org/)
#### [Cloud Controls Matrix (CCM)](https://cloudsecurityalliance.org/research/cloud-controls-matrix/)
#### [CSA Security Guidance for Critical Areas of Focus in Cloud Computing](https://cloudsecurityalliance.org/research/guidance/)

#### **Why topic matters**

- Everything is moving to the cloud. Being unprepared to implement cloud security would be a big mistake moving into the cybersecurity profession.

#### **Reading Notes - Compute Abstractions on AWS: A Visual Story**

- **Explain the levels of abstraction in AWS to someone without a technical background.** - Sports complex
    - **Bare Metal** - This is the overall venue (complex) where multiple sporting events can take place
    - **Virtual Machines or Instances** - These are the different fields the venue provides where multiple games can be played
    - **Containers** - These are the games played, along with particular rules and necessary supporting equipment
    - **Functions** - These are individuals player playing the game who needs no additional help or equipment to participate
    
- **What are the control plane and data plane responsible for in container abstraction?**
    - **Control Plane** - Container orchestration layer, responsible for creating, removing, and modifying containers through APIs
    - **Data Plane** - Provides communication between containers using CPU, Memory, Network, and Storage

- **Where does AWS Lambda fall in the layers of abstraction and what makes it so special?**
    - AWS Lambda enables AWS users to run a single function
    - What makes AWS Lambda special is the lack of need for infrastructure to access and implement the function (no OS necessary).

#### **Things I want to know more about**

- What are the most recent known exploits for Amazon AWS?