### **Ops 401 Reading 28 - Log Clearing**

### **Reading**

#### [Ethical hacking: Log tampering 101](https://resources.infosecinstitute.com/topic/ethical-hacking-log-tampering-101/)

#### **Why topic matters**

- Log clearing is an essential element of and APT attack

#### **Reading Notes**

- **Explain some specifics of why a hacker might want to clear log files to a family member. Do not use the example from the article**
    - Covering your tracks is essential particularly for APTs as they want to maintain persistence
    - If analysts discover an attackers presence its easier for them to trace the peristence method used

- **What are three methods by which you can clear logs in a Windows system?**
    - clearlogs.exe, meterpreter (clearev), Windows Event Viewer

- **What are the four steps in the process of covering your tracks?**
    - **Disable auditing** - turn off logging (Auditpol), no further entries
    - **Clearing logs** - clearing attacker related entries (clearlogs.exe, meterpreter)
    - **Modifying logs** - text editor to modify
    - **Erasing command history** - delete command line (~/.bash_history) history
    
#### **Things I want to know more about**

- Are there any open source log clearing tools that will specifically clear all logs with a specific IP?
