# Wired Ethernet using static IP

This is wired Ethernet, but with static IP addresses.

## Required programs

* Busybox ifup/ifdown
* Busybox ip

## Config files

`/etc/network/interfaces`:

```config
auto eth0
iface eth0 inet static
    address 10.0.0.41
    netmask 255.255.255.0
    network 10.0.0.0
    broadcast 10.0.0.255
    gateway 10.0.0.1
    dns-nameservers 10.0.0.1 1.1.1.1
    dns-domain acme.com
    dns-search acme.com
```

`/etc/wpa_supplicant.conf`:

N/A

## Tested

No
