 Linux Basics Assignment
 SECTION 1 – Commands, Purpose & Example
1. pwd
Purpose: Displays current working directory
Example:
pwd
2. ls
Purpose: Lists files and directories
Example:
ls -l
3. cd
Purpose: Changes directory
Example:
cd Documents
4. mkdir
Purpose: Creates a new directory
Example:
mkdir test-folder
5. rm -rf
Purpose: Deletes files/directories recursively and forcefully
Example:
rm -rf folder-name
6. ps -ef
Purpose: Displays all running processes
Example:
ps -ef
7. top
Purpose: Shows real-time system processes
Example:
top
8. df -h
Purpose: Shows disk space usage in human-readable format
Example:
df -h
9. history
Purpose: Displays previously executed commands
Example:
history
10. uptime
Purpose: Shows system running time and load
Example:
uptime
 SECTION 2 – Commands for Tasks
Create directory:
mkdir project-files
Navigate into directory:
cd project-files
Create file using vi:
vi notes.txt
Display contents:
cat notes.txt
Copy file:
cp notes.txt backup.txt
First 100 lines:
head -n 100 logs.txt
Last 100 lines:
tail -n 100 logs.txt
Disk usage:
df -h
Running processes:
ps -ef
Delete file:
rm temp.txt
 SECTION 3 – Concept Questions
1. Difference between > and >>
> → Overwrites file
>> → Appends to file
2. Purpose of kill -9
Forcefully terminates a process immediately.
3. Difference between rm and rmdir
rm → Deletes files or non-empty directories
rmdir → Deletes only empty directories
4. netstat -tulpn
Displays:
Active network connections
Listening ports
Associated process IDs
5. Purpose of ping
Checks network connectivity between systems.
 SECTION 4 – Scenario Based
Current directory:
pwd
Create devops in home:
mkdir ~/devops
High CPU process:
top
Check connectivity:
ping google.com
Last 50 lines:
tail -n 50 application.log
