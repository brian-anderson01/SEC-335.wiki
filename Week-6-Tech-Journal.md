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
    * `$y$` is yescrypt
* Following the second dollar sign for the hash algorithm comes the password salt. At the end of the password salt will be another dollar sign
* After the dollar sign at the end of the salt comes the actual hashed password. This goes until the colon, which is the end for the password and the salt.
* After the password, we get into some general information, these are all separated by colons and are listed in order below
  * Days since last password change
  * The minimum number of days required between password changes
  * The maximum number of days the password is valid
  * The number of days before password is to expire that user is warned
  * The number of days after password expires that account is disabled
  * Number of days since the account expired and the login no longer works

## Using John the Ripper to crack password hashes

* The first thing that needs to be done before actually launching John the Ripper and cracking passwords is using unshadow.
  * Unshadow combines the passwd file and shadow file to make a file for John the Ripper to use.
  * We can run this by executing `unshadow passwdcopy.txt shadowcopy.txt > unshadowed.txt`
    * The passed and shadow files can easily be copied by using cat as I did above and copying the output into a new text file.
* Now that the passwd and shadow files have been combined we can use John the Ripper to try to crack some of the passwords. You may want to remove some of the users from the list as having a lot of them could end up taking a very long time.
  * To run John the Ripper with the default settings and word list simply execute `john unshadowed.txt`
  * If you would like to specify a word list you can execute `john --wordlist=/usr/share/wordlists/rockyou.txt  unshadowed.txt`
  * While john runs it will output any user's that have been cracked, it will list both the username and the password. 
  * The cracked passwords can be viewed afterward by executing `john unshadowed.txt --show`
## Using hashcat to crack password hashes
* To use hashcat we need to specify the hash type, the attack mode, output file and the input file
* `hashcat -m 1720 -a 0 -o catcracked.txt unshadowed.txt`
  * `-m` is used to specify the hash type
  * `-a` is used to specify the attack mode
  * `-o` specifies the output file
  * after these the input file is added
* To specify a wordlist we can just add it after the input file similar to below 
  * `hashcat -m 1720 -a 0 -o catcracked.txt unshadowed.txt /usr/share/wordlists/rockyou.txt`
* The many hash type options, as well as the attack modes, and other flags can be found [here](https://hashcat.net/wiki/doku.php?id=hashcat).

# Reflection

The only challenge I really had with the lab was getting Donna's password because it was far down on the rock you list. I ended up using grep and trying passwords that contained donna. This yielded results and got me the password quite quickly. Using smaller more targeted wordlists is certainly not a bad idea especially if you don't want to wait hours or days for results.

This lab has made me realize how important it is to use strong passwords. Even though the passwords were salted I was able to crack 3 passwords in a relatively short amount of time. With a good wordlist and a GPU cluster, I would imagine cracking even decent passwords would be doable with time. This is just another reason why using multiple passwords is important too. If one password gets cracked and you use it for a bunch of services then all of those accounts could be compromised.