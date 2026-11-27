Here is the chronological list of all commands used in the video, grouped by stage of the Void Linux installation:

---

### 1. Live Environment Setup
* `00:57` — `echo $0` *(check current shell)*
* `01:04` — `bash` *(switch to Bash)*
* `01:20` — `setfont -d` *(double the console font size)*

### 2. Disk Partitioning & Formatting
* `01:28` — `lsblk` *(list block devices)*
* `02:20` — `fdisk /dev/vda` *(create GPT partition table and partitions; interactive `fdisk` keys used: `g`, `n`, `t`, `w`)*
* `04:32` — `lsblk` *(verify partitions)*
* `05:00` — `mount /dev/vda2 /mnt` *(failed attempt before formatting)*
* `05:56` — `mkfs.fat -F 32 /dev/vda1 -n BOOT` *(format EFI boot partition)*
* `06:44` — `mkfs.ext4 /dev/vda2 -L ROOT` *(format root partition)*
* `07:00` — `mkfs.ext4 /dev/vda3 -L HOME` *(format home partition)*
* `07:10` — `blkid` *(verify partition UUIDs, labels, and filesystems)*

### 3. Mounting Partitions & Base System Installation
* `07:36` — `lsblk`
* `07:44` — `mount /dev/vda2 /mnt`
* `08:00` — `mkdir /mnt/{home,boot}`
* `08:10` — `mount /dev/vda3 /mnt/home/`
* `08:16` — `mount /dev/vda1 /mnt/boot/`
* `08:20` — `lsblk` *(verify mountpoints)*
* `08:48` — `mkdir /mnt/var/db/xbps/keys` *(failed due to missing `-p`)*
* `08:52` — `mkdir -p /mnt/var/db/xbps/keys`
* `09:16` — `cp /var/db/xbps/keys/* /mnt/var/db/xbps/keys`
* `09:48` — `REPO=https://mirrors.bfsu.edu.cn/voidlinux/current`
* `14:20` — `XBPS_ARCH=x86_64 xbps-install -S -r /mnt -R "$REPO" base-container linux linux-firmware bash neovim cpio kpartx kmod eudev ncurses kbd NetworkManager booster`

### 4. Generating `fstab` & Chrooting
* `14:44` — `xgenfstab -U /mnt` *(preview generated fstab)*
* `15:19` — `xgenfstab -U /mnt > /mnt/etc/fstab`
* `15:28` — `cat /mnt/etc/fstab`
* `15:48` — `xchroot /mnt /bin/bash` *(enter chroot)*

### 5. System Configuration (Inside Chroot)
* `16:28` — `ln -sf /usr/share/zoneinfo/Asia/Ho_Chi_Minh /etc/localtime` *(set timezone)*
* `16:52` — `nvim /etc/hostname` *(set hostname to `void`)*
* `17:32` — `nvim /etc/default/libc-locales` *(uncomment `en_US.UTF-8 UTF-8`)*
* `19:00` — `useradd -mG wheel,audio,video,storage,optical,plugdev kitu` *(create user `kitu`)*
* `19:32` — `passwd kitu` *(set password for `kitu`)*
* `20:00` — `nvim /etc/xbps.d/00-repository-main.conf` *(set mirror repository)*
* `21:12` — `xbps-install -S opendoas` *(install `doas`)*
* `21:32` — `nvim /etc/doas.conf` *(add `permit kitu as root`)*
* `22:42` — `xbps-install -S gummiboot` *(install bootloader package)*
* `22:44` — `clear`
* `23:00` — `bootctl install --path=/boot` *(install EFI bootloader)*
* `23:36` — `xbps-remove -F dracut` *(remove `dracut` to use `booster`)*
* `24:02` — `xbps-reconfigure -fa` *(reconfigure all packages)*
* `24:13` — `exit` *(exit chroot)*
* `24:20` — `umount -R /mnt` *(unmount partitions)*
* `24:24` — `reboot`

### 6. Post-Installation Setup (After Reboot)
* `24:44` — `setfont -d`
* `24:52` — `doas xbps-install -S` *(failed before network/DNS setup)*
* `25:28` — `doas ln -s /etc/sv/NetworkManager/ /var/service/` *(enable NetworkManager)*
* `25:51` — `doas ln -s /etc/sv/dbus/ /var/service` *(enable D-Bus)*
* `26:12` — `doas nvim /etc/resolv.conf` *(add `nameserver 8.8.8.8`)*
* `26:32` — `doas xbps-install -S` *(sync repositories)*
* `26:52` — `doas xbps-install htop`
* `26:58` — `htop` *(check RAM usage)*
* `27:24` — `df -h /dev/vda2` *(check disk usage)*
* `27:48` — `xbps-query -l | wc -l` *(count installed packages)*
* `28:41` — `htop`

---

*(Note: Around `28:00–28:30`, the presenter also briefly types out `doas xbps-install kde-plasma`, `doas xbps-install plasma`, `doas xbps-install gnome-desktop`, `doas xbps-install xfce4`, and `git clone` as examples of next steps, without executing them.)*
