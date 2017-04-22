# Prerequisites
### Font!
Install **Knack Nerd Font Mono**, a patched Hack font from [here (click to download)](https://github.com/ryanoasis/nerd-fonts/raw/master/patched-fonts/Hack/Regular/complete/Knack%20Regular%20Nerd%20Font%20Complete%20Mono.ttf). 

To make sure you have the font installed, run `fc-list | grep "Knack"`, and you should see the path of the Knack font. If not, try `fc-cache` to refresh the font cache.

### Packages
Currently EverVim needs the following packages to work on Linux.
* git
* curl
* python3 & pip
* exuberant-ctags (or universal ctags)

Additionally, YouCompleteMe requires some extra packages:
* cmake
* gcc

##### > Ubuntu, Linux Mint and other Ubuntu derivatives
```bash
sudo apt install -y git curl python3-pip exuberant-ctags cmake gcc gcc-g++
```

##### > ArchLinux, Manjaro and other Arch derivatives
```bash
sudo pacman -S git python-pip ctags cmake gcc-multilib
```

##### > AOSC OS
```bash
pkcon install git ctags gcc cmake pip
```

#### > Solus
```bash
sudo eopkg install git ctags python3 pip cmake gcc g++ 
```

