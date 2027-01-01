# What is process?
A program is an application or command stored in your computer.
## A process: is what that program becomes when it is actually running.

for example:
1. Firefox is a prohram
2. When you open firefox, linux runs it as a process
3. When you execute Python3 scripty.py, Linux creates a process to run that script.
4. Linux can run many processes simultaneously. Each process has a unique process ID called PID.

### Our processes learning sequence
1. What is a process?, which is defined.
2. Process IDs: (PID) and Parent Process IDs (PPID).
3. Viewing processes using "PS"
4. Monitoring processes using "top"
5. Foreground and background processes
6. Monitoring processes with "job", "fg", and "bg".
7. Stopping processes with "KILL"
8. Practical Assignment

### Lesson 1.1: Process ID (PID)
Every running process has a unique identification number called PID, Linux uses this number to identify and manage individual processes.
for example, when we execute a command such as **sleep 300** Linux start a process that waits for 300 seconds.

### What is sleep 300?
Terminal will appear to stop for responding because the command is running in the foreground. to stop it before 300 seconds expire, we press
CTRL+C and it start responding again. And that simply teach us: foreground and Background process.

### What is foreground and background process?
1. Foreground process: A process running in the foreground occupies the terminal until it is finished or interrupted
2. Background process: A process running in the background allows you to use terminal while it runs.

### Identifying PID
Now were trying to identify a PID using **sleep 300** command, we were trying to use sleep the foreground terminal and use new terminal to
identify the process ID, but i didn't get how to open a new terminal and using new terminal for PID identification on time, so we use
**sleep 300 &**.
The & there at the end: it tells Linux to run sleep process in the background, allowing the terminal to accept new command.
And since i was able to get how to open new terminal, while one is running a foreground process, i will use two terminal going forward.

### There is what we called job number and PID
The difference between a job number and PID is: 
- Job number is assigned by the shell. it identifies the background job within that shell.
- While PID (Process ID) is assigned by Linux to the sleep shell. 
for example: [1] 1313 in my labex practical screenshot below.
[1]: is the job assigned by the shell. it identifies the background job within that shell.
1313: is the PID (Process ID) is assigned by Linux to the sleep shell.

**Screenshot image below for my practical demonstration:**
<img width="1366" height="768" alt="Screenshot (61)" src="https://github.com/user-attachments/assets/7c143454-9070-426c-80a1-e8d4aa9748c4" />
<img width="1366" height="768" alt="Screenshot (62)" src="https://github.com/user-attachments/assets/74110fd6-3874-4cc9-907c-160383e41565" />

The firsts screenshot image show  how i run **sleep 300** and i interrupted it with CTRL+C and it stopped.
The second screenshot image show how i run **sleep 300**, but couldn't get to open second terminal to identify the PID
The third **sleep 300 &** is where is started the process in the background and still continue to identify the process ID (PID) the number is:
[1] 1313 that use to explained JOB number and PID above. 
The rest i just verify the PID number using **PS -P**, Stop the process using **KILL** and verify if it as stopped. Next is PPID.

### What is PPID?
