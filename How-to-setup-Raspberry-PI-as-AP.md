Taken from:
https://www.raspberrypi.org/documentation/configuration/wireless/access-point.md

1.
```sudo apt install dnsmasq hostapd```

2.
```
sudo systemctl stop dnsmasq
sudo systemctl stop hostapd
```
3.
```
sudo nano /etc/dhcpcd.conf
```

```
interface wlan0
    static ip_address=192.168.4.1/24
    nohook wpa_supplicant
```

```
sudo service dhcpcd restart
```

4.
```
sudo mv /etc/dnsmasq.conf /etc/dnsmasq.conf.orig
sudo nano /etc/dnsmasq.conf
```

```
interface=wlan0      # Use the require wireless interface - usually wlan0
dhcp-range=192.168.4.2,192.168.4.20,255.255.255.0,24h
```

```
sudo systemctl reload dnsmasq
```

5.
```
sudo nano /etc/hostapd/hostapd.conf
```
MEMO:
a = IEEE 802.11a (5 GHz)
b = IEEE 802.11b (2.4 GHz)
g = IEEE 802.11g (2.4 GHz)
ad = IEEE 802.11ad (60 GHz)

```
interface=wlan0
driver=nl80211
ssid=NameOfNetwork
hw_mode=g
channel=7
wmm_enabled=0
macaddr_acl=0
auth_algs=1
ignore_broadcast_ssid=0
wpa=2
wpa_passphrase=AardvarkBadgerHedgehog
wpa_key_mgmt=WPA-PSK
wpa_pairwise=TKIP
rsn_pairwise=CCMP
```

6.
```
sudo nano /etc/default/hostapd
```

```
DAEMON_CONF="/etc/hostapd/hostapd.conf"
```

```
sudo systemctl unmask hostapd
sudo systemctl enable hostapd
sudo systemctl start hostapd
```

```
sudo systemctl status hostapd
sudo systemctl status dnsmasq
```

7.
Add routing and masquerade
Edit `/etc/sysctl.conf` and uncomment this line:

`net.ipv4.ip_forward=1`
Add a masquerade for outbound traffic on eth0:

`sudo iptables -t nat -A  POSTROUTING -o eth0 -j MASQUERADE`
Save the iptables rule.

`sudo sh -c "iptables-save > /etc/iptables.ipv4.nat"`
Edit /etc/rc.local and add this just above "exit 0" to install these rules on boot.

`iptables-restore < /etc/iptables.ipv4.nat`
Reboot and ensure it still functions.

Using a wireless device, search for networks. The network SSID you specified in the hostapd configuration should now be present, and it should be accessible with the specified password.

If SSH is enabled on the Raspberry Pi access point, it should be possible to connect to it from another Linux box (or a system with SSH connectivity present) as follows, assuming the pi account is present:

`ssh pi@192.168.4.1`