### 3. DHCP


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