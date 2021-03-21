# [WIP] A guide to host your own instance of Morandi
As of writing this, self-hosting is the only option to use Morandi.

The bot is WIP and hasn't reached its first stable release yet.

Hence, _**I do not recommend using Morandi in a genuine guild yet!**_

1. **Clone the Repository**
    + ```git clone https://github.com/fabiancdng/Morandi-R```

2. **Install the dependencies**
    + [Linux, macOS, etc.] ```python3 -m pip install pymysql discord.py discord-ext-ipc quart quart-discord```
    + [Windows] ```pip install pymysql discord.py discord-ext-ipc quart quart-discord```

3. **Rename 'config.py.template' to 'config.py' and enter your data**
    + The bot requires a mysql server
    + The bot requires a discord client and bot user - [guide](https://discordpy.readthedocs.io/en/latest/discord.html)

4. **Run the discord bot (from the direction the bot is installed in)**
    + [Linux, macOS, etc.] ```python3 app.py```
    + [Windows] ```python app.py```

5. **Run the web dashboard (in a new terminal/console) [optional]**
    + [Linux, macOS, etc.] ```python3 dashboard.py```
    + [Windows] ```python dashboard.py```
