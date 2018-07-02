You should have your machine updated, and have Python (3.5 +) and pip (8.1+) installed

```
# Tested on Ubuntu 14.04, 15.04 and 16.04, Debian 7, Linux Mint 17.2

Cloning the repository:
$ git clone https://github.com/Play4NoobWin/YuSrobot.git

## To install the required libraries, execute: 
$ python3 run.py --install
```

 - **Before doing anything in project, take a look at the bot's settings**

> • Make sure privacy is off (more information on the [Bots official FAQ page](https://core.telegram.org/bots/faq#what-messages-will-my-bot-get)). Send `/setprivacy` for [BotFather](http://telegram.me/BotFather) To check the current setting.

 - **Now with the project installation ok, open folder and with a text editor and make the following changes in the settings.py file:**


> • Set `TOKEN` with the authentication token received from [BotFather] (http://telegram.me/BotFather) (in the `SECRET_KEY`).
>
> •  Set your Telegram ID in `admin` (in the `SUDO`).
>
> • Set the support group ID (in the `Support`).
>

With everything done run: `python3 run.py`