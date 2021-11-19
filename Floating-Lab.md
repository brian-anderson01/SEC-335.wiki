# Create Kail VM and linked clone
* Deploy the downloaded Kali VM, set the network adapter to NAT and boot it once to make sure everything is working and that the system has internet access
* Shutdown the VM
* At the top of the VMWare window choose VM then choose manage -> clone
* Leave the options default until you reach the step to name the VM
* Name the clone and choose the location to save it and click finish
* You should now have a linked clone of the VM
# VyOS Setup
* In VMWare choose create new VM
* Click next and then choose the VyOS image click next again
* Choose Linux for the Guest operating system, then choose Debian 10.x 64-bit from the dropdown. Click next
* Name the VM and choose the location of where it will be installed
* 8 GB for the hard drive size
* Click finish
* Once created, choose customize hardware
* Set the VM to use 1 GB of ram and add another network adapter, it can be left on NAT for now
* Boot the VM up and choose the live version
* Once it loads login with the default, vyos for username and password
* Now run the command `install image`
* Follow the defaults to install the OS
* Once the install finishes restart the VM by running `reboot`
* To make the VM cloneable and have it work after being cloned the interfaces need to have the mac addresses removed to do this run the following:
  * `configure`
  * `delete interfaces ethernet eth0 hw-id`
  * `delete interfaces ethernet eth1 hw-id`
  * `commit`
  * `save`
  * To confirm the changes have been done run `show interfaces` and there should be no mac addresses
* Once that is done shutdown the VM
* Now we can create a base snapshot for the VM
* First disable the CD from the VM settings by setting it to use a physical drive and then uncheck connect at power on
* With the VM selected, choose VM at the top, then go down to snapshot -> take snapshot
* Name the snapshot "base" or something like that
* Now clone the system by choosing VM from the top then going to manage -> clone
* Click next, then choose an existing snapshot and choose the one that was just created then click next
* Select create a linked clone and click next
* Name the clone and choose a location to save it then click next and finish
* Boot up the newly made clone and login
* Go into the VM settings and change network adapter 2 to use vmnet 5
* Back on the vyos system run `configure`
* `set interfaces ethernet eth0 description "NAT on VMNET8"
* `set interfaces ethernet eth0 address 192.168.xxx.10/24`
* The IP of your vmnet can be found by running `ip a` `ifconfig` or `ipconfig` depending on your system. I will be under the VMnet8 interface
* `set interfaces ethernet eth1 description "RANGE on VMNET5"`
* `set interfaces ethernet eth1 address 10.0.5.2/24`
* Now we set the next hop, essentially the default gateway
* `set protocols static route 0.0.0.0/0 next-hop 192.168.xxx.2
* `set system name-server 192.168.xxx.2`
* `set service ssh listen-address 192.168.xxx.10
* `commit` and `save` then `exit`
* `show interfaces` and you should see the interfaces with their ip addresses and descriptions
* A ping to google.com should succeed if it does then the system is configured correctly
# CentOS system setup
* Create a new VM with the CentOS 6.5 image
* Customize the hardware and set the network interface to VMnet5 then start the VM
* Stat the VM and choose install or upgrade system
* Skip the media test
* Keep the defaults until you reach hostname and set that to centos
* continue on and set the root password
* For installation, choose "use all space" then write the changes to disk
* At the installation choose web server then at the bottom choose customize now and click next
* Choose development on the left and check the boxes for development tools and server platform development then click next
* The os will then install, once it's done choose reboot
* Log into the VM
* `useradd deployer`
* `passwd deployer`
* `usermod -aG wheel deployer`
* `vi /etc/sudoers`
* Remove the comment from the line that reads "wheel ALL=(ALL)       ALL"
* `vi /etc/sysconfig/network-scripts/ifcfg-eth0`
* Remove the entire HWADDR line and UUID line to remove the mac address and then set `ONBOOT=yes` save and exit
* `rm /etc/udev/rules.d/70-persistent-net.rules`
* At the top of the window choose VM -> install VMWare tools
* Back on the VM run the following
  * `mount /dev/cdrom /mnt`
  * `cd /mnt`
  * `cp VMWareTools-... /tmp`
  * `cd /tmp`
  * `tar xf VMWareTools-...`
  * `cd vmware-tools-distrib/`
  * `chmod +x vmware-install.pl`
  * `./vmware-install.pl`
  * Leave the defaults except say no to copy-paste files and shared folders
  * Keep choosing the defaults and then it should install and finish
  * Remove the files from the tmp folder once done
* Now power off the system and remove the CD rom similar to the last time
* Create a snapshot and name it base
* Create a linked clone from the base snapshot and name that cupcake
* Once that is done we want to setup DHCP for cupcake and other hosts on the vmnet.
* Setup DHCP for VMnet8 by running the following in vyos:
```
set service dhcp-server global-parameters 'local-address 10.0.5.2;'
set service dhcp-server shared-network-name DHCPPOOL authoritative
set service dhcp-server shared-network-name DHCPPOOL subnet 10.0.5.0/24 default-router '10.0.5.2'
set service dhcp-server shared-network-name DHCPPOOL subnet 10.0.5.0/24 dns-server '10.0.5.2'
set service dhcp-server shared-network-name DHCPPOOL subnet 10.0.5.0/24 domain-name 'range.local'
set service dhcp-server shared-network-name DHCPPOOL subnet 10.0.5.0/24 lease '86400'
set service dhcp-server shared-network-name DHCPPOOL subnet 10.0.5.0/24 range POOL1 start '10.0.5.50'
set service dhcp-server shared-network-name DHCPPOOL subnet 10.0.5.0/24 range POOL1 stop '10.0.5.100'
commit
save
```
* Once that is done, boot the cupcake VM and log in as deployer
* You should have a 10.0.5.x ip address from dhcp
# Setting up wireguard on kali
Run the following on the kali-lab VM:
  * `sudo apt install wireguard`
  * `sudo -i`
  * `cd /etc/wireguard`
  * `umask 077`
  * `wg genkey | tee privatekey | wg pubkey > publickey`
* Now back on vyos run the following:
  * `generate wireguard default-keypair`
  * `configure`
  * `set interfaces wireguard wg0 private-key default`
  * `set interfaces wireguard wg0 address '10.0.99.1/24'`
  * `set interfaces wireguard wg0 peer namegoeshere allowed-ips '10.0.99.100/32'`
  * `set interfaces wireguard wg0 peer namegoeshere pubkey keygoeshere`
  * `set interfaces wireguard wg0 port '51820'`
  * `commit` and `save`
  * `exit`
  * `show interfaces wireguard wg0 public-key`
* Vyos should output its public key which now needs to be put onto kali
* Now run the following on kali:
  * `cd /etc/wireguard`
  * `vi wg0.conf`
```
[Interface]
PrivateKey = kaliprivatekeyhere
Address = 10.0.99.100/24
[Peer]
PublicKey = vyoskeyhere
EndPoint = 192.168.xx.10:51820
AllowedIPs = 10.0.99.1/32, 10.0.5.0/24
```
* Once that file is created save and close it
* `sudo wg-quick up wg0`
* The wireguard connection should be up and running. If so you should have access to the 10.0.5.0 network from kali-lab

# Reflection
* Staring off, I have used snapshots in VMWare plenty in the past however, I have never made a linked clone and now that I know about it I plan to use these all the time. I've been deploying full-fat VMs when I need another windows machine so that will be very useful
* Aside from the DHCP setup the VyOS setup wasn't really anything new, just a good refresher from SEC-350. Knowing how to remove the MAC addresses before the snapshot is nice.
* The CentOS setup was a good refresher, as its been quite a while since I've installed CentOS. I don't think I've ever chosen an option like webserver while installing the OS or installing the developer tools before booting the OS. Again, learning how to remove the MAC address from the machine was useful.
* Finally, it was nice to learn how to setup wireguard, as Ive never done that before. Learning how to make the keys and then get them on the systems and everything was useful.