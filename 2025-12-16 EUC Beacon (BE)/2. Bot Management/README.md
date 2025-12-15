# Use-Case : Whitelisting IP Ranges for Bot Management

## Description
Usage of a dataset containing IP Subnets as whitelisting mechanism to prevent Tenable scans to be blocked by default Bot Management behavior.

## CLI Snippet

Create patset for Tenable IPs​

```
add policy dataset DATASET_IP_TENABLE ipv4​

bind policy dataset DATASET_IP_TENABLE 54.93.254.128/26
bind policy dataset DATASET_IP_TENABLE 3.67.7.128/25
bind policy dataset DATASET_IP_TENABLE 3.124.123.128/25
bind policy dataset DATASET_IP_TENABLE 18.194.95.64/26
bind policy dataset DATASET_IP_TENABLE 13.115.104.128/25
bind policy dataset DATASET_IP_TENABLE 35.73.219.128/25
bind policy dataset DATASET_IP_TENABLE 13.213.79.0/24
bind policy dataset DATASET_IP_TENABLE 18.139.204.0/25
bind policy dataset DATASET_IP_TENABLE 54.255.254.0/26
bind policy dataset DATASET_IP_TENABLE 13.210.1.64/26
bind policy dataset DATASET_IP_TENABLE 3.106.118.128/25
bind policy dataset DATASET_IP_TENABLE 3.26.100.0/24
bind policy dataset DATASET_IP_TENABLE 3.108.37.0/24
bind policy dataset DATASET_IP_TENABLE 3.98.92.0/25
bind policy dataset DATASET_IP_TENABLE 35.182.14.64/26
bind policy dataset DATASET_IP_TENABLE 3.251.224.0/24
bind policy dataset DATASET_IP_TENABLE 18.168.180.128/25
bind policy dataset DATASET_IP_TENABLE 18.168.224.128/25
bind policy dataset DATASET_IP_TENABLE 3.9.159.128/25
bind policy dataset DATASET_IP_TENABLE 35.177.219.0/26
bind policy dataset DATASET_IP_TENABLE 34.201.223.128/25
bind policy dataset DATASET_IP_TENABLE 44.192.244.0/24
bind policy dataset DATASET_IP_TENABLE 44.206.3.0/24
bind policy dataset DATASET_IP_TENABLE 54.175.125.192/26
bind policy dataset DATASET_IP_TENABLE 13.59.252.0/25
bind policy dataset DATASET_IP_TENABLE 18.116.198.0/24
bind policy dataset DATASET_IP_TENABLE 3.132.217.0/25
bind policy dataset DATASET_IP_TENABLE 13.56.21.128/25
bind policy dataset DATASET_IP_TENABLE 34.223.64.0/25
bind policy dataset DATASET_IP_TENABLE 35.82.51.128/25
bind policy dataset DATASET_IP_TENABLE 35.86.126.0/24
bind policy dataset DATASET_IP_TENABLE 35.93.174.0/24
bind policy dataset DATASET_IP_TENABLE 44.242.181.128/25
bind policy dataset DATASET_IP_TENABLE 15.228.125.0/24
bind policy dataset DATASET_IP_TENABLE 51.112.93.0/24
bind policy dataset DATASET_IP_TENABLE 162.159.129.83/32
bind policy dataset DATASET_IP_TENABLE 162.159.130.83/32
bind policy dataset DATASET_IP_TENABLE 162.159.140.26/32
bind policy dataset DATASET_IP_TENABLE 172.66.0.26/32
```
​
Create expression to match client IP against the dataset​

```
add policy expression EXP_PL_IP_TENABLE CLIENT.IP.SRC.TYPECAST_TEXT_T.EQUALS_ANY("DATASET_IP_TENABLE")​
```
​​


Add to whitelist BOT MgMt Profile assuming it is created already named "GW-BOT-MGMT-Profile"​

```
bind bot profile GW-BOT-MGMT-Profile -whiteList -type EXPRESSION -value "EXP_PL_IP_TENABLE &&​
HTTP.REQ.HEADER(\"User-Agent\").CONTAINS(\"Tenable-Scan-CustomerID\")" ​-log ON -enabled ON -logMessage "Tenable Scan"
```