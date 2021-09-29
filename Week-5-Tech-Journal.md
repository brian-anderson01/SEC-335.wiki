## Password Guessing

### Using CEWL to crawl webpages and pick out words automatically

* Basic syntax
  * `cewl -w wordlist.txt 10.0.5.21/bios/ -d 1

* `-w` is used to write the results of the crawl to a file, in this instance wordlist.txt
* `-d` is used for depth. This represents how many links deep the crawl should go. In this instance, we wanted one so it would follow the links into each person's bio which was one link further down.
* There are other options to set minimum length and more. A list of these options can be found [here](tools.kali.org/password-attacks/cewl)

### Using rsmanglier to create potential passwords from a word list.

* Syntax I used for the lab:
  * `rsmangler --file inputfile.txt -o outfile.txt -x 12 -m 9 -l -e -i -p -u -a`
* Flag usage
  * **flags that don't have an argument disable a feature, as they are all on by default.**
  * `--file` specifies an input wordlist. ** This wordlist MUST have an additional empty line at the bottom or it will error.**
  * `-o` The file that is output with the mangled wordlist.
  * `-x` specifies the maximum length of a mangled word.
  * `-m` specifies the minimum length of a mangled word.
* The remaining flags can be found in the image below
