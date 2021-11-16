# Metasploit
* A Metasploit module can be searched for within the Metasploit console by running the following
  * `search cve:2018-12613` (This will search by cve, which is useful for finding the exploit if you already know the cve)
* After you search and find a module you want to use run the following:
  * `use /exploit/name/from/search`
* To see the options for the exploit run `options`
* Then, use `set option setting` to change the options
* Specify the target using `set rhost xxx.xxx.xxx.xxx`
* Run `show payloads` to see the payload options
* To apply a payload run `set payload #` the number should be one from the show payloads command
* Once you have your payload and options set run `exploit`
* If the conection is sucessful you can run `background` to keep the session open in the background
* To view the background sessions run `sessions -i` this will show all active sessions and the connection information
* To interact with an open session run `sessions -i #` the number should be the id number of the session you want to start
* Once interacting with it, if a shell is supported run `shell` and you should have a shell on the target
