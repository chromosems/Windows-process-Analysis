# Windows-process-Analysis
## Objective
The objective of Windows Process Analysis is to understand, monitor, and evaluate how processes run on a Windows system so you can keep the system secure, stable, and performant
## Scanario
Simulate malware execution on controlled windows operating system
## Skills Learned
- Identifying and analyzing running processes and services
- Detecting malicious or suspicious processes (basic malware analysis)
- Understanding DLL loading and dependencies
### Tools used
- tasklist
- netsat
- encode base64
- query process
## Steps
Tasklist = Lists running processes, PIDs, memory usage
- <img width="320" height="470" alt="image" src="https://github.com/user-attachments/assets/3bb0f775-75b6-4ec3-bbdd-bcabcf8ae062" />
- <img width="325" height="88" alt="image" src="https://github.com/user-attachments/assets/7cf345f7-f4e6-4e8c-bf76-1db7b6ed272f" />
analyzing DLL for venom.exe
- <img width="330" height="68" alt="image" src="https://github.com/user-attachments/assets/10fd106f-b1a1-4aef-890c-c30d59e9e867" />
Query process = generate a remote shell connection in Powershell(base64)
- <img width="850" height="107" alt="image" src="https://github.com/user-attachments/assets/a4d96913-b3c1-4439-b452-14fb46f0c4d6" />
-  <img width="469" height="481" alt="image" src="https://github.com/user-attachments/assets/1e592b73-ac44-4a06-9542-4b1d071efbd4" />
Back on the windows machines running netstat to analyse connections  and - anob for PID and notice the query shell has PID 5600
- <img width="378" height="605" alt="image" src="https://github.com/user-attachments/assets/ebed726c-6245-446d-b48d-ab88472d5d52" />
Process 5600 is a PowerShell process that was launched with a Base64-encoded command using -e (-EncodedCommand).
- <img width="853" height="76" alt="image" src="https://github.com/user-attachments/assets/16e54542-22cc-4232-90e4-6f1d4130a1d0" />
for analysis you can copy the string and paste it to power chef, pipe it to base64 to decode as follows, 
- <img width="853" height="60" alt="image" src="https://github.com/user-attachments/assets/51cfe8de-6fbe-48eb-9a45-bd4d8e4814d1" />




