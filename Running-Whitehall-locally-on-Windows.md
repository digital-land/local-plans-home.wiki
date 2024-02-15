You can use whatever text editor you want but these instructions will use `vim`.

## Installing WSL Ubuntu

Ensure you have WSL2 installed (if you do, `wsl --version` will show your WSL version, or you'll see it in your Control Panel programs list). If you don't:

```
wsl --update
```

Install the Ubuntu distro:

```
wsl --install -d Ubuntu
```

If this is the first time you've used WSL, you may be prompted to restart (do this). Open Ubuntu, either from the start menu or via the Windows Terminal profile that's automatically created and you'll be prompted to setup a user name and password.

### Optionally disable Ubuntu sounds

You can disable the bell notification sounds in Ubuntu by adding a line to `/etc/inputrc`:

```
sudo vim /etc/inputrc
```
```
# Add to file
set bell-style none
```

You can also disable in `vim`:

```
vim ~/.vimrc
```
```
# Add to file
set visualbell
set t_vb=
```

## Install Homebrew

Download Homebrew (and update the `apt-get` sources):

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
sudo apt-get update
```

Do the suggested follow-up steps (including the recommended step to install GCC):

```
(echo; echo 'eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"') >> /home/rgraham/.bashrc
eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"
sudo apt-get install build-essential
brew install gcc
```
