`/etc/network/interfaces`:

```config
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
scan_ssid=1
}
```

Tested:
No