# WiFi w/ no security using DHCP

This is standard unauthenticated WiFi. It would be nice if we somehow supported clicking through captive portals somehow, but that's beyond the scope of this unless someone knows of an easy way.

## Required programs

* Busybox ifup/ifdown
* Busybox ip
* Busybox udhcpc
* wpa_supplicant

## Config files

`/etc/network/interfaces`:

```config
iface wlan0 inet dhcp
    pre-up wpa_supplicant -B -Dwext -iwlan0 -c /etc/wpa_supplicant/wpa_supplicant.conf
    post-down killall -q wpa_supplicant
```

`/etc/wpa_supplicant.conf`:

```config
country=US
network={
ssid="TestSSID"
key_mgmt=NONE
}
```

## Tested

No