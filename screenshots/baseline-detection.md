Attacker VM trying wrong passwords on the server: six on eng-jane, then admin, test, oracle and backup. Every one was refused. This is my before-hardening test:
<img width="956" height="507" alt="image" src="https://github.com/user-attachments/assets/28a42bc9-8762-407d-b713-002c921b2f3e" />









The auth log as seen by sec-james. Six failed password attempts for eng-jane, then four more for admin, test, oracle and backup, all from the attacker at 192.168.56.102. admin, test and oracle are marked invalid user because those accounts don't exist:
<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/4366a000-88b6-4972-852b-3b524d385768" />







Ten failed logins in total as seen by sec-james, all from 192.168.56.102, and three invalid users. My first two tries at the username count had typos (a lowercase z in the range, then a missing space), so the working command is the last one.
<img width="959" height="506" alt="Screenshot 2026-12-11 124826" src="https://github.com/user-attachments/assets/1315702a-ef54-4cca-b8e9-7a8dbde142c5" />


