# Documentation on Using Raspberry Pi Devices


## Setup

## Networking
In Networking with Raspberry Pis this Provides some Useful Guidelines 




### If using Picamera Using Legacy Buster
- First install the latest version of Buster Legacy via the Raspberry Pi Imager desktop application

- Use the Files within this directory to allow for connecting on Eduroam

- This method was last tested as of 4/8/2022 on Raspberry Pi 4's, and Pi 2W's

- Methods to reach files via terminal

```
sudo nano /etc/dhcpcd.conf

sudo nano /etc/wpa_supplicant/wpa_supplicant.conf
```

#### Obtain a Hash of Your Password
[click here for reference](https://unix.stackexchange.com/questions/278946/hiding-passwords-in-wpa-supplicant-conf-with-wpa-eap-and-mschap-v2)

obtain the hash with the following
```
echo -n plaintext_password_here | iconv -t utf16le | openssl md4
```
apply hash to the password (see in below steps)
```
password=hash: {OUTPUT OF ABOVE LINE}
```
#### dhcpcd_conf.txt
```
# Add to the end of the file the following three lines below

interface wlan0
env ifwireless=1
env wpa_supplicant_driver=wext,n180211
```

#### wpa_supplicant_conf.txt
```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=US
ctrl_interface_group=root
ap_scan=1
eapol_version=2

network={
    disabled=0
    auth_alg=OPEN
    ssid="eduroam"
    scan_ssid=1
    key_mgmt=WPA-EAP
    proto=WPA RSN
    pairwise=CCMP TKIP
    eap=PEAP
    identity="OSU_Username@oregonstate.edu"
    password=hash:[numbers]
    phase1="peaplabel=0"
    phase2="auth=MSCHAPV2"
}
```
## Cameras