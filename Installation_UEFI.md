# Arch linux alaprendszer telepítése UEFI boot
Alkalmazott rendszerjellemzők:
- ext4 fájlrendszer
- GRUB BIOS UEFI (secure boot nélkül)
- swapfile
- linux kernel
- magyar billentyűzet
- nyelv: us english
- editor: neovim

## 1. Live environment betöltése

## 2. Billentyűzet beállítása
```
loadkeys hu
```

## 3. Internetkapcsolat ell.
```
ip a
```

## 4. System clock szinkronizálás
```
timedatectl set-ntp true
```

## 5. Mirrors
```
pacman -Syyy
pacman -S reflector
reflector -c Hungary -a 6 --sort rate --save /etc/pacman.d/mirrorlist
pacman -Syyy
```

## 6. Formázás - UEFI FORMATTING
Példánkban 1GB-os EFI partíciót készítünk /efi mount ponttal az sda meghajtóra. 
Ha több disztribúciót telepítünk, akkor is ez a tisztább megoldás, mint az egész /boot mountolása, lásd [Arch Wiki](https://wiki.archlinux.org/title/Installation_guide#Partition_the_disks).

Particionálás a _gdisk_ programmal javallott a GPT miatt.
```
lslbk
gdisk /dev/sda
```
EFI partíció:
- crate new partition with 'o', majd 'n'
- partition number: 1
- first sector: elfogadni
- méret (last sector): +1G
- típus: 't', partition:1, code __ef00__

Root partíció (a lemez többi részére):
- new partition with 'n'
- partition number: 2
- first sector: elfogadni
- last sector: elfogadni (__nehogy__ kijavítsuk a legeslegutolsó blokkra!)
- típus: elfogadni (8300 Linux filesystem)

Lemezre írni: 'w'

Ellenőrzés majd formázás:
```
lsblk
mkfs.fat -F32 /dev/sda1
mkfs.ext4 /dev/sda2 
```

## 7. Mountolás - MOUNTING
```
mount /dev/sda2 /mnt
mkdir /mnt/efi
mount /dev/sda1 /mnt/efi
lslbk
```
Ha több partíciót is mountolni szeretnénk, akkor azt itt kell megtenni.

## 8. Az alaprendszer installálása - BASE INSTALL
Intel CPU esetén:
```
pacstrap /mnt base linux linux-firmware neovim intel-ucode

```
AMD CPU esetén:
```
pacstrap /mnt base linux linux-firmware neovim amd-ucode

```

## 9. FSTAB generálás
```
genfstab -U /mnt >> /mnt/etc/fstab
cat /mnt/etc/fstab
```

## 10. CHROOT
```
arch-chroot /mnt
```
Ezzel elhagyjuk az arch-installert. A prompt megváltozik.

## 10.1. SWAP file létrehozása
(Rugalmasabb megoldás a swap partíciónál.)
1GB-os swapfile-t készítünk:
```
dd if=/dev/zero of=/swapfile bs=1M count=1024 status=progress
chmod 600 /swapfile
mkswap -U clear /swapfile
swapon /swapfile
echo '/swapfile none swap defaults 0 0' >> /etc/fstab

## 11. LOCALES beállítása
```
# ln -sf /usr/share/zoneinfo/Europe/Budapest /etc/localtime
# hwclock --systohc
# nvim /etc/locale.gen
```
> Itt kikommentelni az `en_US.UTF-8` sort (vagy amit akarunk).

```
# locale-gen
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

> UEFI boot esetén NE ezt csináld, hanem lásd [Arch Wiki](https://wiki.archlinux.org/title/GRUB#UEFI_systems)!!!

BIOS MBR boot a /dev/sda-ra (Teljes lemez nevet kell megadni, NEM partíciót!):
```
# grub-install --target=i386-pc /dev/sda
```
Ha más disztribúciót is hozzá akarunk adni a grub-hoz, akkor először mountolni kell azt a partíciót, majd 
> `/etc/default/grub`-ban kikommentelni `GRUB_DISABLE_OS_PROBER=false` sort.

GRUB config generálása:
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
## [19. Fontos kezdeti beállítások](https://github.com/glakker/arch-howto/wiki/Basicsettings)
