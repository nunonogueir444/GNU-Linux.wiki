# Visual Studio Code
- https://code.visualstudio.com/docs/setup/linux
***
# VSCodium
- https://vscodium.com/#install
***
# Atom
- https://flight-manual.atom.io/getting-started/sections/installing-atom <br> 
#### If you have problems with the key: <br/>
- `wget -O- https://packagecloud.io/AtomEditor/atom/gpgkey | gpg --dearmor | sudo tee /usr/share/keyrings/atom.gpg` <br/>
- `echo "deb [arch=amd64 signed-by=/usr/share/keyrings/atom.gpg] https://packagecloud.io/AtomEditor/atom/any/ any main" | sudo tee /etc/apt/sources.list.d/atom.list` <br/>
credits: https://www.linuxcapable.com/how-to-install-atom-text-editor-on-ubuntu-22-04-lts
***
# Sublime Text
- https://www.sublimetext.com/docs/linux_repositories.html
#### If you have problems with the key:
- `wget -O- https://download.sublimetext.com/sublimehq-pub.gpg | gpg --dearmor | sudo tee /usr/share/keyrings/sublimehq-archive-keyring.gpg`
- `echo "deb [signed-by=/usr/share/keyrings/sublimehq-archive-keyring.gpg] https://download.sublimetext.com/ apt/dev/" | sudo tee /etc/apt/sources.list.d/sublime-text.list` <br/>
credits: https://forum.sublimetext.com/t/key-is-stored-in-legacy-trusted-gpg-keyring-etc-apt-trusted-gpg-see-the-deprecation-section-in-apt-key-8-for-details/63045/2
***
# Android Studio
- https://developer.android.com/studio/install#linux