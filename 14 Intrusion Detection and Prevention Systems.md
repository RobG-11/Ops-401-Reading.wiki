### **Ops 401 Reading 14 - Intrusion Detection and Prevention Systems (IDS/IPS)**

### **Reading**

#### [The Pros & Cons of Intrusion Detection Systems](https://www.rapid7.com/blog/post/2017/01/11/the-pros-cons-of-intrusion-detection-systems/)

### **Video**

#### [Network Intrusion Detection and Prevention](https://www.youtube.com/watch?v=hEgWPWIuq_s)

#### **Why topic matters**

- As a SOC analyst we will be expected to have extensive knowledge and work often with IDS/IPS

#### **Reading Notes**

- **List 2 differences between firewalls and an IDS?**
    - Firewalls are primarily used to keep out malicious traffic while IDS detect and identify activity
    - IDS alert admins when malicious traffic is identified inside the network, firewalls focus on traffic accessing the network

- **Under what circumstances would you choose a network-based IDS over a host-based IDS?**
    - When you have data on host systems you need protected from modification

- **Name 3 major drawbacks of a NIDS?**
    - Can't prevent incidents, must be used in conjunction with Intrusion Preventions Systems (IPS)
    - Qualified personnel required, proper policies need to be in place to be effective
    - Can't process enrypted packets (adversary TTP)
    - Frequent false positives, IDS must be configured correctly to minimize
    
#### **Things I want to know more about**

- What are the most prevalent enterprise IDS/IPS?