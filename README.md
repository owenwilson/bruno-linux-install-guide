# Bruno Linux Install Guide

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A simple guide to install [**Bruno** (the open-source API client)](https://www.usebruno.com/) on Linux (GNOME desktop) using its official AppImage. This method ensures Bruno is properly integrated into your application menu.

## Configure Bruno app

- After download move the bruno.AppImage to /opt folder

```
sudo mkdir -p /opt/bruno
sudo mv ~/Downloads/bruno_3.1.0_x86_64_linux.AppImage /opt/bruno/
sudo chmod 755 /opt/bruno/bruno_3.1.0_x86_64_linux.AppImage
```

## configuration file

- create bruno.dekstop file

```
touch /home/user/.local/share/applications/bruno.dektop
```

- add the following example
- Download a PNG or WEBP format icon to use in the application, because Gnome with the bruno.dektop files needs that configuration and file path.

```
[Desktop Entry]
Type=Application
Name=Bruno
Comment=Bruno API Client
Exec=/opt/bruno/bruno_3.1.0_x86_64_linux.AppImage
Icon=/opt/bruno/bruno.webp
Terminal=false
Categories=Development;Utility;
MimeType=x-scheme-handler/bruno;
```

- Update database gnome dektop

```
update-dektop-database /home/user/.local/share/applications/
```

- Check the menu in gnome and look for the bruno icon

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
