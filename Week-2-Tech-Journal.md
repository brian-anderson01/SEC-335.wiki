# Activity 2.1
## Automated Host discovery

Hosts can be discovered a number of ways. A popular command for this is simply pinging. Pinging a subnet can be executed with a simple line of bash \
``for i in $(seq 1 50); do ping -c1 10.0.5.$i &> /dev/null && echo 10.0.5.$i >> /home/champuser/Desktop/restults.txt; done`` \
The following command starts with a for loop that goes through integers 1 through 50. This gives the range of the last octet. Next it executes the ping command and sends one packet to 10.0.5.$i with $i being the range defined earlier. the next part that reads /dev/null simply removes the output for the ping command to keep the results clean. The && will echo only when the ping succeeds and will echo the IP address that was successfully pinged. Then the results are output to results.txt on the desktop.

Another useful command is fping. This can essentially do what the bash script did and more with less work from the user. The command we used was: \
``fping -g 10.0.5.2 10.0.5.50 -a -q >> /home/champuser/Desktop/fpingrestults.txt`` \
The argument -g defines the host range that you want to ping. -a will output only targets that are alive, and -q doesn't show per-target results. Finally the results are piped into a text file on the desktop similar to the bash script.

The final automated scan we did was with nmap. This command does a ping scan and disables port scan \
``nmap -sn 10.0.5.2`` \
We then automated the scan to scan a range of hosts and output the ones that are up into a text file \
``nmap -sn 10.0.5.2-50 -oG - | awk '/Up$/{print $2}' >> /home/champuser/Desktop/nmaprestults.txt`` \
This one line command launches an nmap ping scan without port scanning, scans ips 10.0.5.2 through 10.0.5.50. The -oG argument makes the output grepable. We then use awk to search the output for Up and print the argument before it with $2. That is then piped into a text file on the desktop.

When using nmap, run commands as sudo. Running nmap as a nonelevated user can cause the output to be incorrect and could leave out valuable information

Link to bash script that scans for open ports from a list of ports and hosts. Access source code [here](https://github.com/brian-anderson01/SEC-335/blob/main/portscan.sh)

# Lab 2.2

* When running a Wireshark scan you can capture only one host by using the scan filter and then inputting `host x.x.x.x` Then begin the scan

* Enable RDP on Windows via powershell (elevated) with the following commands:
    * `Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server' -name "fDenyTSConnections" -value 0`
    * `Enable-NetFirewallRule -DisplayGroup "Remote Desktop"`

* Nmap command to scan for open RDP port: `sudo nmap x.x.x.x -p 3389`

* Change power plan with PowerShell:
    * `powercfg -list` Lists power settings and their IDs
    * `powercfg /setactive idnumberfornewpoweroption`
    * `powercfg -list` The new power plan should be set as active

* See [this page](https://github.com/brian-anderson01/SEC-335/wiki/Nmap-useful-scans-and-flag-info) for Nmap scan and flag information
