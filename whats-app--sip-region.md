#IP address of region site and SIP trunk service

### Regional signaling SIP gateway

You must allow the following specified site's IP address range and ports on the firewall for SIP signaling traffic. This is important if your numbers may be in different edge locations. Without this parameter, NXCLOUD has no guarantee from which edge site signaling and media comes out.

Also note that these IP addresses are used for firewall configuration only and not all IP addresses will send call requests at the same time. However, your SIP infrastructure should be ready to receive signaling traffic from these IP addresses. See our wa calling configuration documentation for more details.

### SINGAPORE Gateways

#### The region is specified as SG

| ip address     | port | supported protocols |
| -------------- | ---- | ------------------- |
| 34.87.85.184   | 6030 | UDP                 |
| 35.198.204.114 | 6030 | UDP                 |

| FQDN                        | Supported protocols |
| --------------------------- | ------------------- |
| cli-ivp-cluster.nxcloud.com | UDP                 |

More regional sites will be opened in the future
