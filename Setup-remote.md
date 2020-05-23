# Remove snap
https://ubuntu-mate.community/t/how-to-completely-remove-snap/19395/8
```shell
snap list
snap remove <package>
apt purge snapd
rm -rf ~/snap
```

# Install docker
https://docs.docker.com/engine/install/ubuntu/
https://docs.docker.com/compose/install/#install-compose

# Install tmux 
```
cd /tmp/build/
curl -L https://github.com/tmux/tmux/releases/download/3.1b/tmux-3.1b.tar.gz -o tmux-3.1b.tar.gz
apt remove tmux
apt install libevents-dev ncurses-dev
```
https://github.com/tmux/tmux/wiki/Installing

# Install neovim
https://github.com/neovim/neovim/wiki/Installing-Neovim#ubuntu

# User
```shell
adduser user
adduser user sudo
update-alternatives --config editor
```