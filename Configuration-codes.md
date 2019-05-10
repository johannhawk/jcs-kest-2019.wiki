### 3. DHCP
`/etc/network/interfaces`

```
# interfaces(5) file used by ifup(8) and ifdown(8)
auto lo
iface lo inet loopback

# The primary network interface
auto enp0s8
iface enp0s8 inet static
address 192.168.100.1
netmask 255.255.255.192
network 192.168.100.0
broadcast 192.168.100.63
# gateway 192.168.100.2
# dns-nameservers 192.168.0.1
```

the `/etc/default/isc-dhcp-server` only has `INTERFACESv4=enp0s8` uncommented

nevermind im just going to directly upload the files to github now and just write the client and samba files here instead

actually. Getting an internet connection through the server is too slow so im going to use screenshots instead

screenshotted `/etc/dhcp/dhcpd.conf`

### 4. DNS

screenshotted `/etc/resolv.conf` on the server

the client file has `search johanncs.local` and `nameserver 192.168.100.1` written

screenshotted the forward and reverse bind9 DNS files

screenshotted `/etc/bind/named.conf.options`

### 6. samba
inbetween "# windows clients" and "# profile directory" in `/etc/samba/smb.conf`

```
[sysman]
  browseable = yes
  path = /home/share
  read only = no
  valid users = johanncs @IT @Management

[users]
  browseable = yes
  path = /home/share
  read only = yes
  valid users = johanncs @Accounting @Manufacturing
```

