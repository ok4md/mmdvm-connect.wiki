<B>mmdvm-connect wiki!</B>
IP link:
Connect your MMDVM hotspot (or repeater) directly to another MMDVM hotspot (or repeater). Always working on 2nd Time Slot.
(DMR mode only)

<S>This is a testing version of the application, and the device ID must be 2308800 - 2308899. A later version will feature a configuration file allowing you to set the device ID and other options.</S>

Device A, start mmdvm-connect app.
MMDVM.ini:

Address=127.0.0.1 
Port=62931 
Password=passw0rd


Device B, MMDVM.ini: # same for Device C, Device D .....

Address="Device A IP"
Port=62931 
Password=passw0rd


If the MMDVM devices are not on the same LAN network, it is necessary to use a VPN.
