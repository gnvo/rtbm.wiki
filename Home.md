An intelligent real-time bandwidth monitoring tool with a nice web interface.

It uses libpcap (through python) to scan the packets passing through a specific interface, the web interface is notified via JSON and it updates the HTML5 canvas graphic; besides the web interface it uses Neural Networks (Self-Organizing Maps) to identify congestion and abuse, if either is found, an email is sent to the Sysamin.

Here is an example screenshot of the web interface:
![](https://raw.githubusercontent.com/gnvo/rtbm/master/wiki/images/rtbm.png)