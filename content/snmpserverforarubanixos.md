# SNMP Server for Aruba on NixOS — Telegraf → InfluxDB2 → Grafana

> ⚠️ **WARNING: This file contains real credentials (SNMP auth/priv passwords).**
> Anyone with read access to this file has the Aruba SNMP v3 keys. Treat this file
> as sensitive, keep it out of version control if possible, and do not commit it to a
> shared or public repository.

This runbook documents the full stack for monitoring Aruba Instant APs via SNMP,
from the SNMP CLI walk to the Telegraf → InfluxDB2 → Grafana pipeline. All commands
and code below are given in order and are intended to be used as written.

---

## 1. SNMP CLI — verify devices directly

Install the SNMP tools:

```bash
nix-shell -p net-snmp
```

Walk the Aruba client table (devices and clients) using SNMPv3 `authPriv`:

```bash
snmpwalk -v3 -l authPriv -u ArubaSNMP -a SHA -A 'YOUR_PASSWORD_HERE' -x AES -X 'YOUR_PASSWORD_HERE' -Ont 192.168.1.20 1.3.6.1.4.1.14823.2.3.3.1.2.4 | head -40
```

Walk the same Aruba client table (same OID, `1.3.6.1.4.1.14823.2.3.3.1.2.4`):

```bash
snmpwalk -v3 -l authPriv -u ArubaSNMP -a SHA -A 'YOUR_PASSWORD_HERE' -x AES -X 'YOUR_PASSWORD_HERE' 192.168.1.20 1.3.6.1.4.1.14823.2.3.3.1.2.4 | head -40
```

Walk a different MIB tree on the device:

```bash
snmpwalk -v3 -l authPriv -u ArubaSNMP -a SHA -A 'YOUR_PASSWORD_HERE' -x AES -X 'YOUR_PASSWORD_HERE' 192.168.1.20 1.3.6.1.2.1.99
```

Full device dump to a file:

```bash
snmpbulkwalk -v3 -l authPriv -u ArubaSNMP -a SHA -A 'YOUR_PASSWORD_HERE' -x AES -X 'YOUR_PASSWORD_HERE' 192.168.1.20 .1 > snmp_full_dump.txt
```

---

## 2. Install Telegraf

Install the apt prerequisites and the InfluxDB GPG key first (see §4):

```bash
sudo apt update
sudo apt install snmp snmp-mibs-downloader
```

Add the official InfluxData GPG key and repository:

```bash
curl --silent --location -O https://repos.influxdata.com/influxdata-archive.key

gpg --show-keys --with-fingerprint --with-colons ./influxdata-archive.key 2>&1 \
| grep -q '^fpr:\+24C975CBA61A024EE1B631787C3D57159FC2F927:$' \
&& cat influxdata-archive.key \
| gpg --dearmor \
| sudo tee /etc/apt/keyrings/influxdata-archive.gpg > /dev/null \
&& echo 'deb [signed-by=/etc/apt/keyrings/influxdata-archive.gpg] https://repos.influxdata.com/debian stable main' \
| sudo tee /etc/apt/sources.list.d/influxdata.list

sudo apt-get update && sudo apt-get install telegraf
```

Edit the Telegraf config:

```bash
sudo nano /etc/telegraf/telegraf.conf
```

```ini
[[inputs.snmp]]
  agents = ["udp://192.168.1.20:161"]
  timeout = "5s"
  retries = 2

  ## SNMPv3 Configuration
  version = 3

  ## Security Name (Username)
  sec_name = "ArubaSNMP"

  ## Security Level (noAuthNoPriv, authNoPriv, authPriv)
  ## 'authPriv' provides both authentication and encryption (Highly Recommended)
  sec_level = "authPriv"

  ## Authentication Protocol (MD5 or SHA)
  auth_protocol = "SHA"
  ## Authentication Password
  auth_password = "YOUR_PASSWORD_HERE"

  ## Privacy (Encryption) Protocol (DES, AES)
  priv_protocol = "AES"
  ## Privacy Password
  priv_password = "YOUR_PASSWORD_HERE"

[[inputs.snmp.table]]
   name = "aruba_instant_clients"
   # Base table OID
   oid = ".1.3.6.1.4.1.14823.2.3.3.1.2.4"

   # Suffix .1.1: Client MAC Address (Acts as a unique tag)
   [[inputs.snmp.table.field]]
     name = "client_mac"
     oid = ".1.3.6.1.4.1.14823.2.3.3.1.2.4.1.1"
     is_tag = true

   # Suffix .1.3: Client IP Address
   [[inputs.snmp.table.field]]
     name = "client_ip"
     oid = ".1.3.6.1.4.1.14823.2.3.3.1.2.4.1.3"

   # Suffix .1.4: AP IP Address (The AP the client is linked to)
   [[inputs.snmp.table.field]]
     name = "connected_ap_ip"
     oid = ".1.3.6.1.4.1.14823.2.3.3.1.2.4.1.4"

   # Suffix .1.5: Client Device Name (e.g., iPhone, ErebOS)
   [[inputs.snmp.table.field]]
     name = "device_name"
     oid = ".1.3.6.1.4.1.14823.2.3.3.1.2.4.1.5"
```

---

## 3. Install InfluxDB2

```bash
curl --silent --location -O https://repos.influxdata.com/influxdata-archive.key

gpg --show-keys --with-fingerprint --with-colons ./influxdata-archive.key 2>&1 \
  | grep -q '^fpr:\+24C975CBA61A024EE1B631787C3D57159FC2F927:$' \
  && cat influxdata-archive.key | gpg --dearmor \
  | sudo tee /etc/apt/keyrings/influxdata-archive.gpg > /dev/null \
  && echo 'deb [signed-by=/etc/apt/keyrings/influxdata-archive.gpg] https://repos.influxdata.com/debian stable main' \
  | sudo tee /etc/apt/sources.list.d/influxdata.list

sudo apt update && sudo apt install influxdb2
```

Start and check the service:

```bash
sudo systemctl enable --now influxdb
systemctl status influxdb
```

Initialize and read the token:

```bash
influx setup

grep token ~/.influxdbv2/configs
```

---

## 4. Install Grafana

```bash
sudo apt install -y apt-transport-https software-properties-common wget
sudo mkdir -p /etc/apt/keyrings
sudo wget -O /etc/apt/keyrings/grafana.asc https://apt.grafana.com/gpg-full.key
sudo chmod 644 /etc/apt/keyrings/grafana.asc
echo "deb [signed-by=/etc/apt/keyrings/grafana.asc] https://apt.grafana.com stable main" \
  | sudo tee /etc/apt/sources.list.d/grafana.list
sudo apt update && sudo apt install -y grafana
sudo systemctl enable --now grafana-server
```

---

## Notes

- `192.168.1.20` is the Aruba Instant AP management IP used throughout.
- Security name: `ArubaSNMP`. Security level: `authPriv`. Auth = SHA, Auth password = `YOUR_PASSWORD_HERE`. Priv = AES, Priv password = `YOUR_PASSWORD_HERE`.
- Primary monitored OID (Aruba client table): `1.3.6.1.4.1.14823.2.3.3.1.2.4`.
