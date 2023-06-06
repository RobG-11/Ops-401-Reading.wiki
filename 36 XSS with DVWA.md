### **Ops 401 Reading 36 - XSS with w3af, DVWA**

### **Reading**

#### [Cross-site scripting](https://portswigger.net/web-security/cross-site-scripting)

#### **Why topic matters**

- XSS is one of the most common if not the most common cyber attack found today.

#### **Reading Notes**

- **Explain how a cross-site scripting attack works in non-technical terms**
    - It is an attack on an application or website where an attacker injects malicious code to execute actions within the victims browser.

- **What are the three types of XSS attacks?**
    - **Reflected XSS** - adversary code comes from HTTP request
    - **Stored XSS** - adversary code comes from wbesite database
    - **DOM-based XSS** - client-side code vulnerability

- **If an attacker successfully exploits a XSS vulnerability, what malicious actions would they be able to perform?**
    - Attackers can impersonate their victims, steal data, abuse privileges, capture creds, deface website, or additional inject malicous code.

- **What are some security controls that can be implemented to prevent XSS attacks?**
    - **Content Security Policy** - restricts resources and framing operations
    - **Filter input on arrival** - input validation!
    - **Encode data on output** - prevent active content interpretation
    - **Use appropriate response headers** - Content-Type and X-Content-Type-Options headers

#### **Things I want to know more about**

- Which of the three XSS attacks above are most common?