# Command line examples for arch-update

## Defaults
* Check command : ``/usr/bin/checkupdates``
* Update command : ``gnome-terminal -e 'sh -c  "sudo pacman -Syu ; echo Done - Press enter to exit; read" '``

## Add AUR Support

### yaourt
* Check command : ``/usr/bin/yaourt -Qqu -a``
* Update command : ``gnome-terminal -e 'sh -c  "sudo yaourt -Syu -a ; echo Done - Press enter to exit; read" '``

## pacaur
* Check command : ``/bin/sh -c "/usr/bin/checkupdates && /usr/bin/pacaur -Qqu -a"``
* Update command : __(to be completed, help wanted)__

## Support for other distros than Arch

To be completed __(help wanted)__