# Dual wired and wireless connections

DHCP on both wireless and wired interfaces, useful for a mobile device that could either be plugged in at home or using WiFi on the go

## Required programs

* Busybox ifup/ifdown
* Busybox ip
* Busybox udhcpc
* wpa_supplicant

## Config files

`/etc/network/interfaces`:

```config
auto eth0
iface eth0 inet dhcp

iface wlan0 inet dhcp
    pre-up wpa_supplicant -B -Dwext -iwlan0 -c /etc/wpa_supplicant/wpa_supplicant.conf
    post-down killall -q wpa_supplicant
```

`/etc/wpa_supplicant.conf`:

```config
country=US
network={
ssid="TestSSID"
psk="supersecret"
key_mgmt=WPA-PSK
}
```

## Tested

No

## Questions

1. What happens when both are connected? Which one gets priority?
