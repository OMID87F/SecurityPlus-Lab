# 0
```bash
omid@omid-Lubuntu:~$ sudo hostnamectl set-hostname Lubuntu-Admin
omid@omid-Lubuntu:~$ sudo vi /etc/netplan/01-network-manager-all.yaml
```

```sh
# This file was written by calamares.
# Let NetworkManager manage all devices on this system
# For more information, see netpla(5)
network:
version: 2
renderer: NetworkManager
ethernets:
 ens32:
  dhcp4: no
  addresses: [10.0.99.10/28]
  gateway4: 10.0.99.1
  nameservers:
   addresses: [1.1.1.1,8.8.8.8]
```

```bash
omid@omid-Lubuntu:~$ reboot
```

# 3
```bash
omid@Lubuntu-Admin:~$ 
```





