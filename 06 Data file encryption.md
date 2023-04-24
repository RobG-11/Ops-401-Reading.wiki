### **Ops 401 Reading 06 - Data file encryption**

### **Reading**

#### [Applying The CIA Triad To Your Enterprise File Transfer](https://www.jscape.com/blog/implementing-the-cia-triad-when-transferring-files-through-the-internet)

#### [What Are MD5, SHA-1, and SHA-256 Hashes, and How Do I Check Them?](https://www.howtogeek.com/67241/htg-explains-what-are-md5-sha-1-hashes-and-how-do-i-check-them/)

#### **Why topic matters**

- Encryption and hashing are the foundation of maintaining Confidentiality & Integrity.

#### **Reading Notes**

- **You have been made responsible for the company’s file server. How would you preserve the three elements of the CIA triad?**
    - **Confidentiality** - controlling access to data
        - Encryption of data at rest (OpenPGP, Veracrypt)
        - Encryption of data in transit (VPN, SSL, HTTPS, FTPS)
        - Multi-Factor Authentication (MFA)
    - **Integrity** - preventing data modification
        - **Hash Functions** - data is run through an alorigthm that produces a unique non-reversible value
        - **Digital Signatures** - evidence of source, identity, and status of electronic documents or communications
    - **Availability** - accessibility of data
        - **High Availability (HA) Cluster** - failover servers, redundant servers
    
- **Explain how hashing verifies data integrity using non-technical terms.**
    - Hashing takes data and creates a unique value through a process that cannot be reversed to determine the original data
    - When you scramble an egg the data is the egg before you crack it and put into the pan, scrambling the egg is applying a hashing algorithm
        - After it's cooked (hashed) you can't turn the scrambled egg back into a fresh egg

- **How is hashing and encryption different?**
    - Encryption is reversible, it has to be to complete a communications transaction
    - Hashing it irreversible, the original value prior to hashing cannot be determined by reverse-engineering the process

#### **Things I want to know more about**

- Utilizing the pass-the-hash technique to access accounts