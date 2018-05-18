DHCP on both wireless and wired interfaces, useful for a mobile device that could either be plugged in at home or using WiFi on the go

`/etc/network/interfaces`:

```config
auto eth0
iface eth0 inet dhcp

iface wlan0 inet dhcp
    pre-up wpa_supplicant -B -Dwext -iwlan0 -c /etc/wpa_supplicant/wpa_supplicant.conf
    post-down killall -q wpa_supplicant
```

`/etc/wpa_supplicant.conf`:
```
country=US
network={
ssid="TestSSID"
psk="supersecret"
key_mgmt=WPA-PSK
}
```

tested: no