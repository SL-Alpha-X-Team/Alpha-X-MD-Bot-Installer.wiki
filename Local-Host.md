# What is **Localhost** 🙄 [ Guide ]

> Localhost is the hostname or the computer that is currently in use to run a program, in which the computer has the role as a virtual server. In web development, you can develop a server by editing the code in the localhost and exporting your data to the server.

# Run as **Localhost** 🎉

> Open **Terminal** on your device and run above commands 🤜🏻

```sh
# Install NodeJs, git and ffmpeg 📜

apt-get update && apt-get -y upgrade
apt-get install nodejs -y
apt-get install git -y
apt-get install ffmpeg -y
```

```sh
# Install Bot packages 📦

git clone https://github.com/SL-Alpha-X-Team/Alpha-X-MD-Bot
cd Alpha-X-MD-Bot
npm install
npm i -g supervisor
npm i -g concurrently

```

> **﹝⚙️﹞Configs:** go to `DATABASE` folder and edit [ConfigDB.json](https://github.com/SL-Alpha-X-Team/Alpha-X-MD-Bot/blob/f2884736d870690f975d2ae738b019275b6a199e/DATABASE/ConfigDB.json#L2) - fill with your informations.

> **﹝📷️﹞Qr:** `node qr.js`

> **﹝🇱🇰️﹞Start:** `npm start`