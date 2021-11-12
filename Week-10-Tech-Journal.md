# Linux File Permission Vulnerabilities
* File permission errors could be an easy way to further exploit a system
* The commands `ls -l` and `ls -la` can be useful for viewing files and their permission
* Users can also see the numerical value of permissions using the command `stat`
* The numbers for permissions correspond to the following: 
  * 4 = r (read) 2 = w (write) 1 = x (execute)
* A world writable file can be a major security threat, depending on the file
* If a file is world writable it means anyone can write to it.
* To find world writable files on a system run the following command:
  * `find / -perm -u=s -type f 2>/dev/null`
* Another permission vulnerability that can be taken advantage of is a suid program
* With a suid program, you can run commands as a different user, perhaps even the root user
* To find all suid files on the system run the command below
  * `find / -perm -0002 -type f -print 2>/dev/null`
* With these two commands, some useful information can be gathered from a system that could help when exploiting a system