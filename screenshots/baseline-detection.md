Simulated SSH brute-force attack from `lab-attacker`: 6 failed logins against `eng-jane`, then 4 against other usernames, all refused (baseline before hardening).
<img width="956" height="507" alt="image" src="https://github.com/user-attachments/assets/28a42bc9-8762-407d-b713-002c921b2f3e" />

The auth log as seen by sec-james. Six failed password attempts for eng-jane, then four more for admin, test, oracle and backup, all from the attacker at 192.168.56.102. admin, test and oracle are marked invalid user because those accounts don't exist.
<img width="959" height="503" alt="image" src="https://github.com/user-attachments/assets/4366a000-88b6-4972-852b-3b524d385768" />

