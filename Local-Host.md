# What is **Localhost** 🙄 [ Guide ]

> Localhost is the hostname or the computer that is currently in use to run a program, in which the computer has the role as a virtual server. In web development, you can develop a server by editing the code in the localhost and exporting your data to the server.

# Run as **Localhost** 🎉

> Open **Terminal** on your device and run above commands 🤜🏻

• Install NodeJs, git, yarn and ffmpeg 📜
```sh
apt-get update && apt-get -y upgrade
apt-get install nodejs -y
apt-get install git -y
apt-get install ffmpeg -y
apt-get install yarn -y

```

• Clone the bot files ☘️
```sh
git clone https://github.com/SL-Alpha-X-Team/Alpha-X-MD-Bot
cd Alpha-X-MD-Bot

```

• Install Bot packages 📦
```sh
yarn install --no-audit
npm i -g supervisor
npm i -g concurrently

```

> **﹝⚙️﹞Configs:** go to `DATABASE` folder in your bot files and edit `ConfigDB.json` - fill with your informations. 
**SESSION** is required 📢

> **﹝📷️﹞Qr:** `node qr.js`

> **﹝🇱🇰️﹞Start:** `npm start`