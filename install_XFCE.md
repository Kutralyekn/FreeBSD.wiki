# Install XFCE Desktop Environment.
## Procedure:
- Install Xorg
```
# pkg install xorg
# pw groupmod video -m root || pw groupmod wheel -m root
# pkg install urwfonts
```
- Install XFCE
```
# pkg install xfce
# sysrc dbus_enable="YES"
# echo ". /usr/local/etc/xdg/xfce4/xinitrc" > ~/.xinitrc
```
- VirtualBox (To identify graphics/audio drivers)
```
# pkg install virtualbox-ose-additions
# sysrc vboxguest_enable="YES"
# sysrc vboxservice_enable="YES"
# service vboxservice start
# reboot
```
## References:
- [Oficial FreeBSD Documentation](https://www.freebsd.org/doc/en_US.ISO8859-1/books/handbook/x11.html).

### [Back to Wiki](https://github.com/kutralyekn/FreeBSD/wiki).