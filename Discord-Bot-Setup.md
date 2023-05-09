## Heroku removed the free tier on November 28, 2022. There are some solutions, both free and paid, at the bottom of this article.
# Discord Setup
You can use TheWylieMaster's Code, which You can get [here](https://github.com/wyliemaster/gdps-bot).

# Discord Bot Setup
## Can be hosted on dedicated, heroku, repl.it, or other hosting solutions.
### Steps:
Firstly, you need to configure the config which can be found [here](https://github.com/Wyliemaster/GDPS-Bot/blob/master/botsettings.json). the image below shows the important parts of the config.

- The bot token is what is used to make your bot work on discord. you can get the token for a bot [here](https://discord.com/developers/applications)
- The Prefix is what you use to use commands. For example, making the prefix ``x!`` will make it so the commands will be triggered like this: ``x!profile``, ``x!level``
- The server is what server the bot works for.

![config](https://cdn.discordapp.com/attachments/707934709178695701/757328595285704774/unknown.png)

# Emotes

To get emotes working on the bot, you will need to add them yourself. upload the emotes you want to use then you use ``\:emote:`` to find the ID of your emote. once you get the id, just copy and paste the entire emote ID into the config. emote ID's look like this: ``<:diamond:694900098836070440>``

![how to find emote IDs](https://cdn.discordapp.com/attachments/707934709178695701/757331811675144292/unknown.png)

Once you get the emoteID of the emote you want to add, all you do is copy and paste it into the config and it will work once you use the bot

![emote config](https://cdn.discordapp.com/attachments/707934709178695701/757332054600843394/unknown.png)


# Getting the bot online

The setup is quite easy. just upload this repository on your github account with the settings configured then you use [heroku to host the bot.](https://www.youtube.com/watch?v=8qIsRzV0Hpg). 

No Need to worry about making the [Profile](https://github.com/Wyliemaster/GDPS-Bot/blob/master/Procfile), I made it in advance. all you need to do is host the repository on heroku and enable workers and then the bot should be functional

# Need some support?

If you need any help with the set up, you can ask Wylie in his GDPS which is also the [GDPS Bot discord server](https://discord.gg/r5KW2bR)

# List of some hosting solutions (paid and free)
### Free
[Replit](replit.com) (use a site like uptimerobot.com or cron-job.org to keep alive) <br>
[Glitch](glitch.com) (use a site like uptimerobot.com or cron-job.org to keep alive) <br>
[Render](render.com) (use a site like uptimerobot.com or cron-job.org to keep alive) <br>

### Paid
[Heroku](heroku.com) <br>
[DigitalOcean](cloud.digitalocean.com) <br>

### Some that say free but also say pay by usage
[AWS](aws.amazon.com) <br>
[Google Cloud Services](cloud.google.com) <br>