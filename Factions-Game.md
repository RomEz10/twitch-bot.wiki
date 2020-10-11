This game splits everyone who joins randomly to different factions. The factions are based on the emotes listed in the initiation command.
The bot whispers everyone who joined their team, after that everyone in chat should spam their team's emote (only if you are assigned to the team your emote will be counted). After set time the winner will be declared and everyone on that team will receive a set amount of points.

How to play the game:

1. Streamer starts the game by typing !factions emote emote... by default the minimum amount of emotes are 2 and max are 4. Emotes can be twitch global emotes, twitch channel emotes (if this is the same channel- you should stay away from this, the bot doesn't check if chatter has that emote before assigning him to a faction of sub emotes), ffz global and channel emotes and bttv global and channel emotes.
2. Everyone has 30 seconds (if default values are used) to join the game by whispering !join to the bot
3. After the registration timer runs out (the 30 seconds mentioned above) everyone is whispered back their team.
4. Short while after that the bot will announce the start of the game where everyone need to start spamming emotes. The amount of emotes in each message doesn't matter, its just counts as one, and the emote only counts if you're assigned to that faction.
5. After the game ends the bot will announce the winner faction and will add the points value to each member of the faction (doesn't matter if he used the emote or not).

The following configurations could be made really easily by changing the following values:

`prep_timer = 30  value is time in seconds. this is how long players have to join the game.`

`start_delay = 5  value is time in seconds. this is how long the delay between the last whisper (of assigning someone to a team) sent and the start of game.`

`game_timer = 60  # time in seconds. this is how long the spam portion of the game is.`

`win_points = 2  # INT. number of points gained per win.`

`min_factions = 2  # INT. minimum number of factions.`

`max_factions = 4  # INT. maximum number of factions.`

introduction and usage of Factions_Game.py:

* The object is created at bot.py
* This object is passed to base_pubsub.py for later
* When streamer uses !faction emote emote... its picked in bot.py under exe_command(), it executes the game command and starts the preparations needed for the game.
* If streamer typed usable emotes in the command and the amount is between or equal to max and min factions values the game will proceed by changing prep_time to True and calling start_registration()
* In start_registration() we set a timer for the duration chatters have to register. During that time, chatters need to whisper the bot with !join to join the game. After the timer runs out we call timed_method()
* In timed_method() we check if the amount of players is bigger than the amount of factions, if it does, everyone are split to factions. After that we move to assign_teams()
* Inside assign_teams() we prepare and send the whispers to everyone who have joined. After the whispers are sent, we wait for start_delay to run out, change prep_time to False and move to start_game().
* In start_game() we change on_going to True, send the open message and sleeping for the game_timer amount. After the timer runs out we move to end_game()
* We're in the endgame now. In here we check which faction is the most spammed one and announce the winner team. We also all points to everyone in that team and then we reset the game.

To begin another game streamer should use the !faction command again.
