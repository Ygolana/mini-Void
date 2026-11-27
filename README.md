# Minimal Void Linux Installation Guide (UEFI)

This guide walks you through installing a **bare-bones, ultra-lightweight Void Linux system** from scratch. By using `base-container` instead of the standard `base-system`, `opendoas` instead of `sudo`, `booster` instead of `dracut`, and `gummiboot` instead of GRUB, the resulting system uses minimal disk space (~2.4 GB) and around ~100 MB of RAM at idle.

> **Before You Begin:**
> * **UEFI Only:** This guide assumes your computer boots in **UEFI mode** (most modern PCs and VMs).
> * **Internet Connection:** A wired Ethernet connection is strongly recommended during installation.
> * **Data Warning:** Partitioning will erase all data on the target drive. Back up anything important first.
> * **Text Editor Note:** This guide uses **Neovim** (`nvim`). If you are new to Vim/Neovim: press `i` to enter **Insert Mode** (to type), press `Esc` to exit Insert Mode, and type `:wq` followed by `Enter` to save and quit. (You may substitute `nano` if you prefer.)

---

## Step 1: Boot & Prepare the Live Environment

1. Boot from your Void Linux live ISO/USB.
   * On the boot menu, select the first option (**Void Linux**).
   * *Tip:* If you have an **NVIDIA GPU** and experience display issues, select the **graphics disabled** option instead.
2. Log in at the prompt using the default live credentials:
   * **Username:** `root`
   * **Password:** `voidlinux`
3. Check your current shell and switch to **Bash** (which gives you arrow-key command history, tab completion, and `Ctrl+L` to clear the screen):
   ```bash
   echo $0
   bash
   ```
4. *(Optional)* Double the terminal font size if the text is too small to read comfortably:
   ```bash
   setfont -d
   ```

---

## Step 2: Identify & Partition the Disk

1. List your storage devices to identify the drive you want to install Void Linux on:
   ```bash
   lsblk
   ```
   Look at the `SIZE` and `TYPE` (`disk`) columns to find your target drive:
   * In a VM, it is usually `/dev/vda`.
   * On SATA drives, it is usually `/dev/sda`.
   * On NVMe SSDs, it is usually `/dev/nvme0n1` *(note that NVMe partitions are named `nvme0n1p1`, `nvme0n1p2`, etc., with a `p` before the number)*.

   > **Warning:** Replace `/dev/vda` in the commands below with your actual drive name. Selecting the wrong drive will wipe the wrong disk!

2. Open `fdisk` on your target drive:
   ```bash
   fdisk /dev/vda
   ```

3. We will create a **GPT partition table** with three partitions:

   | Partition | Purpose | Size | Type |
   | :--- | :--- | :--- | :--- |
   | `/dev/vda1` | EFI Boot (`/boot`) | 512 MB (or 1 GB) | EFI System |
   | `/dev/vda2` | Root (`/`) | 20 GB (or more) | Linux filesystem |
   | `/dev/vda3` | Home (`/home`) | Remaining space | Linux filesystem |

   Inside the `fdisk` prompt, enter these keys in order:
   * **Create a new GPT table:** Type `g` and press `Enter`.
   * **Create Partition 1 (Boot):**
     1. Type `n` → `Enter` (new partition)
     2. Press `Enter` (accept default partition number `1`)
     3. Press `Enter` (accept default first sector)
     4. Type `+512M` → `Enter` (sets size to 512 MiB)
     5. Change its type to EFI: type `t` → `Enter`, then type `1` → `Enter` *(EFI System)*.
   * **Create Partition 2 (Root):**
     1. Type `n` → `Enter`
     2. Press `Enter` (default number `2`)
     3. Press `Enter` (default first sector)
     4. Type `+20G` → `Enter` *(adjust size if you plan to install many large programs)*
   * **Create Partition 3 (Home):**
     1. Type `n` → `Enter`
     2. Press `Enter` (default number `3`)
     3. Press `Enter` (default first sector)
     4. Press `Enter` (use all remaining disk space)
   * **Save and exit:** Type `w` → `Enter`.

4. Verify your new partitions:
   ```bash
   lsblk
   ```

---

## Step 3: Format the Partitions

Format each partition with the appropriate filesystem and label:

1. **Boot partition (FAT32):** *(uses lowercase `-n` for the label)*
   ```bash
   mkfs.fat -F 32 /dev/vda1 -n BOOT
   ```
2. **Root partition (ext4):** *(uses uppercase `-L` for the label)*
   ```bash
   mkfs.ext4 /dev/vda2 -L ROOT
   ```
3. **Home partition (ext4):**
   ```bash
   mkfs.ext4 /dev/vda3 -L HOME
   ```
4. Confirm all labels and filesystems were applied properly:
   ```bash
   blkid
   ```

---

## Step 4: Mount the Partitions

Always mount the **Root** partition first before creating subdirectories and mounting **Home** and **Boot**:

1. Mount Root to `/mnt`:
   ```bash
   mount /dev/vda2 /mnt
   ```
2. Create the `/home` and `/boot` mount directories inside `/mnt`:
   ```bash
   mkdir /mnt/{home,boot}
   ```
3. Mount Home and Boot:
   ```bash
   mount /dev/vda3 /mnt/home/
   mount /dev/vda1 /mnt/boot/
   ```
4. Verify that all three partitions are mounted in the right places:
   ```bash
   lsblk
   ```

---

## Step 5: Install the Base System

1. Create the XBPS keys directory on the target system and copy the live environment's package-signing keys into it:
   ```bash
   mkdir -p /mnt/var/db/xbps/keys
   cp /var/db/xbps/keys/* /mnt/var/db/xbps/keys
   ```
   *(Tip: In Bash, pressing `Alt + .` automatically pastes the last argument from your previous command.)*

2. *(Optional)* Set a custom mirror URL if the default repository is slow in your region. For example:
   ```bash
   REPO=https://mirrors.bfsu.edu.cn/voidlinux/current
   ```
   *(If you want to use the default Void mirror, skip this line and omit `-R "$REPO"` from the command below.)*

3. Install the minimal base system and essential tools to `/mnt`:
   ```bash
   XBPS_ARCH=x86_64 xbps-install -S -r /mnt -R "$REPO" base-container linux linux-firmware bash neovim cpio kpartx kmod eudev ncurses kbd NetworkManager booster
   ```
   Press `y` and `Enter` when prompted to confirm the download.

   <details>
   <summary>What do these packages do?</summary>

   * `base-container` — Ultra-minimal Void base without extra bloat (like wallpapers or unused tools).
   * `linux` & `linux-firmware` — The Linux kernel and hardware drivers/firmware.
   * `bash`, `neovim`, `ncurses`, `kbd` — Shell, text editor, terminal support, and console font tools (`setfont`).
   * `cpio`, `kpartx`, `kmod`, `eudev` — Required kernel/device management utilities (note: it is **`eudev`**, not `udev`).
   * `NetworkManager` — Network management daemon.
   * `booster` — Fast initramfs generator.

   </details>

---

## Step 6: Generate `fstab` & Chroot into the New System

1. Preview the generated filesystem table (`fstab`) to make sure all three partitions (`UUID=...`) look correct:
   ```bash
   xgenfstab -U /mnt
   ```
2. Write the output to `/mnt/etc/fstab` and verify the file:
   ```bash
   xgenfstab -U /mnt > /mnt/etc/fstab
   cat /mnt/etc/fstab
   ```
3. Enter your newly installed system using `xchroot`:
   ```bash
   xchroot /mnt /bin/bash
   ```
   Your prompt will change to `[xchroot /mnt] #`.

---

## Step 7: Configure the System

All commands in this section are run **inside the chroot**.

1. **Set the Timezone:**
   Replace `Asia/Ho_Chi_Minh` with your own region/city (for example, `Asia/Manila` or `America/New_York`):
   ```bash
   ln -sf /usr/share/zoneinfo/Asia/Ho_Chi_Minh /etc/localtime
   ```

2. **Set the Hostname:**
   Open `/etc/hostname`:
   ```bash
   nvim /etc/hostname
   ```
   Replace `void-live` with your desired machine name (e.g., `void`), then save and quit (`:wq`).

3. **Set the System Locale:**
   Open the locale configuration file:
   ```bash
   nvim /etc/default/libc-locales
   ```
   * Type `/en_US` and press `Enter` to jump to the US English entries.
   * Remove the `#` at the start of `en_US.UTF-8 UTF-8` to uncomment it.
   * *(Optional)* You can remove all other commented lines (`dgg` above the line, `dG` below it) to keep the file clean.
   * Save and quit (`:wq`).

4. **Create Your User Account:**
   Replace `kitu` with your preferred username (use **lowercase letters only**):
   ```bash
   useradd -mG wheel,audio,video,storage,optical,plugdev kitu
   ```
   Set a strong password for your user:
   ```bash
   passwd kitu
   ```

5. *(Optional)* **Persist Your Custom Mirror:**
   If you used a custom `REPO` mirror in Step 5, configure XBPS inside the new system to use it permanently:
   ```bash
   nvim /etc/xbps.d/00-repository-main.conf
   ```
   Add the following line (adjusting the URL to your chosen mirror), then save and quit (`:wq`):
   ```text
   repository=https://mirrors.bfsu.edu.cn/voidlinux/current
   ```

---

## Step 8: Set Up `opendoas` (Alternative to `sudo`)

1. Install `opendoas`:
   ```bash
   xbps-install -S opendoas
   ```
2. Create and edit `/etc/doas.conf`:
   ```bash
   nvim /etc/doas.conf
   ```
3. Add the following line (replacing `kitu` with your username):
   ```text
   permit kitu as root
   ```
   *(Tip: If you don't want to type your password every time you run `doas`, use `permit nopass kitu as root` instead, though keeping password prompts is safer.)*
   Save and quit (`:wq`).

---

## Step 9: Install the Bootloader & Configure `booster`

1. Install `gummiboot` (a lightweight systemd-boot EFI bootloader):
   ```bash
   xbps-install -S gummiboot
   ```
2. *(Optional)* Clear the screen for readability:
   ```bash
   clear
   ```
3. Install the bootloader to `/boot`:
   ```bash
   bootctl install --path=/boot
   ```
4. Remove `dracut` so Void switches initramfs generation to `booster`:
   ```bash
   xbps-remove -F dracut
   ```
   Confirm with `y` when prompted. You should see output confirming `Switched 'initramfs' alternatives group to 'booster'`.
5. Reconfigure all installed packages (this builds your `en_US.UTF-8` locale, generates the `booster` initramfs image, and creates the boot entries):
   ```bash
   xbps-reconfigure -fa
   ```

---

## Step 10: Exit & Reboot

1. Exit the chroot environment:
   ```bash
   exit
   ```
2. Recursively unmount all partitions:
   ```bash
   umount -R /mnt
   ```
3. Reboot the machine (and remove your live USB/ISO when prompted or as it restarts):
   ```bash
   reboot
   ```

---

## Step 11: First Boot & Network Setup

1. At the Void login prompt, log in using the **username and password you created** in Step 7 (e.g., `kitu`).
2. *(Optional)* Enlarge the console font again:
   ```bash
   setfont -d
   ```
3. Enable the `NetworkManager` and `dbus` system services by creating symlinks into `/var/service`:
   ```bash
   doas ln -s /etc/sv/NetworkManager/ /var/service/
   doas ln -s /etc/sv/dbus/ /var/service
   ```
4. Because this installation is ultra-minimal, manually configure a DNS server in `/etc/resolv.conf`:
   ```bash
   doas nvim /etc/resolv.conf
   ```
   Add Google's DNS server (or Cloudflare's `1.1.1.1`), then save and quit (`:wq`):
   ```text
   nameserver 8.8.8.8
   ```
5. Verify your internet connection by syncing the package repositories:
   ```bash
   doas xbps-install -S
   ```

---

## Step 12: Verify Your Installation & Next Steps

You now have a working, minimal Void Linux base! Here are a few quick commands to inspect your system:

* **Check RAM usage with `htop`:**
  ```bash
  doas xbps-install htop
  htop
  ```
  *(Press `q` to quit `htop`.)*
* **Check root partition disk usage:**
  ```bash
  df -h /dev/vda2
  ```
* **Count total installed packages:**
  ```bash
  xbps-query -l | wc -l
  ```

### Where to Go From Here
From this clean foundation, you can install whatever graphical environment or window manager suits your workflow:
* **Full Desktop Environments:**
  * `doas xbps-install kde-plasma` (KDE)
  * `doas xbps-install gnome-desktop` (GNOME)
  * `doas xbps-install xfce4` (XFCE)
* **Window Managers (e.g., DWM / Sway / i3):** Install `git`, `xorg` (or Wayland), and clone/build your personal dotfiles.
