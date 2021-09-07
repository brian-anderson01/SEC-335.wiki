Ping scan with bash, one line. Change IP address and output file path and run: \
``for i in $(seq 1 50); do ping -c1 10.0.5.$i &> /dev/null && echo 10.0.5.$i >> /home/user/Desktop/restults.txt; done`` 

Ping scan using fping and appropriate variables to output results as needed. Change IP and output file then run: \
``fping -g 10.0.5.2 10.0.5.50 -a -q >> /home/user/Desktop/fpingrestults.txt``

Another ping scan using nmap. Change IP and output path then run:\
``nmap -sn 10.0.5.2-50 -oG - | awk '/Up$/{print $2}' >> /home/champuser/Desktop/nmaprestults.txt``