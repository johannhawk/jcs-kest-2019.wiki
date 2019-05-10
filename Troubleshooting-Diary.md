# 30.4.2019


## 3. DHCP server/client adventure
Desc: virtual client is not connected to the virtual server and i need to set up the DHCP

### Problem 1: ifconfig
Abdel wants me to do `ifconfig` so i can start connecting the client to the server

problem is that the client needs to install "net-tools" with "apt install" but i need a connection to do that but i dont have a connection to the server so i can not do that.

First i tried to do the apt config, then got instructed to mess with the network settings from virtualbox, then i was told to do the apt config again without a connection.

Messed with the network settings again from virtualbox to make the client skip the server to get a net connection.

Tried the apt install again, it tells me "net-tools" is not available, but is referred to by another package?

changed the "apt" part of the `sudo apt install net-tools` command to "apt-get". didn't work.

https://www.youtube.com/watch?v=j7WfyMrj6UM
this video showed me i just needed to do `sudo apt update` before the installation

### Problem 2: actually connecting it

I removed the connection that didnt need the virtual server of course.

Figured out `ctrl+alt+t` gets me to the terminal faster

`ifconfig` still works

made no progress except that now the virtual client can use ifconfig just like the virtual server

thought about shelving this issue and skip to 5 while Abdel was busy, but no i need to do the DHCP first before that can happen

trying to tinker with the `/etc/network/interfaces` file and rebooting the client

didn't work, probably need to figure out if i missed anything obscure in `ifconfig` that helps me troubleshoot this

tinkering with the `/etc/default/isc-dhcp-server` in the server

Dont think i have to make anything static from here on

been trying to follow this: https://www.tecmint.com/install-dhcp-server-in-ubuntu-debian/

did the server and client file tinkering right this time interface should be on enp0s8 or enp0s3

s8 on the server is the private one

rechecked `/etc/dhcp/dhcpd.conf`, IP seems to be set correctly there: `192.168.100.0`

Been stuck, not sure what else to troubleshoot.

swapped to this guide when i realized the other guide was for an older ubuntu version: https://linoxide.com/linux-how-to/install-configure-dhcp-ubuntu/

Still stumped, attempting to follow video guide this time: https://www.youtube.com/watch?v=j3wsYskgdAs

rewriting all of the `/etc/dhcp/dhcpd.conf` file has yielded limited results

messed with the network management in the client until i got a better picture of what was going on

fixed a typo in said file, limited results are a little less limited

i think the client thinks that its connected to the net but there is no data flowing in

made the routers IP match the broadcast-address, now the client thinks even harder that it is connected judging by the connection status so i must be getting closer

somehow managed to crash the virtual machines unlike all the other times i kept getting an error over subnet declarations on the server

got the server back up, it is now notifying me of an error that it cant make a PID file because there is no file or directory for it, did i find a real bug?

client still cant download anything even if it think it can

restarted the dhcp, its back on the "no subnet declaration for enp0s3" complaints again

messed with the network management program on the server just like the client so i can have a closer look at what is happening

tried to add enp0s3 to the ipv4 list in `/etc/default/isc-dhcp-server` didnt work even after restarting so i changed it back to just having enp0s8

Swapped enp0s8 with enp0s3 in the file, the error message did not change, changed it back afterwards

checked the server service status again, no error message but there is only DHCPREQUESTS and DHCPACKs

# 2.5.2019

apparently i did things right

## 4. DNS server

trying this guide first https://www.linuxtechi.com/install-configure-bind-9-dns-server-ubuntu-debian/

was informed i dont need reverse lookups

told to put the loopback IP `127.0.0.1` in the forward lookup file file, i will try to put it where i think it should go in the file

got a SERVFAIL status with error id 62976 instead of no response this time

swapped the @ in front of the ip with primary, didnt work but i got error id 52423 instead

doing the dig command on the server yielded no errors

trying to find where this wild `127.0.0.53` is hiding

found in `/etc/resolv.conf`

nslookup in client still shows the `.53`, nslookup still cant find the server either

uncommented the dns in /etc/network/interfaces, did not work, might have made things worse so i undid that

some IP corrections in /etc/dhcp/dhcpd.conf, didnt seem to do anything to help

tried to find where the nslookup is getting its numbers from, looks like i had to change the `/etc/resolv.conf` file in the client not the server. the `.53` is finally eliminated

now i am getting connection timeouts on both the nslookup and the dig command on the client

# 7.5.2019

been looking at relevant videos but i have to prove i know how to do things but i need to get past this DNS hurdle first

did the dig and nslookup commands again, the dig command returns a failure instead of a timeout this time but the nslookup stays the same

told to change the `/etc/resolv.conf` again then got handed a new guide https://www.digitalocean.com/community/tutorials/how-to-configure-bind-as-a-private-network-dns-server-on-ubuntu-18-04

DHCP started messing up and giving a ipv6 number, no idea where to check first to fix it since there were a lot of steps that could have gone wrong and it did just work fine earlier

a problem i have noticed throughout this schoolyear is that even if i do something right i am still very uncertain that i did it right and something like this DHCP issue is exactly why i have this behavior. Then there's also the potential issue of focusing on these things so much i forget to do the basics but i havent completely forgotten to do those yet.

checked `/etc/network/interfaces` on the server, don't see anything wrong here.

restarted the networking on the client a few times, each time the inet for enp0s3 kept getting different ipv6 numbers

restarted the DHCP server on the server computer, nothing new happened with the problem

checking `/etc/default/isc-dhcp-server` on the server, it's still on IPV4 just how i left it

checked `/etc/dhcp/dhcpd.conf` the IPs look fine there too

running a tail -f /var/log/syslog for troubleshooting reasons

pinging google from the client doesn´t work. Tried apt-get but it failed right after the initial startup percentages.

retracing my steps through https://linoxide.com/linux-how-to/install-configure-dhcp-ubuntu/

not sure if it is needed for an internal subnet but i more thoroughly went through

This was used https://www.tecmint.com/install-dhcp-server-in-ubuntu-debian/

some more configurations of `/etc/dhcp/dhcpd.conf` later we are now getting a ipv4 number to the client from the DHCP instead of ipv6. The client can ping google.com as well

time to test the DNS

`nslookup server1.johanncs.local` and `dig server1.johanncs.local` don't return anything successful

back to using this guide
https://www.linuxtechi.com/install-configure-bind-9-dns-server-ubuntu-debian/

the DHCP gave the client an IP with a `.2` at the end of it, adjusted the `/etc/bind/named.conf.options` in the server accordingly

refilling out `/etc/bind/forward.johanncs.local` for forward lookups. I think the info for the mail server, hostname record, cname records are not necessary in that file, at least right now

# 9.5.2019

continuing to follow the guide from the reverse lookup part of it

similarly sparsely set up as the forward lookup as in not including the mail server and such.

restarting bind9, then checked status and it failed, i think it is complaining about a misplaced bracket

redoing the forward lookup file

checked bind9 status again, slightly different error messages

fixing up both the forward and reverse files a bit more. i missed a line near the top.
made sure to include specific dots too

bind9 continues to fail to be active, similar errors

trying to mess with the `named.conf.options`, those actually have brackets

doing that made me understand the nature of the errors better and where to correct them

managed to lower the amount of errors

commented out a redundant line, now all i need to do is add a missing `;`

commented out `allow-recursion { trusted };`, already have a `recursion yes;`

it seems to be running just fine now, no shutdowns or exits or anything like that

testing the dig and nslookup on the client, tests failed

i should've just used "named-checkconf" as shown in the guide to find the errors instead of using the error log, oh well.

"named-checkzone" in the guide worked without issues

adjusting the `/etc/resolv.conf`  files in the client machine

tries the dig command again on the client machine but on `primary.johanncs.local` got a similar result but it's returning some of the details i put in the server machine so i would call that good progress but i don't think i am done

used nslookup on `primary.johanncs.local` it doesn't complain about anything so i think i am done here with this

## 5. Create group and user accounts.

4 groups with names and usernames

IT
* Alexander Ragnarsson = AleRag
* Andrea Klara Hauksdóttir = AndHau

Management
* Guðmundur Steindórsson = GudSte
* Halldór V. Jónsson = HalJon
* Harpa Hjaltested = HarHja
Accounting

Manufacturing

Etc.

Starting with the IT group

immediately ran into issues, `Please enter a username matching regular expressions configured via the NAME_REGEX[_SYSTEM] configuration variable. Use the '--force-nadename' option to relax this check or reconfigure NAME_REGEX`

Ran into the same issue  when trying to add a user, this guide mentions nothing about a REGEX either https://linuxhint.com/ubuntu-user-management/ 

Abdel showed me that i can use useradd instead of adduser which is funny because it's just simply the words being swapped

Same thing for groups, just swap the words

this command is for checking group members:
`$ cat /etc/group | cut --delimiter=: --fields=1,4 | grep GROUPNAME`

`echo ~username` to find user directories to make sure they are in the right place

done adding all the groups and users

## 6 Install/Configure Samba and create network share folder

### Samba

apt-get samba, "Samba NMB Daemon" is active

gave Samba firewall permission

making a backup like so: `sudo cp /etc/samba/smb.conf{,.backup}`, the other backups i have made so far are just copies put into files that are abbreviations of the original 

turns out i probably dont need the edit that file right now but this is a better way of making backups i think

using this guide https://linuxize.com/post/how-to-install-and-configure-samba-on-ubuntu-18-04/

i will skip the "creating samba users and directory structure" part since it doesnt seem to be relevant to making share folders

having trouble finding where i should put the configurations in that file i wasnt going to edit immediately

ill put it inbetween "# windows clients" and "# profile directory"

the guide doesnt give me what i exactly need but i think i can guess what i should write

giving the management and IT a samba share grouping of [sysman] and the rest of them be [users]

found samba documentation https://www.samba.org/samba/docs/current/man-html/smb.conf.5.html

before i leave the classroom i will note i have only added this:
```[sysman]
  browseable = yes
  path = /home/share
  read only = no
  valid users = johanncs @IT @Management
```

# 10.5.2019

starting to make the [users] now, most important thing here is to set `ready only = yes` so they only have read permissions

```[users]
  browseable = yes
  path = /home/share
  read only = yes
  valid users = johanncs @Accounting @Manufacturing
```

going to work on turning in the project now.

here is a link to the config codes

[https://github.com/johannhawk/jcs-kest-2019/wiki/Configuration-codes](https://github.com/johannhawk/jcs-kest-2019/wiki/Configuration-codes)