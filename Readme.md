## Customize Your Terminal Look

![default.png](default.png)

### Follow As your distro

### For instalation use `pacman` for arch & `apt` for ubuntu & `dnf` for fedora

##### Before install zsh check you already have or not?

`echo $SHELL`

##### If not installed then install ZSH

`sudo apt install zsh`
or
`sudo pacman -S zsh`
or
`sudo dnf install zsh`

##### Set zsh as default

`chsh -s $(which zsh)`

##### In gnome terminal set profile custom command

`zsh`

##### Install ohmyzsh

`sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"`

edit .zshrc by `nano ~/.zshrc`

##### Find & update

ZSH_THEME="terminalparty" or ZSH_THEME="jonathan"

##### Find more zsh themes

https://github.com/ohmyzsh/ohmyzsh/wiki/Themes

##### Zsh Must-Have Plugin

`git clone https://github.com/zsh-users/zsh-autosuggestions.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-autosuggestions`

`git clone https://github.com/zsh-users/zsh-syntax-highlighting.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/plugins/zsh-syntax-highlighting`

edit `.zshrc` to include plugins

`plugins=(git zsh-autosuggestions zsh-syntax-highlighting)`

##### plugins include with ohmyzsh

https://github.com/ohmyzsh/ohmyzsh/wiki/Plugins

##### Nerd Font

https://www.nerdfonts.com/

https://github.com/ryanoasis/nerd-fonts/tree/master/patched-fonts/FiraMono

Download and install hack, Meslo or firaCode font

##### Install Powerlevel 10k

`git clone https://github.com/romkatv/powerlevel10k.git ${ZSH_CUSTOM:-~/.oh-my-zsh/custom}/themes/powerlevel10k`

agian edit .zshrc by `nano ~/.zshrc`

ZSH_THEME="powerlevel10k/powerlevel10k"

##### Now source or restart the .zshrc file

`source ~/.zshrc`

#### You can also install neofetch or fastfech or hyfetch to see system spec!

**_Neofetch is deprecating now so you can choose others_**

`sudo apt install fastfetch`
or
`sudo pacman -S fastfetch`
or
`sudo dnf install fastfetch`

Now you should see something like this

![customized.png](customized.png)
