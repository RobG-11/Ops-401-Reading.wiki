### **Ops 401 Reading 13 - Reconstructing a Cloud Attack with Splunk**

### **Reading**

#### [What is a reverse proxy?](https://www.cloudflare.com/learning/cdn/glossary/reverse-proxy/)

#### [A Conversation about REST with my brother](https://gist.github.com/brookr/5977550)

#### [Operationalize Ransomware Detections Quickly and Easily with Splunk](https://www.splunk.com/en_us/blog/industries/operationalize-ransomware-detections-quickly-and-easily-with-splunk.html)

#### **Why topic matters**

- As a SOC analyst we will be expected to have extensive knowledge and work often with SIEMs like Splunk.

#### **Reading Notes - What is a reverse proxy?**

- **What are the benefits of a forward proxy?**
    - Ability to avoid regional or organizational browsing restrictions
    - Can block specfic users or all users from specific sites
    - Can protect online identity by anonymizing your IP address

- **Explain the differences between a forward and a reverse proxy?**
    - Forward proxy sits in front of clients in your organization and the web and can filter access to web sites
    - Reverse proxy sits in front of a web server filtering requests made to the web server by clients

- **Explain to your manager why your organization might benefit from implementing a reverse proxy?**
    - **Load balancing** - enables balanced distribution of client access to multiple servers
    - **Protection from attacks** - eliminates need for web server to provide IP address
    - **Global server load balancing (GSLB)** - server access is balanced and distributed globally
    - **Caching** - can cache content increasing overall performance
    - **SSL encryption** - can increase server efficiency by taking reponsibility for SSL/TLS communications
    
#### **Things I want to know more about**

- I'd like to learn more about building a reverse proxy