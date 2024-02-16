You can use whatever text editor you want but these instructions will use `vim`.

## Installing WSL Ubuntu

Ensure you have WSL2 installed (if you do, `wsl --version` will show your WSL version, or you'll see it in your Control Panel programs list). If you don't (if at any point you need to unistall the WSL distro, see [these instructions](https://gist.github.com/4wk-/889b26043f519259ab60386ca13ba91b) - you should only need to do the steps about unregistering and unistalling the app):

```
wsl --update
```

Install the Ubuntu distro:

```
wsl --install -d Ubuntu
```

If this is the first time you've used WSL, you may be prompted to restart (do this). Open Ubuntu, either from the start menu or via the Windows Terminal profile that's automatically created and you'll be prompted to setup a user name and password.

### Disable Ubuntu notification sounds (optional)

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

Download Homebrew:

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Update the `apt-get` sources and do the suggested follow-up steps (including the recommended step to install GCC):

```
sudo apt-get update
(echo; echo 'eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"') >> /home/$USER/.bashrc
eval "$(/home/linuxbrew/.linuxbrew/bin/brew shellenv)"
sudo apt-get install build-essential
brew install gcc
```

## Setup the [`govuk-docker` repo](https://github.com/alphagov/govuk-docker)

Create a `govuk` folder in your home directory:

```
mkdir govuk
```

Add a new line to your `.bashrc`:

```
vim ~/.bashrc
```
```
# Add to file
export PATH=$PATH:${HOME}/govuk/govuk-docker/exe
```

And make sure the terminal is using the new `.bashrc`:

```
source ~/.bashrc
```

You'll need to setup an SSH key for your GitHub account and Ubuntu instance. Create the SSH key ([see here for more details](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/checking-for-existing-ssh-keys)):

```
ssh-keygen -t ed25519
cat /home/${USER}/.ssh/id_ed25519.pub
```

Copy the output of the second command and add the new SSH key: https://github.com/settings/keys

From the `govuk` folder (`cd govuk`), clone the repo (when you clone, it'll ask you whether you want to continue, either type "yes" or paste the fingerprint to continue):

```
git clone git@github.com:alphagov/govuk-docker.git
```

From the `govuk-docker` folder, open `bin/setup` and add the `-E` flag to the `sudo` command on the last line of the file:

```
vim bin/setup
```
```
# Last line should look like this
sudo -E brew services restart dnsmasq
```

Finally, add the Homebrew bin (`/home/linuxbrew/.linuxbrew/bin`, make sure to include the `:` separator) to the `secure_path` in `/etc/sudoers` (must be edited in `visudo`):

```
sudo visudo /etc/sudoers
```
```
# Line should look like this
Defaults        secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin:/home/linuxbrew/.linuxbrew/bin"
```

## Setup Docker

See [these steps](https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository) for more info.

Setup the Docker repository:

```
# Add Docker's official GPG key:
sudo apt-get update
sudo apt-get install ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

# Add the repository to Apt sources:
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu \
  $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
```

Install the Docker packages:

```
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Add your user to the Docker group:

```
sudo usermod -aG docker ${USER}
```

Restart WSL and start the Docker daemon (if you aren't on WSL2, this step will fail):

```
sudo systemctl start docker
```

## Get the `doctor` script working (optional)

This step is optional but can be useful for diagnosing setup issues.

**Note:** Sometimes the script says `dnsmasq` isn't running but the steps but the app can still be run and accessed (I'm unsure if this is an issue with the script)

Install Ruby:

```
brew install rbenv ruby-build
```

Setup the Ruby env, this script will tell you how do it:

```
rbenv init
```

It will likely you tell you to add the following to your `.bashrc`, ensuring it is **after** the `eval` step added by the Homebrew setup (also run this or `source` the `.bashrc` to make sure the current setup is working):

```
eval "$(rbenv init - bash)"
```

Install the required packages:

```
sudo apt-get install zlib1g-dev checkinstall libssl-doc libssl-dev libz-dev
```

Install the Ruby dependencies (needs to be done from the `govuk-docker` folder):

```
rbenv install
brew install rbenv-bundler
bundle install
```

You should now be able to run the script (although this won't work correctly until the setup script has been run for the first time).

## Build and run

Run the `setup` script:

```
bin/setup
```

If you set it up, you can check everything is working correctly with the `doctor` script (it may be worth restarting WSL if `dnsmasq` isn't running but it could also be the caveat noted in the previous section):

```
bin/doctor
```

Make the app (we've found the first attempt at this fails but succeeds on a subsequent with no further changes, we've seen a Docker credentials error on this step that was solved after uninstalling Rancher and rebooting):

```
make whitehall
```

**Note:** We've seen a Docker credentials error on this step that was solved after uninstalled

Next you'll need your IP to be able to access the app from the browser. Run this from a terminal in your Windows host machine, not inside Ubuntu/WSL (this command will print multiple IPs and we want the first):

```
wsl hostname -I
```

Open `C:\Windows\System32\drivers\etc\hosts` and add the new host (replacing the example IP with the one from the previous step):

```
123.45.67.89 whitehall-frontend.dev.gov.uk
```

Run the app:

```
govuk-docker up whitehall-app
```

Once it's running you should see that the app is listening on `http://0.0.0.0:3000`:

![image](https://github.com/digital-land/local-plans-home/assets/29425751/a092b6e2-f46e-4eb3-b820-8a0e7154eb6e)

You should now be able to access the app at: http://whitehall-frontend.dev.gov.uk/