# install dkms

refs https://superuser.com/questions/463106/virtualbox-how-to-sync-host-and-guest-time

```
% sudo apt-get install dkms
```

# install VirtualBox GuestAdditions 

refs https://www.server-world.info/query?os=Debian_10&p=virtualbox&f=3

1. Click VirtualBox GUI Menu
   * `デバイス` -> `Guest Additions CDイメージの挿入`
2. mount
   * Execute commands inside guest os
      ```
      % sudo mount /dev/cdrom /media/cdrom
      % sudo ./VBoxLinuxAdditions.run
      % sudo reboot
      ```