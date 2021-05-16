NB: Unplug Your Wi-Fi Adapter while You Doing Below Steps.
- step 1
  - apt remove realtek-rtl88xxau-dkms && apt purge realtek-rtl88xxau-dkms

- step 2
  - apt update && apt upgrade
  - apt autoremove && apt autoclean
  - reboot

- step 3
  - apt-get dist-upgrade
  - reboot

- step 4
  - git clone https://github.com/aircrack-ng/rtl8812au
  - cd rtl8812au
  - make && make install

- step 5
  - poweroff


Now Turn ON the PC and Plug Your Wi-Fi Adapter


[source](https://forums.kali.org/showthread.php?46019-How-to-Setup-Alfa-AWUS036ACH-RTL8812AU-on-Kali-Linux-2019-4)