# Getting started

First we need to make sure we have all the dependencies to run this project and python 3.
1. Download python from [here](https://www.python.org/downloads/)
2. Use pip to install the following:

   * [sqlAlchemy](https://www.sqlalchemy.org)
   * [requests](https://2.python-requests.org/en/master)
   * [websockets](https://websockets.readthedocs.io)

3. Go to [twitch dev console](https://dev.twitch.tv/console/apps) register your app, in "OAuth Redirect URLs" paste http://localhost:8000 
4. Modify [creds.py](https://github.com/RomEz10/twitch-bot/blob/master/creds.py) and add your own client_id + client_secret. You should find both in [twitch dev console](https://dev.twitch.tv/console/apps) under your newly made app.
5. Modify [index.html](https://github.com/RomEz10/twitch-bot/blob/master/html/index.html) and add your own client id in the javascript section.
6. Now run [web_server.py](https://github.com/RomEz10/twitch-bot/blob/master/web_server.py) to get an oauth token with "whispers:read" scope, this must be done after modifying [creds.py](https://github.com/RomEz10/twitch-bot/blob/master/creds.py) and [index.html](https://github.com/RomEz10/twitch-bot/blob/master/html/index.html) to have your own credentials.
7. Open your browser and type http://localhost:8000 and follow to twitch site to complete the authentication.
8. After authentication is done copy the token and the refresh token and paste them in [creds.py](https://github.com/RomEz10/twitch-bot/blob/master/creds.py) under whispers_token and refresh_token, you may also paste the timeout but it is not necessary, you may stop running [web_server.py](https://github.com/RomEz10/twitch-bot/blob/master/web_server.py). 
9. When all is done you may run [bot.py](https://github.com/RomEz10/twitch-bot/blob/master/bot.py)