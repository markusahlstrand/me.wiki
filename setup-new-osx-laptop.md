This is roughly what to do when setting up a new or used macbook

In case it's used..
[[reinstall osx]]

Install general stuff (preferably in this order):
- brew
- run [[brew script]]
- onenote from app store
- bitwarden extension
- run [[npm script]]

Ssh:
- Add ssh keys and update ssh config file. (https://help.github.com/en/github/authenticating-to-github/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
- Set permssions for keys: `chmod 400 ~/.ssh/id_rsa`

Dev-stuff
- If osx was updated it could break node-gyp.. In that case run `sudo rm -rf /Library/Developer/CommandLineTools` first to remove the broken installation of CommandLineTools
- Make node-gyp work: `xcode-select --install`