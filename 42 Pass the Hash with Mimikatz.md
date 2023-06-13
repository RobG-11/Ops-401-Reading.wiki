### **Ops 401 Reading 42 - Pass the Hash with Mimikatz**

### **Reading**

#### [What is Mimikatz? The Beginner's Guide](https://www.varonis.com/blog/what-is-mimikatz)

#### **Why topic matters**

- Mimikatz is a very commonly used tool attackers use to infiltrate networks.

#### **Reading Notes**

- **Name six cred-gathering techniques Mimikatz is able to perform and explain how two work**
    - **Pass-the-hash** - pass an NTLM hash rather than a password to gain access
    - **Pass-the-ticket** - pass a kerberos ticket to gain access
    - **Overpass-the-hash (pass-the-key)** - pass a unique key from a DC to obtain access
    - **Kerberoast golden tickets** - pass a KRBTGT (golden ticket) to obtain non-expiring DC admin creds
    - **Kerberoast silver tickets** - pass a Ticket Granting Ticket (TGT) to access service accounts
    - **Pass-the-cache** - pass saved and encrypted login data to gain access

- **What are four ways we can defend against Mimikatz attacks. Explain how two mitigations.**
    - **Restrict admin privileges** - least privilege concept
    - **Disable password-caching** - cache zero recent passwords
    - **Turn off debug privileges** - windows default in on, needs to be turned off
    - **Configure additional local security authority (LSA) protection** - upgrade to Win 10 if possible

#### **Things I want to know more about**

- What are some of the more complex attacks conducted with mimikatz?