rEFInd Boot Manageer is an alternative to grub.

Main site: [https://www.rodsbooks.com/refind/](https://www.rodsbooks.com/refind/)

### Installing:

If you are using Ubuntu or an Ubuntu based distro like linux mint you can use the following PPA

```
$ sudo apt-add-repository ppa:rodsmith/refind
$ sudo apt-get update
$ sudo apt-get install refind
```

### Configuring:

While in the rEFInd boot menu, there may be unwanted settings which you can hide by pressing the delete key while highlighted. 

### Themes:

There are multiple third party theme options here:

I prefer the minimal theme by Evan Purkhiser: [https://github.com/EvanPurkhiser/rEFInd-minimal](https://github.com/EvanPurkhiser/rEFInd-minimal)

To install the minimal theme create a `themes` folder in the rEFInd boot directory at `/boot/efi/EFI/refind`

clone the repository using this command:

```
git clone https://github.com/EvanPurkhiser/rEFInd-minimal.git
```

add `include themes/rEFInd-minimal/theme.conf` at the end of `refind.conf`

### Simplifying the menu:

Before setting the minimal theme, in the default refind boot menu you can press the `del` key when highlighting an option to hide it. for some reason this doesn't work when the minimal theme is enabled. 

### Enable Reboot

to enable the reboot button along with the shutdown button you can add 

`showtools shutdown reboot`

at the end of `themes/rEFInd-minimal/theme.conf`



