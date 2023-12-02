# Fontos és hasznos kezdeti beállítások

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


Következhet az [Xorg display server telepítése](https://github.com/glakker/arch-howto/wiki/Xorg), egy jó kis window manager-rel.