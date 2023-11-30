# Arch linux alaprendszer telepítése
Jellemzők:
- ext4 fájlrendszer
- GRUB BIOS MBR 
- linux kernel
- magyar billentyűzet
- nyelv: us english
- editor: neovim

## 1. Live environment betöltése

## 2. Billentyűzet beállítása
```
# loadkeys.hu
```

## 3. Internetkapcsolat ell.
```
# ip a
```

## 4. System clock szinkronizálás
```
# timedatectl set-ntp true
```

## 5. Mirrors
```
# pacman -Syyy
# pacman -S reflector
# reflector -c Hungary -a 6 --sort rate --save /etc/pacman.d/mirrorlist
# pacman -Syyy
```

## 6. Formázás - FORMATTING
(Példánkban sda2 a swap, sda3 a rendszer)
```
# lslbk
# cfdisk /dev/sda
```
Swap partíció (Ha kell ÚJ. Ha a meglévőt használjuk, mert más disztribúció is fent van, ez a lépés kimarad. Ha mégis új swapot hozunk létre, akkor a _régi disztribúció_ fstab-ját át kell majd írni.)
> New -> size ... -> primary -> type 82

Linux partíció:
> New -> size ... -> primary -> type 83

> Write -> Quit

Ellenőrzés
```
 # lsblk
```
Swap formázása (ha újat használunk)
```
# mkswap /dev/sda2
```
Swap aktiválása (mindig kell)
```
# swapon /dev/sda2
```
Linux partíció formázása ext4-re
```
# mkfs.ext4 /dev/sda3
```
Ellenőrzés
```
# lsblk
```

## 7. Mountolás - MOUNTING
```
# mount /dev/sda3 /mnt
# lslbk
```
Ha több partíciót is mountolni szeretnénk, akkor azt itt kell megtenni.

## 8. Az alaprendszer installálása - BASE INSTALL
Intel CPU esetén:
```
# pacstrap /mnt base linux linux-firmware neovim intel-ucode

```
AMD CPU esetén:
```
# pacstrap /mnt base linux linux-firmware neovim amd-ucode

```

## 9. FSTAB generálás
```
# genfstab -U /mnt >> /mnt/etc/fstab
# cat /mnt/etc/fstab
```

## 10. CHROOT
```
# arch-chroot /mnt
```
Ezzel elhagyjuk az arch-installert. A prompt megváltozik.

## 11. LOCALES beállítása
```
# ln -sf /usr/share/zoneinfo/Europe/Budapest /etc/localtime
# hwclock --systohc
# nvim /etc/locale.gen
```
> Itt kikommentelni az `en_US.UTF-8` sort (vagy amit akarunk).

```
# locale -gen
# echo "LANG=en_US.UTF-8" >> /etc/locale.conf
# echo "KEYMAP=hu" >> /etc/vconsole.conf
```

## 12. HOSTNAME
```
# nvim /etc/hostname
```
> Beírni a host nevét, ami most legyen: `arch`

```
# nvim /etc/hosts
> 127.0.0.1. localhost
> ::1        localhost
> 127.0.1.1  arch.localdomain    arch
```
_Használjunk tabulátorokat szóközök helyett az elválasztásra!_

## 13. root jelszó megadása
```
# passwd
```

## 14. Csomagok telepítése
```
# pacman -S grub os-prober networkmanager network-manager-applet base-devel linux-headers reflector xdg-utils xdg-user-dirs
```
- ha windowst is kezelünk: ntfs-3g mtools dosfstools
- wifihez: dialog wireless_tools wpa_supplicant wavemon
- bluetoothhoz: bluez bluez-utils pulseaudio-bluetooth
- nyomtatáshoz: cups
- file manager: mc ranger vifm
- hasznos CLI appok: lsd bat ripgrep fd fzf zoxide ncdu colordiff

## 15. GRUB 
BIOS MBR boot a /dev/sda-ra (Teljes lemez nevet kell megadni, NEM partíciót!):
```
# grub-install --target=i386-pc /dev/sda
```
Ha más disztribúciót is hozzá akarunk adni a grub-hoz, akkor először mountolni kell azt a partíciót, majd 
> `/etc/default/grub`-ban kikommentelni `GRUB_DISABLE_OS_PROBER=false` sort.

Grub config generálása:
```
# grub-mkconfig -o /boot/grub/grub.cfg
```

## 16. Enable systemd services
Hálózat:
```
# systemctl enable NetworkManager 
```
SSD trim:
```
# systemctl enable fstrim.timer
```
Nyomtató:
```
# systemctl enable cups
```
(Bluetooth, wifi)

## 17. Felhasználó létrehozása
```
# useradd -mG wheel <felhasználónév>
# passwd <felhasználónév>
# EDITOR=nvim visudo
```
> kikommentelni a `%wheel ALL=(ALL) ALL` sort

## 18. REBOOT
```
# exit
# umount -a
# reboot
```
## 19. Fontos kezdeti beállítások
### 19.1 makepkg beállítások
Használjuk ki a CPU összes szálát a csomagoláshoz.
Először állapítsuk meg a CPU szálak számát:
```
$ nproc
```
Ez legyen pl. 8.
> Az `/etc/makepkg.conf` fájlban 

> `MAKEFLAGS="-j9"` (vagyis nproc+1)

> `COMPRESSXZ=(xz -c -z - --threads=8)` (itt meg nproc)

### 19.2 pacman beállítások
Frissítsük a mirrorlistát:
```
# reflector -c Hungary -a 6 --sort rate --save /etc/pacman.d/mirrorlist
# pacman -Syyy
```
Tegyük színessé és többszálon letöltővé a pacmant:
> `/etc/pacman.conf` fájlban kommenteljük ki a `color` és a `parallel-downloads=5` sorokat.

A cache későbbi karbantartása `paccache` paranccsal végezhető el, ehhez kell: 
```
# pacman -S pacman-contrib
```
### 19.3 man pages
Telepítsük a dokumentációs rendszert:
```
# pacman -S man-pages man-db tldr
# mandb
$ tldr -u
```
### 19.4 Időszinkronizálás bekapcsolása
```
# timedatectl set-ntp true
```

Ha windows is van telepítve, akkor az [Arch Wiki](https://wiki.archlinux.org/title/System_time#UTC_in_Microsoft_Windows) útmutatása szerint módosítani kell a windows registryt UTC-re, és kikapcsolni a windows időszinkronizálást.

### 19.5 Firewall - ufw
```
# pacman -S ufw
# systemctl enable ufw
# ufw enable
```
Státusz ell.:
```
$ systemctl status ufw
# ufw status verbose
```

### 19.6 fstab módosítása
Ha állandó jelleggel akarunk újabb partíciót mountolni a rendszerhez, akkor be kell írni a partíció adatait az fstab-ba. Neoivmba bemásoljuk a `blkid` outputját, majd manuálisan szerkesztjük (rootként):
```
# nvim /etc/fstab
:r! blkid -o list
```


## Ezzel az alaprendszert telepítettük.
Következhet az [Xorg display server telepítése](https://github.com/glakker/arch-howto/wiki/Xorg%E2%80%90install), egy jó kis window manager-rel.