Welcome to the EazeBot wiki!

# Installation and configuration

## Installation on a desktop PC

All installation and configuration steps are explained in the [main readme file](https://github.com/MarcelBeining/EazeBot/blob/master/readme.md) of the repo.

Here is a very detailed German installation and configuration tutorial by Dragan: [Schritt-für-Schritt-Installationsanleitung](https://github.com/MarcelBeining/EazeBot/blob/master/docs/Schritt-fuer-Schritt-Installationsanleitung.pdf)

**Note:** As explained in the tutorial, we simplified installation of the bot on Windows: Simply download and execute [this File](https://github.com/MarcelBeining/EazeBot/wiki/files/install_and_init_bot_here.bat) (Python3 installation, with activated "Add Python to PATH" checkbox assumed)

## Installation on a server

[Tutorial for installation of the bot on an Amazon Web Services (AWS) Server [German]](https://github.com/MarcelBeining/EazeBot/wiki/Installation-of-the-bot-on-an-Amazon-Web-Services-(AWS)-Server-%5BGerman%5D)

# Controlling EazeBot

[Description of buttons in the main menu of the telegram GUI [German]](https://github.com/MarcelBeining/EazeBot/wiki/Description-of-buttons-%5BGerman%5D)


# How To Submit An Issue
If you want to submit an issue and you want your issue to be resolved quickly, here's a checklist for you:

- Read this Wiki and the [README](https://github.com/MarcelBeining/EazeBot/blob/master/readme.md)!
- Search for similar issues first to avoid duplicates.
- Check if you are running the newest version of the bot.
- If your issue is unique, along with a basic description of the failure, the following IS REQUIRED:
    - what version of EazeBot do you use?
    - what ccxt version is installed? you can find this by typining `pip list` in python
    - which exchange is it?
    - what did you try to do before the error came?
    - did the _telegramEazeBot.log_ file report anything when you encountered the problem? If yes, please paste this part, too.