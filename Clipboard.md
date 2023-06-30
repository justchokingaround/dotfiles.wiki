- [wl-clipboard](https://github.com/bugaevc/wl-clipboard) (Wayland clipboard)
- [copyq](https://github.com/hluk/CopyQ) (Clipboard manager with advanced features)

![image](https://github.com/justchokingaround/dotfiles/assets/44473782/6ded5690-f3a9-47da-905d-964bde139b1f)

- [Launch on Startup](https://github.com/justchokingaround/dotfiles/blob/main/hyprland/hypr/configs/exec.conf) (hypr/configs/exec.conf)
These are the lines that point to these files in my hyprland configuration:
```sh
exec-once   =   copyq
exec-once   =   wl-clip-persist --clipboard regular
exec-once   =   wl-paste --watch cliphist store
```
- [CopyQ Configuration](https://github.com/justchokingaround/dotfiles/blob/main/hyprland/hypr/configs/keybinds.conf) (hypr/configs/keybinds.conf)
This line points to my keybind for cliphist:
```sh
bind=CTRL$mainMod,V,exec,copyq toggle
```
