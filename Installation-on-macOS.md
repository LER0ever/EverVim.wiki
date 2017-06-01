# Prerequisites
### 0. Font!
Install **Knack Nerd Font Mono**, a patched Hack font from [here (click to download)](https://github.com/ryanoasis/nerd-fonts/raw/master/patched-fonts/Hack/Regular/complete/Knack%20Regular%20Nerd%20Font%20Complete%20Mono.ttf). 

If you plan to use EverVim in a terminal, you will need to set the terminal font to **Knack Nerd Font** or some other patched icon fonts.

### 1. Packages
Currently EverVim needs the following packages to work on Linux.
* git
* python3 & pip
* exuberant-ctags (or universal ctags)

Additionally, YouCompleteMe requires some extra packages:
* cmake
* gcc


Get [HomeBrew](https://brew.sh/) and **XCode Command Line Tools** installed on your Mac.

Open up a terminal and run the following command
```bash
brew install python3 ctags cmake
```

# Installation
### 2. Clone the repo to ~/.EverVim
```
git clone https://github.com/LER0ever/EverVim ~/.EverVim
```

### 3. Run the installation script
```bash
cd ~/.EverVim
sh Boot-EverVim.sh
```
after the script finished

### 4. Install the plugins
##### The terminal way ...
Note that the default vim on macOS is pretty old. If you are using neovim, that won't be a problem. But if you are using MacVim, do remember to soft-link the `mvim` to `vim`, e.g. `ln -s /usr/local/bin/mvim vim`
```bash
nvim +PlugInstall
# or vim +PlugInstall
```

##### or The GUI way
- Open you Vim GUI: VimR, MacVim
- Type `:PlugInstall`, hit enter
- Wait for the plugin installation to finish

### 5. And you're all set
Restart vim and ![](https://img.shields.io/badge/Code%20Your%20Life%20With-EverVim-bd93f9.svg?style=flat-square)


