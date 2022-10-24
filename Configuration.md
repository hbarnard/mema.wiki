
<h3>Rhasspy Configuration</h3>

Rhasspy configuration folder needs to go into the user's `.configuration` folder. This copy/paste may not completely work, need to try.

<h3>Node-Red</h3>

`mema-flow`, there's just one in the folder, that needs to be imported into node-red when it's running.

<h3>Python Intent Server</h3>

This is in `etc/mema.ini` in the `mema` project folder. Also, unless you want to test (the normal state of things currently)<br/>
`sudo mv intent_server.service /etc/systemd/system`<br/>
`sudo systemctl enable intent_server.service`<br/>followed by service start or reboot.

<h3>System Logging</h3>
System logging probably needs to be turned off on Raspberry Pi installs, otherwise <pre>/var/log/</pre> will just fill up:
<pre>systemctl disable rsyslog</pre>

Of course, keep them running, if you need to look at installation/running problems



