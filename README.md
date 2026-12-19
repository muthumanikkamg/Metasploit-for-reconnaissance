# EX 5: METASPLOIT FOR RECONNAISSANCE
## Metasploit
Metasploit for reconnaissance in pentesting


## AIM:

To get introduced to Metasploit Framework and to  perform reconnaissance  in pentesting .

## DESIGN STEPS:

### Step 1:

Install kali linux either in partition or virtual box or in live mode

### Step 2:

Investigate on the various categories of tools as follows:

### Step 3:

Open terminal and try execute some kali linux commands

### EXECUTION STEPS AND ITS OUTPUT:
### Step 1: Identify the Attacker’s IP Address
Determine the IP address of the attacker's system.



<img width="700" height="420" alt="image" src="https://github.com/user-attachments/assets/21dcfb99-38fa-4ed4-a823-bacbb22d44fb" />




### Step 2: Launch the Metasploit Console
Invoke the msfconsole.

<img width="700" height="420" alt="image" src="https://github.com/user-attachments/assets/7ff76fab-8330-4dad-b448-a7e0410269a8" />





To view available commands, enter "?".

<img width="700" height="420" alt="image" src="https://github.com/user-attachments/assets/15b8485c-4b1f-4af8-b03d-06a36900e824" />


### Step 3: Generate Payload Using msfvenom
Execute the following command to generate a Windows Meterpreter reverse shell payload.

<img width="700" height="420" alt="image" src="https://github.com/user-attachments/assets/98d97928-fe99-44f9-9f2a-944b5acf8aa5" />



### Step 4: Set Up an HTTP Server
Once the payload file is created, navigate to the home directory. Right-click and select "Open Terminal Here."
<img width="745" height="440" alt="image" src="https://github.com/user-attachments/assets/69cdbe9f-9ff4-47b2-8199-3cba7980f567" />


Run the Python command to establish an HTTP server for file distribution.

<img width="700" height="420" alt="image" src="https://github.com/user-attachments/assets/9b317def-ac94-4247-925f-52827f5e03fa" />



### Step 5: Distribute the Payload
Share the .exe file with the target system via any medium or the HTTP server.
Once the victim downloads and executes the file, the exploit is triggered.

#### VICTIM DEVICE:

<img width="745" height="440" alt="image" src="https://github.com/user-attachments/assets/eccec24e-548a-4ca8-9e7e-fab55ed54a5c" />

<img width="745" height="540" alt="image" src="https://github.com/user-attachments/assets/ca941aab-915a-4d40-86a6-3d9880a409c9" />




### Step 6: Establish a Connection
On Kali Linux, reopen the terminal and invoke msfconsole.
Follow the necessary steps to establish a connection with the victim’s device.

<img width="700" height="420" alt="image" src="https://github.com/user-attachments/assets/6e2f3dfe-24a2-4e6b-b61e-b836a05cfef5" />


Once exploited, a session is created, allowing remote access without the victim’s awareness.

### Step 7: Execute Commands on the Victim’s Device
Use the help command to list available operations.

<img width="700" height="420" alt="image" src="https://github.com/user-attachments/assets/47e6f943-0873-4e6a-acb2-ae1dd1ac0f48" />


### Step 8: Terminate the Connection
For example, the screenshot command captures the victim’s screen and saves it in the attacker's home directory.


<img width="700" height="420" alt="image" src="https://github.com/user-attachments/assets/8c374514-5571-422f-9a5c-e0c9ebb98e8d" />



### Step 9: Terminate the connection

After completing intended operations, close the session securely.

<img width="745" height="440" alt="image" src="https://github.com/user-attachments/assets/e24c3f54-6719-4cc8-953a-a02af07f95f4" />


## RESULT:
The Metasploit framework for reconnaissance is  examined successfully.
