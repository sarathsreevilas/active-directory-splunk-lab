# 1 · Lab build and log collection

The lab places a Windows workstation, a Windows Server domain controller, an Ubuntu Splunk server, and a Kali test machine on a private network. The table uses the host configuration and domain-join screens for the final addresses and domain name. The supplied planning sketch assigned the same address to Splunk and Active Directory, and the setup wizard showed an earlier proposed domain name.

| System | Lab configuration | Evidence |
|---|---|---|
| Windows Server / Active Directory | 192.168.10.7. The directory console shows the mydfir.local domain and Jenny Smith in the IT organizational unit. | [Server address](../evidence/01-build/domain-controller-ip.png) · [Directory user](../evidence/01-build/directory-user.png) |
| Windows 10 target-PC | 192.168.10.100/24, gateway 192.168.10.1, DNS 192.168.10.7. Windows confirms a successful join to MYDFIR.LOCAL. Pointing the client at domain DNS lets it locate domain services. | [Client network](../evidence/01-build/client-dns.png) · [Join confirmation](../evidence/01-build/domain-join.png) |
| Ubuntu / Splunk Enterprise | The static network configuration specifies 192.168.10.10/24. Splunk Web shows the same host on port 8000. | [Network configuration](../evidence/01-build/splunk-network.png) · [Splunk Web](../evidence/02-collection/splunk-web.png) |
| Kali | The eth0 interface shows 192.168.10.250/24. This gives the analyst an address to compare with Windows authentication records. | [Kali interface](../evidence/01-build/kali-ip.png) |

## From Windows events to Splunk

1. The Windows forwarder configuration shown in the training material routes Application, Security, System, and Sysmon Operational events to the endpoint index. The Sysmon stanza requests XML rendering. [Forwarder input example](../evidence/02-collection/forwarder-inputs.png)
2. The Splunk receiver setup shows TCP port 9997 entered for forwarded data. Port 8000 serves the browser interface. [Receiver setup](../evidence/02-collection/receiving-port.png)
3. The index management screen shows the endpoint index active with zero events at that moment. A separate search capture shows 2,687 events with the host field TARGET-PC, including a Windows Security event. The captures have different dates. The search demonstrates how to check indexed data. Verifying Sysmon ingestion specifically requires a result from the Sysmon channel. [Index settings](../evidence/02-collection/endpoint-index.png) · [Host results](../evidence/02-collection/host-results.png)

[Continue to the authentication investigation](02-authentication.md)
