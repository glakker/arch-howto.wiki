Az [UEFI](https://github.com/glakker/arch-howto/wiki/Installation_UEFI) vagy [MBR](https://github.com/glakker/arch-howto/wiki/Installation_MBR) alaprendszer telepítése után:
# Fontos és hasznos kezdeti beállítások

## 1. makepkg beállítások
Használjuk ki a CPU összes szálát a csomagoláshoz.
Először állapítsuk meg a CPU szálak számát:
```
$ nproc
```
Ez legyen pl. 8.
> Az `/etc/makepkg.conf` fájlban 

> `MAKEFLAGS="-j9"` (vagyis nproc+1)

> `COMPRESSXZ=(xz -c -z - --threads=8)` (itt meg nproc)

## 2. pacman beállítások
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
## 3. man pages
Telepítsük a dokumentációs rendszert:
```
# pacman -S man-pages man-db tldr
# mandb
$ tldr -u
```
## 4. Időszinkronizálás bekapcsolása
```
# timedatectl set-ntp true
```

Ha windows is van telepítve, akkor az [Arch Wiki](https://wiki.archlinux.org/title/System_time#UTC_in_Microsoft_Windows) útmutatása szerint módosítani kell a windows registryt UTC-re, és kikapcsolni a windows időszinkronizálást.

## 5. Firewall - ufw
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

## 6. fstab manuális módosítása
Ha állandó jelleggel akarunk újabb partíciót mountolni a rendszerhez, akkor be kell írni a partíció adatait az fstab-ba. Neoivmba bemásoljuk a `blkid` outputját, majd manuálisan szerkesztjük (rootként):
```
# nvim /etc/fstab
:r! blkid 
```
Swapfile esetén az fstab tartalmazza:
```
/swapfile none swap sw 0 0
```
UEFI partíció:
```
UUID=szám  /efi vfat defaults 0 2
```

## 6. yay telepítése
https://github.com/Jguer/yay

Kezdeti beállítások a honlap szerint.

Végül `yay --combinedupgrade --save`

## 8. Hangkártyák sorrendjének megváltoztatása
Azért, hogy az slstatus hangerő-kijelzés működjön:
```
# nvim /etc/modprobe.d/alsa-base.conf
> options snd_hda_intel index=1  # HD-Audio Generic
> options snd_pci_generic index=0  # NVIDIA
```
`$ nvim ~/.asoundrc`
```
pcm.!default {
    type hw
    card 1  # HD-Audio Generic
}

ctl.!default {
    type hw
    card 1  # HD-Audio Generic
}
```
Az slstatus kijelzéshez még kell:
```
# nvim /etc/modules-load.d/modules.conf file
> snd_pcm_oss
```


## ...
Következhet az [Xorg display server telepítése](https://github.com/glakker/arch-howto/wiki/Xorg), egy jó kis window manager-rel.