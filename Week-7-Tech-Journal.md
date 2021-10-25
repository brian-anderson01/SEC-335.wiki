# Exploiting Pippin

### Discovering the host and the services

* To start off I didn't know the IP address of the pippin machine
* To find it I ran an nmap on the subnet, `nmap 10.0.5.0/24 -F`
* Once I had a list of live hosts I ran a nslookup on them and after a couple of tries, I found pippin.
* With the IP address I now ran a scan with version detection on with `nmap 10.0.5.25 -sV`
* The server was running a web server, FTP server and had ssh open

### Gaining access to the system

* Upon connecting to the FTP server, the anonymous login was available, meaning I could log in and access the FTP server and the files.
* Due to poor configuration this user was available and able to upload files. The FTP also pointed to the folder containing the webserver files.
* Since I had access to the webserver directory I could upload a PHP file to allow for remote command execution through the website. The code can be found in the PHP file at: `/usr/share/webshells/php/simple-backdoor.php`
* Files can be uploaded via FTP by running `put filename` while connected to the server
* With command execution on the server, I was able to dump the /etc/passwd file to see the names of the users on the server.
* Now with a list of usernames I now just need a password to try to get ssh access to the server.
* Another quirk of the FTP server pointing to the webserver directory is we have access to localsettings.php which can contain the credentials of the SQL database in cleartext.
* I was able to download the file using `get localsettings.php` and then looked through it on my local machine
* The file did end up containing the username and password for the root user of the SQL server
* With this password I went ahead and tried to ssh in with the usernames I found before to see if they were the same as the database user.
* I turns they were and I now had access to the server via ssh. The next step is gaining root access.

### Exploring the database

* With access to the database, I figured it isn't a bad idea to look around in there to see if there is some credentials or other useful information.
* To access the database first run `mysql -u root -p` after -u insert the username, whatever that may be, in this instance it was root.
* After logging in we can see the available databases by typing running `show databases;`
* Now select a database you want to look into by running `use databasename;`
* Now run `show tables;` to show all of the tables inside of that database
* To see all of the information in the table run `select * from tablename;`
* Now if you want to narrow down the list to one of the elements inside of the table you can run the following:
* `select name, name_password from tablename`
* I managed to find the hashed password of the admin account in the database of Pippin, now it needed to be cracked.

### Cracking the password and gaining root access
* I used hashcat to crack the password hash that was found on the database. Since the password hash was not like a typical hash I had to edit the hash a bit and use a certain method on hashcat.
* The hash had to have the fist section taken off, before the sha512, as well as the 64 prior to the hash. Now it can be ingested by hashcat.
* With the help of [this](https://forum.hashkiller.io/index.php?threads/25-reward-need-help-in-formatting-modifying-mediawiki-pbkdf2-sha512-hashes.32787/) forum I was able to set up hashcat so it would accept the hash and crack it.
* For a wordlist, I opted to not run through the entire rockyou list as that would have taken far too long. Instead I edited the list to only include passwords that started with a lower case 'p' as I already knew the password started with that from the lab. To do that I ran the following command:
  * `cat rockyou.txt | sed '/^[p]/!D' > rocknew.txt`
* In the end I used the following command: `hashcat -m 12100 -a 0 -o crackedpass passhash rockyouedited.txt`
  * After about 45 minutes the hashcat finished and successfully got the password.
* With the admin password handy, I tried sshing into the server as root and was successful due to the sysadmins negligence and multiple uses of the same password.

### Reflection
* Pippin's system administrator made some crucial mistakes with this system. Such as using the same password for multiple accounts, weak passwords, leaving the anonymous account login available to the FTP server, leaving the localsettings.php file in the default location with no access controls or encryption.

* To remediate the vulnerabilities I would disable the anonymous FTP login, change the user passwords so they are different, move the localsetting.php and perhaps make it only accessible to root (not sure if that would break anything), and change the FTP directory so it isn't pointing right into the webserver's working directory.