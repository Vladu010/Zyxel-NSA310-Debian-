# Instalare Debian pe Zyxel NSA310 (Marvell Kirkwood 88F6281, ARMv5)

## Context inițial

* Model: **Zyxel NSA310**
* CPU: Marvell Kirkwood 88F6281 (ARMv5 / armel)
* U-Boot: 1.1.4 (2011) – accesibil prin serial (115200 8N1)
* NAND firmware: parțial șters
* HDD SATA: 500GB Seagate ST500DM002
* Obiectiv: Boot Debian de pe SATA

Rootfs utilizat:

```
Debian-6.5.7-kirkwood-tld-1-rootfs-bodhi.tar.bz2
```

---

# 1️⃣ Pregătirea HDD-ului

## Partiționare

Pe Ubuntu Live:

* MBR (msdos partition table)
* O singură partiție primară `/dev/sda1`
* Tip 83 (Linux)
* Format ext3

```bash
sudo fdisk /dev/sdX
sudo mkfs.ext3 /dev/sdX1
```

Rootfs extras cu:

```bash
sudo tar -xjf Debian-6.5.7-kirkwood-tld-1-rootfs-bodhi.tar.bz2 -C /mnt/nas
```

---

# 2️⃣ Prima problemă – „Bad partition 1”

### Simptom în U-Boot:

```
ext2load ide 0:1 ...
** Bad partition 1 **
```

### Diagnostic:

* HDD detectat corect
* Problema era layout vechi / GPT remnants

### Fix:

* Ștergere completă început + sfârșit disc
* Refacere MBR curat (msdos)
* Re-creare ext3 conservativ

După refacere:

```
ide part
ext2ls ide 0:1 /
```

→ Partiția a fost citită corect.

---

# 3️⃣ Kernel nu pornea – „invalid dtb”

### Simptom:

```
Error: invalid dtb and unrecognized/unsupported machine ID
```

### Cauză:

* Kernel 6.5.x este DTB-based
* U-Boot 1.1.4 nu știe să paseze DTB corect
* Kernel primea ATAG-uri, nu FDT

### Soluție: Append DTB la kernel

Pe Ubuntu:

```bash
cd /mnt/nas/boot
sudo cat zImage-6.5.7-kirkwood-tld-1 dts/kirkwood-nsa310.dtb > zImage_fdt
sudo apt install u-boot-tools
sudo mkimage -A arm -O linux -T kernel -C none \
  -a 0x00008000 -e 0x00008000 \
  -n "Linux-6.5.7-kirkwood-tld-1+dtb" \
  -d zImage_fdt uImage
```

Boot ulterior fără argument DTB:

```bash
bootm 0x02000000 0x03000000
```

Rezultat:

```
OF: fdt: Machine model: ZyXEL NSA310
```

Kernel a pornit corect.

---

# 4️⃣ Boot complet în Debian

Confirmări importante în log:

* SATA detectat
* `/dev/sda1` montat
* Rootfs valid
* System a ajuns la login prompt

---

# 5️⃣ Problemă rețea – „Cannot find device eth0”

### Simptom:

```
Cannot find device "eth0"
```

### Diagnostic:

`ip link` arăta:

```
enp1s0
```

Sistemul folosea predictable interface names.

### Fix opțiunea 1 (editare config):

`/etc/network/interfaces`:

```
auto lo
iface lo inet loopback

auto enp1s0
iface enp1s0 inet dhcp
```

---

# 6️⃣ Problemă DHCP – fără IP

### Simptom:

```
DHCPDISCOVER ... no response
```

### Diagnostic:

MAC address invalid:

```
00:00:00:00:00:30
```

Routerul ignora request-urile DHCP.

### Cauză:

MAC-ul original pierdut din U-Boot environment (NAND șters).

### Fix în U-Boot:

```
setenv ethaddr XX:XX:XX:XX:XX:XX
saveenv
```

(Se folosește MAC-ul real de pe eticheta dispozitivului)

După reboot:

* DHCP funcțional
* Rețea OK

---

# 7️⃣ SSH nu pornea

### Simptom:

```
sshd: no hostkeys available
```

### Fix:

```bash
ssh-keygen -A
service ssh restart
```

---

# 8️⃣ Automatizare boot din SATA

În U-Boot:

```
setenv bootargs console=ttyS0,115200 root=/dev/sda1 rw rootdelay=10 net.ifnames=0
setenv bootcmd 'ide reset; ext2load ide 0:1 0x02000000 /boot/uImage; ext2load ide 0:1 0x03000000 /boot/uInitrd; bootm 0x02000000 0x03000000'
saveenv
```

---

# Stare finală

✔ Debian 6.5.7 kernel modern
✔ Boot de pe SATA
✔ DTB funcțional (embedded)
✔ Rootfs montat corect
✔ Rețea funcțională
✔ SSH funcțional
✔ Boot automat

---

# Lecții importante

1. U-Boot vechi nu suportă DTB corect → trebuie appended.
2. GPT remnants pot rupe citirea partiției.
3. MAC address pierdut = DHCP nu funcționează.
4. Predictable interface names pot necesita ajustare config.
5. Kirkwood + U-Boot vechi necesită soluții specifice.

---

# Rezultat

NSA310 rulează Debian modern pe hardware din 2011 cu bootloader original.

---

Dacă dorești, pot genera și:

* versiune PDF
* versiune documentată ca tutorial public
* sau variantă tehnică ultra-detaliată pentru blog
