There are several Docker containers that are created when you use the bot. If there are unneeded containers, (ie you're not using them) then you can choose to disable/remove them. Several of the containers run an API which can be called upon by the other containers. Alternatively, containers can send tasks to each other via the task queue in the database.

# Availible Services:

## Twitch

### Twitch Chat
_(INFO coming soon)_

### Twitch Pubsub
_(INFO coming soon)_

## Discord
_(INFO coming soon)_

## RGB Lights (Phillips Hue)
_(INFO coming soon)_

<br>

***


# Commands:

V3 Commands can be created by adding an entry to the `command_responses_v0` table in the database.

**Example Command + Response String:** <br>
**Command:** <br>
_`!math`_<br>
**Response String:** <br>
_`(#*) = ($math (#*))`_<br>
<br>

# TTS & TTS Core/Speaker
_(INFO coming soon)_

# Logging:

_(INFO coming soon)_




***
