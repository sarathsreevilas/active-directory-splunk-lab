# Active Directory SOC lab with Splunk and Atomic Red Team

How would a SOC analyst investigate repeated Windows logon failures when a successful logon also appears in the search? This guided home lab brings together Active Directory, Splunk Enterprise, Sysmon collection settings, and endpoint tests in VirtualBox.

The authentication sample contains **20 failed logons and one successful logon** across two host values. An expanded record identifies the lab account `MYDFIR\tsmith`, workstation `kali`, and source IP `192.168.10.250`. A separate Atomic Red Team exercise shows a local account added to Administrators and Defender detections during PowerShell testing.

![Distribution of Windows Security event codes in Splunk](evidence/03-authentication/event-counts.png)

| Read in order | What it covers |
|---|---|
| [1 · Lab build and collection](reports/01-lab-build.md) | Network layout, domain join, DNS, forwarder inputs, and the difference between configuring collection and verifying ingestion |
| [2 · Authentication investigation](reports/02-authentication.md) | Failed and successful logons, NTLM evidence, the RDP hypothesis, and how to verify event order |
| [3 · Atomic Red Team and Defender](reports/03-endpoint-tests.md) | Local account creation, group membership, PowerShell test outcomes, and what Defender reported |
| [Splunk searches](splunk/searches.md) | Read-only searches for reproducing the analysis with matching lab data |

**Lab credit and scope.** Based on MyDFIR’s Active Directory Project. The material combines lab-build captures and training examples from different dates. The reports identify what each capture supports. Follow-up searches are provided for practice.
