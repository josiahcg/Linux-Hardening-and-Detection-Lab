The alert script and my first proper run of it. It found 24 failed connections from the attacker, 192.168.56.102:
<img width="959" height="506" alt="Screenshot 2026-12-16 141708" src="https://github.com/user-attachments/assets/7a7e8979-8998-4c60-baf8-cc39c589c91b" />


Cron set to run the script every minute. The last line is the schedule:
<img width="959" height="505" alt="Screenshot 2026-12-16 142839" src="https://github.com/user-attachments/assets/a7398af4-58a3-47f7-a209-0f3e23fcb017" />



The alerts file. The first line is my manual run, then cron takes over and the count stays at 24. After I attacked again it goes up to 30:
<img width="370" height="260" alt="Screenshot 2026-12-16 144439" src="https://github.com/user-attachments/assets/79647a65-becf-4461-8e57-f0558da62a0d" />

