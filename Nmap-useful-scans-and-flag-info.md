## Nmap flags and uses

Start an nmap scan with the following `sudo nmap xx.xx.xx.xx` for a host range do `xx.xx.xx.xx-xx` or `xx.xx.xx.0/24 \
Fill in the Xs with an IP address and then add flags after.

`-p xxxx` `-p xx-xx` is used to specify port numbers in a scan. This flag can be used with a single port, multiple ports with commas in between, or a range by using a hyphen.

`-sV` version detection is used in a scan to probe open ports and determine the service running on the port as well as the version. This can be very useful when scanning open ports and looking for certain services.

`-A` enables OS detection, version detection, script scanning and traceroute. This flag will give quite a bit of information about the host. Including hostname, domain name, open ports and their services, a traceroute to the target and more. Note that the OS detection is not the most accurate so beware of this.

`-Pn` This flag skips the host discovery step and scans assuming the host is already online.

`-sU` This flag is used for a UDP scan. When scanning without this flag nmap will only use TCP.

`-oG` Makes output grepable.

`-sU -sT` runs the scan using both TCP **and** UDP

`-F` Scans top 100 tcp ports