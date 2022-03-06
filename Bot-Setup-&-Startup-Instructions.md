# Requirements:
- Docker (For the Standalone Containers)
- Python (Min Version > 3.7 for TTS Speaker)<br>
*(After install remember to use: `pip install -r requirements.txt`)*

<be>

***


# Docker:

This bot primarily uses docker to run various services.
To install Docker for windows visit: https://www.docker.com/get-started

## Image Setup:

After cloning the repository, use the following command in the terminal to setup all the images after you make the credentials.

Windows: `setup.bat`<br>
Linux: `setup.sh`

## Docker-Compose Info:

Use the following command to start up all the standalone containers based on the images you just created.

To Start:

Windows: `start.bat`<br>
Linux / macOS: `start.sh`<br>

To Stop:

Windows: `stop.bat`<br>
Linux / macOS: `start.sh`<br>

<be>

***

# Credentials:

## Credentials Setup:

Create a json based on the templates and put them into the `/credentials/` folder.
Refer to the `/credential_templates/` folder for examples.<br>
<br>

## For Twitch Credentials:

### Twitch IRC Chat Credentials:
Username = `TwitchUsername` *(Must match ***credentialsNickname*** in config)*

Helix Client ID = `https://dev.twitch.tv/console/apps`

Oauth = `https://twitchapps.com/tmi/`

V5 Client ID = `https://twitchtokengenerator.com/`

### Twitch PubSub Credentials:

pubsub_client_id = `https://dev.twitch.tv/console/apps` Set url to `http://localhost:17563`<br>
pubsub_secret = `^Look at Instructions Above^`<br>

pubsub_AccessToken = Generate by using: `python twitch_generate_credentials.py`<br>
pubsub_RefreshToken = `^Look at Instructions Above^`<br>
<br>

## For Database Credentials:

Nickname = `Anything You Want` *(Must match ***credentialsNickname*** in config)*

Engine Example = `"postgresql://user:password@ipAddress/DB_NAME_HERE"`<br>
<br>

## For Discord Credentials:
Nickname = `Anything You Want` *(Must match ***credentialsNickname*** in config)*

Token = `https://discord.com/developers/`<br>
<br>

## Phue Credentials:
The lights module will only be able to establish and generate credentials if the button on the bridge is pressed prior to running the script via:
`python lights_module.py`<br>

After running a credential file will be created in the user's home directory on their operating system called `.python_hue` this can then be moved into the credentials folder.<br>
<br>

## Credential Usage:

Place json credentials in the `/credentials/` folder.
To load them, run `load_credentials()` from `Credentials_Module` in the `credentials.py` script.

</br>


***
