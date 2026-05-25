# wazuh-homelab-bruteforceattack
Wazuh SIEM homelab project - brute force detection


This guide documents how to simulate and detect a brute force login attack using Wazuh in a homelab environment. You can include this in your GitHub repository to demonstrate SIEM capabilities.

📦 Overview

This lab demonstrates:

- Simulating failed login attempts
- Detecting brute force activity in Wazuh
- Viewing alerts and filtering events


🧱 Environment

- Wazuh Server (Ubuntu VM)
- Wazuh Agent (Windows laptop)
- Network: Local (private IP)


🚀 Step 1: Ensure Agent is Connected

In Wazuh Dashboard:

- Go to Agents
Confirm your endpoint shows-- Status: Active


🔁 Step 2: Simulate a Brute Force Attack

On Windows Agent Machine: 

- Open PowerShell as Administrator and type in the following command: runas /user:fakeuser cmd
  
- Enter a random password (password input will be hidden)

- Press Enter

- Repeat this 5–10 times

- This simulates repeated failed login attempts.


📊 Step 3: View Alerts in Wazuh

- In Wazuh Dashboard:

Go to:
Security Events

- Click on Events

- Review the recent login attempts in the Security Alerts section

- To easily find a failed login attempt event:

Use this rule id when filtering events - 60122

- You can filter by clicking the rule id column or by searching the rule id itself


🔍 Step 4: Identify Brute Force Behavior

Look for:

-Multiple failed login attempts
-Same username repeatedly targeted
-Close timestamps between attempts

Example alert:

- Rule: Failed login attempt

- Level: 5

- Event ID: 4625


⚙️ Step 5: Improve Visibility (Optional)

Filter higher severity events:

- rule.level >= 5

Filter by rule id:

- rule.id - 60122


✅ Step 6: Confirm Detection Pipeline

Validation of SIEM Workflow:

- User action (failed login)
- Windows logs event
- Wazuh agent collects logs
- Wazuh manager processes rules
- Dashboard displays alerts
  

🧠 Key Learning Points

- Brute force attacks create noisy repeated failures
- Wazuh detects patterns using rules
- Event filtering is critical for analysis
- How to determine what User was being attacked
- How to group Brute force in different Mitre ATT&CK techniques and tactics


🚀 Future Enhancements and expanded homelabs

- Add Linux SSH brute force simulation
- Configure alert notifications (email / Slack)
- Create dashboards for security events
- Add multiple agents for broader monitoring
  

📌 Notes

- Password input will not display in PowerShell (this is normal)
- Allow 10–30 seconds for logs to appear in Wazuh
-  Make sure server ip address is correct in the ossec config file as it needs to match your user station and Wazuh agent creation details


✅ This lab demonstrates real-world detection of brute force login attempts using Wazuh.

Below are screenshots of the lab:

Agent Status:

<img width="748" height="215" alt="Wazuh Agent Status" src="https://github.com/user-attachments/assets/20e07956-5a6a-4741-a134-82c3ac8a3736" />

Column View of User Event:

<img width="574" height="280" alt="User Event" src="https://github.com/user-attachments/assets/387969d4-7fbf-4399-b3b1-1aed6001ddd1" />

Table View of User Event:

<img width="813" height="218" alt="User Event Detailed" src="https://github.com/user-attachments/assets/ec2f6ad5-7282-4517-a3bd-be2f6f0d62f0" />

Detailed View of Logon Fail Attempts: 

<img width="938" height="253" alt="Logon Fail Attempts" src="https://github.com/user-attachments/assets/74658931-2daa-4513-a11e-df6383a538aa" />

Event Filtering:

<img width="764" height="101" alt="Events detailed" src="https://github.com/user-attachments/assets/ff10d99e-8fd7-4436-b0bb-d96f45698e9b" />
