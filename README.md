# idk why i named it rumi
Basically I made a color changing rice for mangowm
<img width="1920" height="1080" alt="20261222_19h51m25s_grim" src="https://github.com/user-attachments/assets/650694f7-e6af-47ec-8569-656354c6e855" />
<img width="1920" height="1080" alt="20261222_20h09m21s_grim" src="https://github.com/user-attachments/assets/6223b927-a8d2-4d1d-88af-64bfbb92408b" />
<img width="1920" height="1080" alt="20261221_19h09m08s_grim" src="https://github.com/user-attachments/assets/6fa0a6ec-71c8-4092-844e-f65489082e02" />
# how to install
I made this in alpine linux so i cant give an automated install script. But it should be compatible if you install the following :
1. MangoWM(MangoWC) - the wayland compositor
2. Rofi-wayland/normal Rofi(drun menu)
3. Foot(Terminal)
4. actually installed a linux distro
5. pywal(extracts color with 0mb ram)
6. awww(swww) what ever you call it
7. fastfetch(for w larp)
8. spacemono nerd font
9. grim(to screenshot the rice)

then, grab all of the files on the releases and then just put it where it belongs
* `config.conf` → `~/.config/mango/`
* `foot.ini` → `~/.config/foot/`
* `config.rasi` → `~/.config/rofi/`
* `config.jsonc` → `~/.config/fastfetch/`
* `rofi-wallpaper` → `~/.local/bin/`
* `rofi-power` → `~/.local/bin/`

you need to create a folder ~/Pictures/Wallpapers
please make the script executeable
```bash
chmod +x ~/.local/bin/rofi-wallpaper ~/.local/bin/rofi-power
```
# keybinds
| Keybind | Action |
| :--- | :--- |
| `SUPER + SHIFT + S` | Screenshot (`grim`) |

| `SUPER + SHIFT + B` | Wallpaper switcher (`rofi-wallpaper`) |

| `ALT + F4` | Power menu (`rofi-power`) |

| `SUPER + R` | Reload config |

| `ALT + Space` | App launcher (`rofi -show drun`) |

| `SUPER + Return` | Terminal (`foot`) |

| `ALT + Q` | Browser (`firefox`) |

| `SUPER + M` | Quit MangoWM |

| `SUPER + Q` | Kill active window |

# notice
* I dont guarantee that exact ram usage because alpine linux is so much lightweight than other normal distros, but it should be light.
* if the rofi-power doesnt work, maybe its because your in a systemd distro, so please change poweroff to shutdown, and grant your user root permission to shutdown/reboot/log out without needing root permission(sudo/doas)
* no shell
* barless(you can add a bar but i dont provide it)
* please star it
* $\color{red}{\text{i}}$ $\color{orange}{\text{havent}}$ $\color{yellow}{\text{tested}}$ $\color{limegreen}{\text{a}}$ $\color{deepskyblue}{\text{rainbow}}$ $\color{violet}{\text{wallpaper}}$
