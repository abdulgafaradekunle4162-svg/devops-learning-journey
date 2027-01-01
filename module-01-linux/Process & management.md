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

###What is foreground and background process
1. Foreground process: A process running in the foreground occupies the terminal until it is finished or interrupted
2. Background process: A process running in the background allows you to use terminal while it runs.
