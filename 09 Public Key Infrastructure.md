### **Ops 401 Reading 09 - Public Key Infrastructure (PKI)**

### **Reading**

#### [WWhat is PKI (Public Key Infrastructure)?](https://www.ssh.com/academy/pki)

### **Video**

#### [PKI Components](https://www.youtube.com/watch?v=3yuad7_bszE)

#### **Why topic matters**

- PKI is necessary to authenticate users and devices.

#### **Reading Notes**

- **Name the three main components which make up PKI.**
    - **Public Key** - made available to anyone
    - **Private Key** - must be secured, used for verification
    - **Certificate Authority** - trusted party who signs document associating key with device
    
- **How would you explain, to a non-technical friend, the role PKI plays in protecting traffic between your browser and a web server.**
    - Most well known use of PKI is with SSL/TLS certificates used when accessing the internet
    - When you browse to an HTTPS website these certificates are used to confirm a secure connection is made

- **What is the main weakness of the PKI architecture?**
    - Any Certificate Authority (CA) can sign a certifcate for a user or device
    - Hostile governments can order CAs to comply with requests
    - Fraudulent certificates can be created

#### **Things I want to know more about**

- What are some of the most significant vulnerabilities with certificates and PKI?