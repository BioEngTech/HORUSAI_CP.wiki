# Port Forwarding
## How to establish your jenkins accessible to other machines

-> Check [How to forward ports in your router](https://www.lifewire.com/how-to-port-forward-4163829)\

**Give the Device a Static IP Address**\
-> In mac [static IP Address](http://www.macinstruct.com/node/550)\

**Access your router as admin**\
-> Get the default gateway\
-> Check [How to find your default gateway](https://www.lifewire.com/how-to-find-your-default-gateway-ip-address-2626072)\
-> In mac **netstat -nr | grep default**\

**Login**\
User and password are either admin/password or the key must be in the back part of the router\

**Add forwarding**\
In my case it was Fritz!Box 6490 and the steps were\
-> Internet\
-> Give permission\
-> Add device sharing\
-> Choose the device (or insert IP manually both ipv4 and ipv6 and MAC address)\
-> Tick in allow share\
-> Choose HTTP Server\
-> Protocol TCP\
-> In the ports, put the number in which the jenkins is lauched (in my case it was 9090)\
-> Apply, Save\

**Connect** \
To the other users, go here [what is my ip](https://www.whatismyip.com/) to check for your local IP.\
They only need to connect to "public IP":9090

**Stop a Jenkins daemon process** \
sudo launchctl unload -w /Library/LaunchDaemons/org.jenkins-ci.plist

# GitHub Pull Request Builds
The answer was mainly in [github pull request buils](https://medium.com/@mreigen/integrate-jenkins-builds-into-github-pull-requests-33bc053d6210)\
Note that besides this, a new webhook is automatically created in the github where localhost must be changed to the correct IP address.
