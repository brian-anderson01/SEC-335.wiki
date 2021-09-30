# Password Guessing

## Using CEWL to crawl webpages and pick out words automatically

* Basic syntax
  * `cewl -w wordlist.txt 10.0.5.21/bios/ -d 1

* `-w` is used to write the results of the crawl to a file, in this instance wordlist.txt
* `-d` is used for depth. This represents how many links deep the crawl should go. In this instance, we wanted one so it would follow the links into each person's bio which was one link further down.
* There are other options to set minimum length and more. A list of these options can be found below.
![](https://i.imgur.com/bybeS4s.png)

## Using rsmangler to create potential passwords from a word list.

* Syntax I used for the lab:
  * `rsmangler --file inputfile.txt -o outfile.txt -x 12 -m 9 -l -e -i -p -u -a`
* Flag usage
  * **flags that don't have an argument disable a feature, as they are all on by default.**
  * `--file` specifies an input wordlist. 
    * **This wordlist MUST have an additional empty line at the bottom or it will error.** This list should also be no more than 10 lines long or else it could cause issues, between 5-8 is a reasonable amount.
  * `-o` The file that is output with the mangled wordlist.
  * `-x` specifies the maximum length of a mangled word.
  * `-m` specifies the minimum length of a mangled word.
* The remaining flags can be found in the image below

![](https://i.imgur.com/DCisRwR.png)

## Using Hydra to brute force with the mangled list

### Brute forcing webpage popup logins
* To brute force a webpage pop-up login we will use hydra and specify `http-get` as the target

* `hydra -f -l user.name -P mangled-list.txt 10.0.0.1 http-get`

* To brute force ssh account with the password list I ran

* `hydra -f -l user.name -P mangled-list.txt 10.0.0.1 -t 4 ssh `

* Flag Description
  * `-f` is used to stop the attack if the account is successfully breached. This is nice when attacking a single user, but unnecessary when running a list of users
  * `-l` specifies a single username
  * `-L` specifies a file containing a list of usernames
  * `-P` specifies a file containing a list of potential passwords
  * `-p` specifies a single password to use
  * `-t` the number of consecutive tasks running at once
* After these flags, I input the IP address I want to attack, and the service I am attacking. In this instance, we attacked http-get and ssh.
* The rest of the flags can be found [here](https://tools.kali.org/password-attacks/hydra) or in the screenshot below.
![](https://i.imgur.com/Q7kArj6.png)