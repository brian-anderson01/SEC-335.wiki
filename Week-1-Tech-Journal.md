* Did some [passive recon](https://docs.google.com/document/d/1Ymyuhpnqi_tbTIpkOx_X7Nr6muVPje7STQKM9u_z7Uc/edit?usp=sharing) on saratogaoliveoil.com

* Installed dependencies for theHarvester in Kali VM \
`git clone https://github.com/laramies/theHarvester` \
`cd theHarvester` \
`python3 -m pip install -r requirements/base.txt`

* Installed Chrome Remote Desktop to Kali VM for easy access.
* Added WireGuard interface and IP to Kali VM so it can access the target network. \
`cd Desktop` \
`sudo nmcli connection import type wireguard file wg0.conf`