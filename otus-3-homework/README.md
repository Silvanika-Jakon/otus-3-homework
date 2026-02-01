# Домашнее задание: Файловые системы и LVM-1
## Задание
На виртуальной машине с Ubuntu 24.04 и LVM.  
 • Уменьшить том под / до 8G.  
• Выделить том под /home.  
• Выделить том под /var - сделать в mirror.  
• /home - сделать том для снапшотов.  
• Прописать монтирование в fstab. Попробовать с разными опциями и разными файловыми системами (на выбор).  
• Работа со снапшотами:  
  • сгенерить файлы в /home/;  
  • снять снапшот;  
  • удалить часть файлов;  
  • восстановиться со снапшота.  
• (со звездочкой) На дисках попробовать поставить btrfs/zfs — с кэшем, снапшотами и разметить там каталог /opt.  

## Выполнение:
### Задание 1.
```
pvcreate /dev/sdb
vgcreate vg_root /dev/sdb
lvcreate -n lv_root -l +100%FREE /dev/vg_root
mkfs.ext4 /dev/vg_root/lv_root
mount /dev/vg_root/lv_root /mnt
rsync -avxHAX --progress / /mnt/
for i in /proc/ /sys/ /dev/ /run/ /boot/; do mount --bind $i /mnt/$i; done
chroot /mnt/
grub-mkconfig -o /boot/grub/grub.cfg
update-initramfs -u
reboot

Вывод lsblk:
NAME                     MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda                        8:0    0   15G  0 disk
├─sda1                     8:1    0    1M  0 part
├─sda2                     8:2    0    1G  0 part /boot
└─sda3                     8:3    0   14G  0 part
  └─vg0-root             253:6    0    8G  0 lvm 
sdb                        8:16   0   10G  0 disk
└─vg_root-lv_root        253:0    0   10G  0 lvm  /
sdc                        8:32   0   10G  0 disk
sdd                        8:48   0   10G  0 disk
sde                        8:64   0   10G  0 disk


lvremove /dev/vg0/root
lvcreate -n vg0/root -L 8G /dev/vg0
mkfs.ext4 /dev/vg0/root
mount /dev/vg0/root /mnt
rsync -avxHAX --progress / /mnt/

for i in /proc/ /sys/ /dev/ /run/ /boot/; do mount --bind $i /mnt/$i; done
chroot /mnt/
grub-mkconfig -o /boot/grub/grub.cfg
update-initramfs -u

reboot

Вывод lsblk:
NAME                     MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda                        8:0    0   15G  0 disk
├─sda1                     8:1    0    1M  0 part
├─sda2                     8:2    0    1G  0 part /boot
└─sda3                     8:3    0   14G  0 part /
  └─vg0-root             253:6    0    8G  0 lvm 
sdb                        8:16   0   10G  0 disk
└─vg_root-lv_root        253:0    0   10G  0 lvm
sdc                        8:32   0   10G  0 disk
sdd                        8:48   0   10G  0 disk
sde                        8:64   0   10G  0 disk

lvremove /dev/vg_root/lv_root
vgremove /dev/vg_root
pvremove /dev/sdb
```  
### Задание 2.
```
lvcreate -n lv_home -L 2G /dev/ubuntu-vg
lvcreate -n lv_home -L 2G /dev/vg0
mkfs.ext4 /dev/vg0/lv_home
mount /dev/vg0/lv_home /mnt
cp -aR /home/* /mnt
rm -rf /home/*
umount /mnt
mount /dev/vg0/lv_home /home
echo "`blkid | grep home | awk '{print $2}'` /home ext4 defaults 0 0" >> /etc/fstab
```  
### Задание 3.
```
pvcreate /dev/sdc /dev/sdd
vgcreate vg_var /dev/sdc /dev/sdd
lvcreate -L 950M -m1 -n lv_var vg_var
mkfs.ext4 /dev/vg_var/lv_var
mount /dev/vg_var/lv_var /mnt
cp -aR /var/* /mnt/
mkdir /tmp/oldvar && mv /var/* /tmp/oldvar
umount /mnt
mount /dev/vg_var/lv_var /var
echo "`blkid | grep var: | awk '{print $2}'` /var ext4 defaults 0 0" >> /etc/fstab

Вывод lsblk:
NAME                     MAJ:MIN RM  SIZE RO TYPE MOUNTPOINTS
sda                        8:0    0   15G  0 disk
├─sda1                     8:1    0    1M  0 part
├─sda2                     8:2    0    1G  0 part /boot
└─sda3                     8:3    0   14G  0 part
  └─vg0-root             253:6    0    8G  0 lvm  /
sdb                        8:16   0   10G  0 disk
└─vg_root-lv_root        253:0    0   10G  0 lvm
sdc                        8:32   0   10G  0 disk
├─vg_var-lv_var_rmeta_0  253:1    0    4M  0 lvm
│ └─vg_var-lv_var        253:5    0  952M  0 lvm  /var
└─vg_var-lv_var_rimage_0 253:2    0  952M  0 lvm
  └─vg_var-lv_var        253:5    0  952M  0 lvm  /var
sdd                        8:48   0   10G  0 disk
├─vg_var-lv_var_rmeta_1  253:3    0    4M  0 lvm
│ └─vg_var-lv_var        253:5    0  952M  0 lvm  /var
└─vg_var-lv_var_rimage_1 253:4    0  952M  0 lvm
  └─vg_var-lv_var        253:5    0  952M  0 lvm  /var
sde                        8:64   0   10G  0 disk
```  
### Задание 4.
Вид файла /etc/fstab:  
```
# /etc/fstab: static file system information.
#
# Use 'blkid' to print the universally unique identifier for a
# device; this may be used with UUID= as a more robust way to name devices
# that works even if disks are added and removed. See fstab(5).
#
# <file system> <mount point>   <type>  <options>       <dump>  <pass>
# / was on /dev/vg0/root during curtin installation
/dev/disk/by-id/dm-uuid-LVM-wJk3aGd05o1mfrS7J2ktKlRE4D75K0lh37YrL3BIs8XxygbXhWlmNVaccHEenCLv / ext4 defaults 0 1
# /boot was on /dev/sda2 during curtin installation
/dev/disk/by-uuid/8b962558-05a8-4aa5-b768-4f56b0cecb9e /boot ext4 defaults 0 1
UUID="989f9366-46f6-4919-9127-7ca2f70070df"  /var ext4 nofail,nodev 0 0
UUID="a172b3ae-a662-4406-a50e-0e51eff0d922"  /home ext4 defaults 0 0
```  
### Задание 5.
```
touch /home/file{1..20}
lvcreate -L 100MB -s -n home_snap /dev/vg0/lv_home
rm -f /home/file{11..20}
ls /home
Вывод:
file1   file4  file6  file8  lost+found  typescript  user
file2   file3   file5  file7  file9  s-ansb-it   ubuntu
umount /home
lvconvert --merge /dev/vg0/home_snap
mount /dev/vg0/lv_home /home
ls /home
Вывод:
file1   file11  file13  file15  file17  file19  file20  file4  file6  file8  lost+found  typescript  user
file10  file12  file14  file16  file18  file2   file3   file5  file7  file9  s-ansb-it   ubuntu
```  
### Задание со звездочкой
```
apt install zfsutils-linux -y
zpool create -f zfs_test mirror /dev/sdb /dev/sde
zpool status

  pool: zfs_test
 state: ONLINE
config:

        NAME           STATE     READ WRITE CKSUM
        zfs_test       ONLINE       0     0     0
          mirror-0     ONLINE       0     0     0
            sdb        ONLINE       0     0     0
            sde        ONLINE       0     0     0

errors: No known data errors

zfs create zfs_test/opt
zfs get mountpoint zfs_test/opt

NAME          PROPERTY     VALUE           SOURCE
zfs_test/opt  mountpoint   /zfs_test/opt   default

cp -aR /opt/* zfs_test/opt/
rm -rf /opt
zfs set mountpoint=/opt zfs_test/opt

zfs get mountpoint zfs_test/opt

NAME          PROPERTY    VALUE       SOURCE
zfs_test/opt  mountpoint  /opt        local

zfs snapshot zfs_test/opt@snap1
zfs list -t snapshot

NAME                 USED  AVAIL     REFER  MOUNTPOINT
zfs_test/opt@snap1     0B      -       24K  -

lvcreate -n zpool_cache -L 1G /dev/vg0
zpool add zfs_test log /dev/vg0/zpool_cache
zpool list
zpool status -v

  pool: zfs_test
 state: ONLINE
config:

        NAME           STATE     READ WRITE CKSUM
        zfs_test       ONLINE       0     0     0
          mirror-0     ONLINE       0     0     0
            sdb        ONLINE       0     0     0
            sde        ONLINE       0     0     0
        logs
          zpool_cache  ONLINE       0     0     0

errors: No known data errors
```



