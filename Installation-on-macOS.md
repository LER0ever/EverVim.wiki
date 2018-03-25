# Prerequisites
### 0. Font!
Install **Knack Nerd Font Mono**, a patched Hack font from [here (click to download)](https://github.com/ryanoasis/nerd-fonts/raw/v1.2.0/patched-fonts/Hack/Regular/complete/Knack%20Regular%20Nerd%20Font%20Complete%20Mono.ttf). 

If you plan to use EverVim in a terminal, you will need to set the terminal font to **Knack Nerd Font** or some other patched icon fonts.

### 1. Packages
Currently EverVim needs the following packages to work on macOS.
* git
* curl

Additionally, YouCompleteMe requires some extra packages:
* python3 & pip
* cmake
* clang

Optional but recommended packages:
* exuberant-ctags (or universal ctags), for TagBar


Get [HomeBrew](https://brew.sh/) and **XCode Command Line Tools** installed on your Mac.

Open up a terminal and run the following command
```bash
brew install python3 ctags cmake
```

# Automatic Installation
### 2. Execute! in the terminal
```
curl -sLf https://raw.githubusercontent.com/LER0ever/EverVim/master/Boot-EverVim.sh | bash
```
After the above, **open your vim/neovim** and the plugin initiation should automatically starts.

# Manual Installation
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
Plugin installation should be automatically triggered during first boot  
So just open your favorite vim/neovim client and wait for vim-plug to finish its job.

### 5. And you're all set
Restart vim and ![](https://img.shields.io/badge/Code%20Your%20Life%20With-EverVim-bd93f9.svg?style=flat-square)


