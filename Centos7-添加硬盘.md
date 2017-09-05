1、 查看硬盘情况
```
fdisk -l
```

2、分区
```
fdisk  /dev/sdb
m
n
p
1
w
```

3、查看新分区并格式化
```
fdisk -l
mkfs -t ext4 /dev/sdb1
```

4、手动挂载和自动挂载
```
mount /dev/sdb1  /data

vi /etc/fstab
/dev/sdb1  /data ext4 defaults 0 1
```