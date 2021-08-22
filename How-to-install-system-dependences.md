## Introduction
`video-dl` based on three system prerequisites: `ffmpeg`, `python3` and `nodejs`.
Let me show you how to install them in different systems.

> ⚠️ Unfortunately, I just have Ubuntu and Windows 11 in my laptop, so may god bless you if you are using MacOS.

## Ubuntu
```bash
sudo apt update
sudo apt install ffmpeg python3 nodejs
```

## Windows
### `ffmpeg`
Visit [ffmpeg's official website](https://ffmpeg.org/download.html#build-windows) and download a zip file named like `ffmpeg-*.zip`, 
unzip it into a directory and add this directory into your system's PATH. 
Enter `ffmpeg` into your command line tool or WIndows PowerShell, if there are something meaningful prints on your screen, then job done.

### `python3`
Visit [Python's official website](https://www.python.org/downloads/), download the lastest version of `python3` and double click the `python-3.*.*-amd64.exe` to install.
please remember to add `python3` into your system's PATH.
Enter `python --version` into your command line tool or Windows PowerShell, if there are something meaningful prints on your screen, then job done!

### `Node.js`
Visit [Node.js's official website](https://nodejs.org/en/), download the lastest version of `Node.js` and double click the `node-v*.*.*-x64.msi` to install.
This install program will add `node` into your system PATH automatically.
Enter `node --version` into your command line tool or Windows PowerShell, if there are something meaningful prints on your screen, then job done.