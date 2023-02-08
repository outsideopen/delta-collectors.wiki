# Configuration

```bash
# $HOME/delta/.env
DELTA_API_TOKEN=<Token>                         # Required
DELTA_API_URL=http://localhost:4000/api/upload

DELTA_VERSION=latest
CANARY_VERSION=latest                           # Releases are old, only use latest

DELTA_LOG_LEVEL=INFO                            # Valid options [DEBUG|INFO|WARN|ERROR]

HYDRANT_IP=<ip>                                 # Used by Canary to ignore scans by the hydrant

# NETDISCOVER Options
DELTA_NETDISCOVER_SHOULD_RUN=true

# NETDISCOVER_LOCAL Options
DELTA_NETDISCOVER_LOCAL_SHOULD_RUN=true

# NMAP Options
DELTA_NMAP_SHOULD_RUN=true

# HYDRA Options
DELTA_HYDRA_SHOULD_RUN=true
DELTA_HYDRA_NETWORK_INTERFACE=eth0
DELTA_HYDRA_TASKS=4
DELTA_HYDRA_PASSWORDS=data/common-passwords.txt
DELTA_HYDRA_SNMP_WORD_LIST=data/snmp-word-list.txt
DELTA_HYDRA_USER_LIST=data/user-list.txt
DELTA_HYDRA_SERVICES="ssh snmp rdp"
DELTA_HYDRA_RDP_PORTS="3389"
DELTA_HYDRA_SNMP_PORTS="161"
DELTA_HYDRA_SSH_PORTS="22"

# WIFI_AUTH Options
DELTA_WIFI_AUTH_SHOULD_RUN=true
DELTA_WIFI_AUTH_SSID=<ssid>

```
