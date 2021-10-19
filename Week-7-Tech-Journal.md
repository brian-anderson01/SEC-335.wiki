# Exploiting Pippin

### Discovering the host and the services

* To start off I didn't know the IP address of the pippin machine
* To find it I ran an namp on the subnet, `nmap 10.0.5.0/24 -F`
* Once I had a list of live hosts I ran a nslookup on them and after a couple of tries, I found pippin.
* With the IP address I now ran a scan with version detection on with `nmap 10.0.5.25 -sV`
* The server was running a web server, FTP server and had ssh open

### Gaining access to the system

* Upon connecting to the FTP server, the anonymous login was available, meaning I could log in and access the FTP server and the files.
* Due to poor configuration this user was available and able to upload files. The FTP also pointed to the folder containing the webserver files.
* Since I had access to the webserver directory I could upload a PHP file to allow for remote command execution through the website. Below is a screenshot of the code that allows for the remote execution this file can be found on kali at `/usr/share/webshells/php/simple-backdoor.php`
SCREENSHOT HERE
* Files can be uploaded via FTP by running `put filename` while connected to the server
* With command execution on the server, I was able to dump the /etc/passwd file to see the names of the users on the server.
* Now with a list of usernames I now just need a password to try to get ssh access to the server.
* Another quirk of the FTP server pointing to the webserver directory is we have access to localsettings.php which can contain the credentials of the SQL database in cleartext.
* I was able to download the file using `get localsettings.php` and then looked through it on my local machine
* The file did end up containing the username and password for the root user of the SQL server
* With this password I went ahead and tried to ssh in with the usernames I found before to see if they were the same as the database user.
* I turns they were and I now had access to the server via ssh. The next step is gaining root access.

### Gaining root access on the server

