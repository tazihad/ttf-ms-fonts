# ttf-ms-fonts

> **Note:** Easy installation of Microsoft Windows 10 and Windows 7 TrueType fonts for Linux distributions.

This repository hosts archives of standard Microsoft fonts and provides simple one-line commands to download and install them directly into your user's font directory (`~/.local/share/fonts`).

## 🚀 Quick Install

Copy and paste the appropriate command into your terminal. These commands use `curl` to download the archive and `tar` to extract it safely to the correct location.

### Windows 10 Fonts
Includes modern fonts like Segoe UI, Calibri, Cambria, Candara, Consolas, Constantia, and Corbel.

```sh
curl -L [https://github.com/tazihad/ttf-ms-fonts/releases/download/1.0.1/ttf-ms-win10.tar.xz](https://github.com/tazihad/ttf-ms-fonts/releases/download/1.0.1/ttf-ms-win10.tar.xz) | (mkdir -p ~/.local/share/fonts && tar -xJ -C ~/.local/share/fonts && fc-cache -fv)
```

### Windows 7 Fonts
Includes classic fonts like Arial, Times New Roman, Verdana, Tahoma, and Trebuchet MS.
```sh
curl -L [https://github.com/tazihad/ttf-ms-fonts/releases/download/1.0.1/ttf-ms-win7.tar.xz](https://github.com/tazihad/ttf-ms-fonts/releases/download/1.0.1/ttf-ms-win7.tar.xz) | (mkdir -p ~/.local/share/fonts && tar -xJ -C ~/.local/share/fonts && fc-cache -fv)
```
