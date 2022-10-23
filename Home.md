<i>Welcome to the mema3 wiki!</i>

<h2>Build Your Own Mema3</h2>

This probably won't completely 'work', but I'll keep it updated. It will need an Ubuntu system with camera, microphone and speakers. Probably a USB webcam + microphone will work for some of it.

First `git clone https://github.com/hbarnard/mema.git`

Next Docker Installs for Rhasspy, Mimic3 and Node-Red.

<h3>Rhasspy</h3>

`docker run -d -p 12101:12101       --name rhasspy       --restart unless-stopped       -v "$HOME/.config/rhasspy/profiles:/profiles"       -v "/etc/localtime:/etc/localtime:ro"       --device /dev/snd:/dev/snd       rhasspy/rhasspy       --user-profiles /profiles       --profile en`

<h3>Mimic3</h3>

This is the 'better' text to speech rather than, for example, espeak. It must be configured in Rhasspy as MaryTTS, a cheat, external http.

`sudo docker run  --privileged      -it  --restart unless-stopped      -p 59125:59125        -v "${HOME}/.local/share/mycroft/mimic3:/home/mimic3/.local/share/mycroft/mimic3"        'mycroftai/mimic3'`

<h3>Node-Red</h3>

Docker install is broken on Raspberry Pi but should be OK elsewhere:

`docker run -it -p 1880:1880 -v node_red_data:/data --name mema_nodered nodered/node-red`
`
<h3>Python3 and Libraries</h3>

I'll put these into a requirements file at some stage, but they haven't stabilised yet.

`import sys`
`import subprocess`
`import requests`
`import sqlite3`
`from pathlib import Path`
`from time import sleep`
`import board`
`import datetime`
`#import threading`
`import replicate`
`from picamera import PiCamera`
`# FastApi`
`from fastapi import FastAPI, Request`
`from fastapi import UploadFile, File, Form`
`from fastapi import APIRouter, Query, HTTPException`
`from fastapi.templating import Jinja2Templates`
`from fastapi.responses import HTMLResponse`
`from fastapi.staticfiles import StaticFiles`
`from fastapi.middleware.cors import CORSMiddleware`
