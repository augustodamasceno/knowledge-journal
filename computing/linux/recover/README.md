# Recover a Linux Instalation with Kali Live  

## Phase 1: Environment Preparation and Identification

* Switch to the root user to maintain persistent privileges and map the exact block device layout.
```bash
# Gain root access:
sudo su -

# Identify your disk layout, noting the root, boot, EFI, and swap partitions:
fdisk -l
```

## Phase 2: Cryptographic Volume Initialization (Conditional)

* If the target system does not use disk encryption, skip this phase completely and proceed directly to Phase 3. For encrypted systems, you must unlock the volumes using the exact canonical names expected by the host's /etc/crypttab to ensure proper routing during the initramfs rebuild.
```bash
# Unlock the root partition:
cryptsetup luksOpen /dev/sdX root_crypt_name

# Unlock the swap partition (mandatory if a resume hook exists):
cryptsetup luksOpen /dev/sdY swap_crypt_name

# Activate Logical Volumes if LVM is used inside the LUKS container:
vgchange -ay
```

## Phase 3: Filesystem Hierarchy Construction

* Mount the partitions sequentially. Standard unencrypted deployments will mount the raw block devices (e.g., /dev/sdX) directly, while encrypted deployments must target the mapped paths.
```bash
# Mount the root filesystem (use /dev/sdX if unencrypted):
mount /dev/mapper/root_crypt_name /mnt

# Mount the primary boot partition:
mount /dev/sdZ /mnt/boot

# Mount the EFI System Partition:
mount /dev/sdW /mnt/boot/efi

# Bind the volatile pseudo-filesystems required for kernel operations:
for i in /dev /dev/pts /proc /sys /run; do mount -B $i /mnt$i; done
```

## Phase 4: Chroot Access and System Administration

* Enter the isolated environment. Once inside the chroot, you are operating directly within the target system with full administrative access. You can change passwords, install or remove packages, repair configurations, and perform normal system maintenance.
```bash
# Shift the root directory:
chroot /mnt /bin/bash

# Change user or root password:
passwd username
passwd root

# Install, remove, or repair packages:
apt update
apt install <package_name>
apt remove <package_name>
```

## Phase 5: Bootloader Configuration and Kernel Rebuild

* Rebuild the boot configurations and regenerate the kernel images to ensure system bootability before exiting the chroot environment.
```bash
# Force a clean generation of the initramfs for all installed kernels:
update-initramfs -c -k all

# Synchronize the GRUB bootloader configuration:
update-grub

# Exit the isolated environment:
exit
```

## Phase 6: Atomic Teardown

* Dismantle the storage stack in exact reverse order to flush I/O buffers and prevent filesystem corruption before the host reboots.
```bash
# Flush all pending I/O operations:
sync

# Unmount the pseudo-filesystems:
for i in /run /sys /proc /dev/pts /dev; do umount /mnt$i; done

# Unmount the EFI boot sector:
umount /mnt/boot/efi

# Unmount the primary boot sector:
umount /mnt/boot

# Unmount the root filesystem:
umount /mnt

# Lock the root cryptographic container (skip if unencrypted):
cryptsetup luksClose root_crypt_name

# Lock the swap cryptographic container (skip if unencrypted):
cryptsetup luksClose swap_crypt_name

# Restart the host:
reboot
```
