
<h3>Rhasspy Configuration</h3>

Rhasspy configuration folder needs to go into the user's `.configuration` folder as the en configuration. This copy/paste may not completely work, need to try it.

The web configurator is at http://localhost:12101. This may be http://<i>lan-address</i>:12101 of course, since most of the technical work is better done via ssh and sshfs. Nearly all the configuration choices are default except for the Mimic3 masquerading as MaryTSS, by using the same port. 

Mimic3 will be integrated into Rhasspy <i>soon</i>. This is useful because it will mean that many of the parameters (choice of voice, speech XML etc.) will probably be easier to use.


<h3>Node-Red</h3>

`mema-flow`, there's just one in the folder, that needs to be imported into node-red when it's running on http://<whatever>:1880. I had some undiagnosed trouble with the Hermes connection at the start. But it seems reliable now?


<h3>Package List</h3>
To play video on main web page:
sudo apt-get install chromium-codecs-ffmpeg


<h3>Python Intent Server</h3>

The configuration is `<project_folder>/etc/mema.ini`. Also, unless you want to test (the normal state of things currently)<br/>
`sudo mv intent_server.service /etc/systemd/system`<br/>
`sudo systemctl enable intent_server.service`<br/>followed by service start or reboot. However, for work and development, better to run it locally: <br/> `uvicorn --host 0.0.0.0  intent_server:app --reload`

<h3>System Logging</h3>
System logging probably needs to be turned off on Raspberry Pi installs, otherwise <code>/var/log/</code> will just fill up <br/><code>systemctl disable rsyslog</code> should turn off all logs. Of course, keep them running, if you need to look at installation/running problems





