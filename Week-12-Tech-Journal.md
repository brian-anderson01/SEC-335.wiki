# Pivoting and port forwarding locally
* Using SSH from our host to another host we can pivot to yet another host through the first host. For the example I will pivot to nancurunir using cupcake
* To do this we use SSH to create a proxy or forwarded port
* run the following to do so:
  * `ssh -N -L 8003:10.0.5.32:22 samwise@10.0.5.23`
  * running this will create a port forward on port 8003 to connect to 10.0.5.32 through 10.0.5.23. SSH credentials are required to pivot
* Once that has been run and you logged into the SSH user, the window will hang, as the connection is open and ready
* Open another terminal window to SSH into the end target with the following command:
 * `ssh gandalf@127.0.0.1 -p 8003`
* This will ssh into the first IP address that was specified in the first command
* This should prompt you for a password then you will have ssh access to the system through the forwarded port.

# Pivoting and port forwarding with an AWS instance
* To start, launch an AWS instance and ensure you have SSH access to it
* For this lab we setup a FoxyProxy in firefox to prove connectivity
* To set this up, install the browser extension on firefox then click the icon for it and choose options
* Click add proxy and input the following information:
  * Add any name you would like
  * Set the proxy type to SOCKS5
  * The IP address should be 127.0.0.1
  * Finally, set the port to some high number port, I choose 8008
  * Save the proxy
* Now toggle the proxy on by clicking the icon again and clicking on the name you set for the proxy
* Finally, SSH into the EC2 instance and set the port after the `-D` flag to the number set in the foxy proxy
  * `ssh -D 8008 -i lab12-1-ssh.pem ubuntu@ec2-34-227-172-0.compute-1.amazonaws.com`
* You should now be sshed in and the proxy should be active. To check the proxy connection in firefox, navigate to `http://api.ipify.org/`
* The IP address on the page should match the public IP of the EC2 instance if everything is working correctly
