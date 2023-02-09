# Install 

To use the Hydrant Wireless features, your primary connection MUST be via ethernet. If your primary connection is via wireless, these features will periodically drop your connection.

To test network authentication times, you can enable a list of networks for testing, by setting a comma separated list of SSIDs in the configuration file, as below.

`DELTA_WIFI_AUTH_SSID=NETWORK_1,NETWORK_2`

Wifi networks should be configured on the host system using [iwd](https://git.kernel.org/pub/scm/network/wireless/iwd.git/about/). We give a template for the configuration below:
```bash
# Install iwd
apt-get install iwd

# Stop/Disable wpa_supplicant, if it is installed
systemctl stop wpa_supplicant.service
systemctl disable wpa_supplicant.service

# Start/Enable iwd
systemctl start iwd.service
systemctl enable iwd.service


iwctl

# Inside the iwd console
station device wlan0 set-property Powered on # Probably not neccessary

station station wlan0 scan                   # Scan available networks
station station wlan0 get-networks           # List available networks
station station wlan0 connect "NETWORK"      # Connect to desired network
station station wlan0 show                   # Confirm  that you are connected
```


