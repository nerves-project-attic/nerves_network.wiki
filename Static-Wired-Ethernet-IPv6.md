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
No