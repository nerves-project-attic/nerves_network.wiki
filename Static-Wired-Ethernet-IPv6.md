`/etc/network/interfaces`:

```config
auto eth0
iface eth0 inet6 static
     address 2001:db8::c0ca:1eaf
     netmask 64
     gateway 2001:db8::1ead:ed:beef
```

`/etc/wpa_supplicant.conf`:

N/A

Tested:
ConnorRigby Nerves/Buildroot
Something is missing in either kernel, or buildroot.

```
iex(4)> Nerves.Runtime.cmd("ifup", ["eth0"], :info)

00:00:57.453 [info]  ip: RTNETLINK answers: Operation not supported
 
00:00:57.453 [info]  
 
00:00:57.713 [info]  ip: RTNETLINK answers: Operation not supported
 
00:00:57.713 [info]  
{%Nerves.Runtime.OutputLogger{level: :info}, 1}
iex(5)> 
```
