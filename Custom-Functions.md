Command Functions are loaded similarly to commands however, they are mainly executed when V3 Commands processes a command response string. In these strings, the innermost functions get processed first. This allows you to nest functions as inputs to other functions.

The folder that gets targeted to load the functions is "`./commands/implemented_functions/`"

***

# Function List

## Function Name: <br>&#160;&#160;&#160; $addCounter
Description: <br>
This adds to a counter variable.<br>

Example:<br>
($addCounter (var)(data))<br>

## Function Name: <br>&#160;&#160;&#160; $curUnixTime
Description: <br>
This will get the current unix time as an integer.<br>
This is based on the machine's time.<br>

Example:<br>
($curUnixTime)<br>

## Function Name: <br>&#160;&#160;&#160; $datetime
Description: <br>
This will return the current date and time based on your provided format.<br>
If no format is provided, it will default to the following:<br>
    %Y-%m-%d %H:%M:%S<br>

Example:<br>
($datetime (format))<br>

Example:<br>
($datetime)<br>

## Function Name: <br>&#160;&#160;&#160; $discordName
Warnings: <br>
This function is not yet implemented.<br>
<br>
Description: <br>
This will fetch the discord name of a user<br>

Example:<br>
($discordName (TheCuriousNerd))
Example:<br>
($discordName (Discord ID Here))<br>

## Function Name: <br>&#160;&#160;&#160; $discordVoiceClear
Warnings: <br>
This function is not yet implemented.<br>
<br>
Description: <br>
This will clear the voice queue for the discord service.<br>

Example:<br>
($discordVoiceClear)<br>

## Function Name: <br>&#160;&#160;&#160; $discordVoiceJoin
Warnings: <br>
This function is not yet implemented.<br>
<br>
Description: <br>
This will cause the bot to join a voice channel.<br>

Example:<br>
($discordVoiceJoin (channel_id))<br>

## Function Name: <br>&#160;&#160;&#160; $discordVoiceLeave
Warnings: <br>
This function is not yet fully implemented.<br>
<br>
Description: <br>
This will cause the bot to leave the voice channel.<br>

Example:<br>
($discordVoiceLeave)<br>

## Function Name: <br>&#160;&#160;&#160; $discordVoiceLoop
Warnings: <br>
This function is not yet implemented.<br>
<br>
Description: <br>
This will cause the bot's discord voice to loop.<br>

Example:<br>
($discordVoiceLoop (true))<br>

## Function Name: <br>&#160;&#160;&#160; $discordVoicePause
Warnings: <br>
This function is not yet implemented.<br>
<br>
Description: <br>
This will cause the bot to pause it's voice on discord.<br>

Example:<br>
($discordVoicePause)<br>

## Function Name: <br>&#160;&#160;&#160; $discordVoicePlay
Warnings: <br>
CAUTION: This function is not yet fully implemented.<br>
<br>
Description: <br>
This will cause the bot to play a file or text to the voice channel.<br>

Example:<br>
($discordVoicePlay (Hello World!))<br>

## Function Name: <br>&#160;&#160;&#160; $discordVoicePlayNext
Warnings: <br>
CAUTION: This function is not yet implemented.<br>
<br>
Description: <br>
This will cause the bot to play a file or text to the voice channel after the current one is finished.<br>

Example:<br>
($discordVoicePlayNext (Thing to play next))<br>

## Function Name: <br>&#160;&#160;&#160; $discordVoiceRepeat
Warnings: <br>
This function is not yet implemented.<br>
<br>
Description: <br>
This will cause the bot to repeat the current voice queue.<br>

Example:<br>
($discordVoiceRepeat (true))<br>

## Function Name: <br>&#160;&#160;&#160; $discordVoiceResume
Warnings: <br>
This function is not yet implemented.<br>
<br>
Description: <br>
This will cause the bot to resume playing in the current voice channel.<br>

Example:<br>
($discordVoiceResume)<br>

## Function Name: <br>&#160;&#160;&#160; $discordVoiceShuffle
Warnings: <br>
This function is not yet implemented.<br>
<br>
Description: <br>
This will cause the bot to shuffle the current queue.<br>

Example:<br>
($discordVoiceShuffle (true))<br>

## Function Name: <br>&#160;&#160;&#160; $discordVoiceSkip
Warnings: <br>
This function is not yet implemented.<br>
<br>
Description: <br>
This will cause the bot to skip to the next entry in the queue.<br>

Example:<br>
($discordVoiceSkip)<br>

## Function Name: <br>&#160;&#160;&#160; $discordVoiceStop
Warnings: <br>
This function is not yet fully implemented.<br>
<br>
Description: <br>
This will cause the bot to stop it's voice.<br>

Example:<br>
($discordVoiceStop)<br>

## Function Name: <br>&#160;&#160;&#160; $discordVoiceVolume
Warnings: <br>
This function is not yet fully implemented.<br>
<br>
Description: <br>
This will change the bot's volume.<br>

Example:<br>
($discordVoiceVolume (volume))<br>

## Function Name: <br>&#160;&#160;&#160; $fromWhatService
Description: <br>
This will return what service the command is being run from.<br>

Example:<br>
($fromWhatService)<br>

## Function Name: <br>&#160;&#160;&#160; $getAverageBitrate
Description: <br>
This will return the average bitrate of the stream.<br>
NOTE: This is not the bitrate of the stream, but the average bitrate of the stream.<br>
This is calculated by the total bytes sent over the last 30 seconds, divided by the total duration of the stream in seconds.<br>
OBS currently does not provide the actual current bitrate of the stream, so this is a best guess.<br>

Example:<br>
($getAverageBitrate)<br>

## Function Name: <br>&#160;&#160;&#160; $getCryptoPrice
Description: <br>
This will use an api to fetch results and using the data compare your selected tokens.<br>

Example:<br>
($getCryptoPrice (selected token)(token to compare against))<br>

## Function Name: <br>&#160;&#160;&#160; $getUnixTime
Description: <br>
This will return the unix time of the given date.<br>
If you don't specify a timezone, it will default to the machine's timezone.<br>

Example:<br>
($getUnixTime (date))<br>

## Function Name: <br>&#160;&#160;&#160; $isLive
Description: <br>
This will return true if OBS is live and outputting a broadcast.<br>

Example:<br>
($isLive)<br>

## Function Name: <br>&#160;&#160;&#160; $isRecording
Description: <br>
This will return true if OBS is currently recording.<br>

Example:<br>
($isRecording)<br>

## Function Name: <br>&#160;&#160;&#160; $lights
Description: <br>
This will change the state of the lights in the specified group.<br>

Example:<br>
($lights (group)(command))<br>

## Function Name: <br>&#160;&#160;&#160; $math
Description: <br>
This will evaluate a math equation.<br>

Example:<br>
($math (2+2*3))<br>

## Function Name: <br>&#160;&#160;&#160; $math_unitConversion
Description: <br>
This is will convert a value between two different units.<br>

Example:<br>
($math_unitConversion (value)(from)(to))<br>

## Function Name: <br>&#160;&#160;&#160; $obsWebSocket
Description: <br>
This will send a request to the OBS WebSocket.<br>

Example:<br>
($obsWebSocket (requestType)(data))<br>

## Function Name: <br>&#160;&#160;&#160; $pauseRecording
Description: <br>
This will tell OBS to pause recording.<br>

Example:<br>
($pauseRecording)<br>

## Function Name: <br>&#160;&#160;&#160; $range
Description: <br>
This will generate a random number between two numbers.<br>

Example:<br>
($range (1) (10))<br>

## Function Name: <br>&#160;&#160;&#160; $refreshChyron
Description: <br>
This function will refresh the chyron file on the server.<br>

Example:<br>
($refreshChyron)<br>

## Function Name: <br>&#160;&#160;&#160; $resumeRecording
Description: <br>
This will tell OBS to resume recording.<br>

Example:<br>
($resumeRecording)<br>

## Function Name: <br>&#160;&#160;&#160; $setCounter
Description: <br>
This will set a counter variable to a new value.<br>

Example:<br>
($setCounter (var)(data))<br>

## Function Name: <br>&#160;&#160;&#160; $setScene
Description: <br>
This will tell OBS to set the current scene to the scene you specify.<br>

Example:<br>
($setScene (sceneName))<br>

## Function Name: <br>&#160;&#160;&#160; $setTransition
Description: <br>
This will tell OBS to set the current scene transition to the specified transition.<br>

Example:<br>
($setTransition (transitionName))<br>

## Function Name: <br>&#160;&#160;&#160; $setVar
Description: <br>
This sets a variable to the given data.<br>

Example:<br>
($setVar (var)(data))<br>

## Function Name: <br>&#160;&#160;&#160; $startRecording
Description: <br>
This will tell OBS to start recording.<br>

Example:<br>
($startRecording)<br>

## Function Name: <br>&#160;&#160;&#160; $startStream
Description: <br>
This will tell OBS to start streaming.<br>

Example:<br>
($startStream)<br>

## Function Name: <br>&#160;&#160;&#160; $stopRecording
Description: <br>
This will tell OBS to stop recording.<br>

Example:<br>
($stopRecording)<br>

## Function Name: <br>&#160;&#160;&#160; $stopStream
Description: <br>
This will tell OBS to stop streaming.<br>

Example:<br>
($stopStream)<br>

## Function Name: <br>&#160;&#160;&#160; $subtractCounter
Description: <br>
This subtracts to a counter variable.<br>

Example:<br>
($subtractCounter (var)(data))<br>

## Function Name: <br>&#160;&#160;&#160; $superExec_ssh
Description: <br>
This is non functional and might be worked on in the future depending on need.<br>

Example:<br>
($superExec_ssh)<br>

## Function Name: <br>&#160;&#160;&#160; $testFunction
Description: <br>
This will echo your input.<br>

Example:<br>
($testFunction (input))<br>

## Function Name: <br>&#160;&#160;&#160; $ttsCoreSpeak
Description: <br>
This will cause the TTS Core to send a message to the selected TTS Speakers.<br>

Example:<br>
($ttsCoreSpeak (Hello World!))
TTS Says:<br>
User says, Hello World!<br>

## Function Name: <br>&#160;&#160;&#160; $updateChyronText
Description: <br>
This is will update the text of a Chyron entry based on the selected tag.<br>

Example:<br>
($updateChyronText (tag)(new text))<br>

## Function Name: <br>&#160;&#160;&#160; $user
Description: <br>
This will return the user's name.<br>

Example:<br>
($user)<br>


***