# Password Cracking

## How to get password hashes

* Password hashes can be found within /etc/shadow. To read this file the user must have root privileges
* The file can be easily viewed using `sudo cat /etc/shadow`
  * This will display all users and their hashed passwords along with the password salt
* Not all users have password hashes as some users cannot be signed into and are used for services.
* Lines in /etc/shadow that don't contain a hashed password can be ignored.
* An easy way to filter /etc/shadow by accounts with passwords is running `sudo cat /etc/shadow | grep -E '\$'`
  * This will only print accounts with a hashed password by searching for a dollar sign

## Understanding the format of /etc/shadow

* The first thing to know about /etc/shadow is that the major parts are separated by colons.
  * Colons separate the username from the salt and password, then the last password change, and so on.
* Using the example below we can pick apart this line from /etc/shadow
![](https://www.cyberciti.biz/faqs/uploaded_images/shadow-file-718705.png)
* The line begins with the first element, being the username
* The second element is the has algorithm, salt, and password hash.
* In between the first and second colons there is some important information.
  * First we see `$1$` this represents the hash algorithm. This placeholder for the algorithm is always between these first two dollar signs.
    * `$1$` is MD5
    * `$2a` and `$2y$` are blowfish
    * `$5$` is SHA-265
    * `$6$` is SHA-512

https://www.cyberciti.biz/faq/understanding-etcshadow-file/