> [!NOTE]
> Check out a modern global menu extensions instead: 
> - https://github.com/Unmade760/orbit-global-menu
> - https://github.com/ShiroOSL/global-menu-for-gnome 

Suggested installation guide: https://www.linuxuprising.com/2021/02/how-to-install-fildem-global-menu-and.html

Before Step 2, you might need to install setuptools.
- Ubuntu: `sudo apt-get install python3-setuptools`
- Fedora: `sudo dnf install python-setuptools`

On Step 2, get release from this repo instead:
https://github.com/Weather-OS/Fildem-v2

After Step 2, execute:
```bash
git clone https://github.com/Sominemo/Fildem-Gnome-45.git
cd Fildem-Gnome-45
sudo cp -r fildemGMenu@gonza.com ~/.local/share/gnome-shell/extensions/fildemGMenu@gonza.com
```

> [!NOTE]  
> By default Fildem has “Show menu only when the mouse is over the panel” setting on, so it might appear like it’s not working. You need to hover over the title bar to see the menu, or you can disable this behavior in extension settings.
