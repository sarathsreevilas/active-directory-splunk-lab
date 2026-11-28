# 2 · Investigating Windows logons in Splunk

**Question.** Does the evidence support repeated password attempts and a successful RDP session using the lab account tsmith?

**Assessment.** The evidence supports investigating a successful authentication alongside repeated failures. The expanded Windows record links tsmith to the Kali source. The grouped counts alone cannot establish the order, target account, or source of all 20 failures. A separate client-side test capture reports RDP success against 192.168.10.100:3389 as tsmith. That capture contains a visible password and is omitted from this repository.

## Evidence

| Windows Security event | Count in the selected results | Analyst interpretation |
|---|---:|---|
| 4625 | 20 | Failed logons. Inspect each record’s target account, failure reason, source, and destination. |
| 4624 | 1 | Successful logon. The logon type and target host help distinguish a remote interactive session from network authentication. |
| 4634 | 1 | Logon session ended. Correlate its logon ID on the same host before assigning it to this user. |
| 4776 | 1 | Credential validation. Check the account, workstation, and result code. |

[Splunk event counts](../evidence/03-authentication/event-counts.png)

The expanded record shows the new logon account **MYDFIR\\tsmith**, logon ID **0x1E9C789**, workstation **kali**, and source address **192.168.10.250**. It identifies **NtLmSsp** as the logon process, **NTLM** as the authentication package, and **NTLM V2** as the package version. The visible fields do not include logon type. The RDP configuration screen shows Jenny Smith and Terry Smith selected in the Remote Desktop Users dialog. That screen documents the access setup in progress.

![Expanded logon showing the account and network fields](../evidence/03-authentication/logon-detail.png)

[RDP user selection](../evidence/01-build/rdp-users.png)

## How to verify the sequence

1. Retrieve the individual 4625 and 4624 events in the relevant capture window. Sort by event time and record the time zone.
2. Compare target account, destination computer, and source address. Read the target account under **New Logon** or **Account For Which Logon Failed** because the same event may also contain a subject account.
3. Inspect the successful event for logon type 10 (RemoteInteractive) and check Terminal Services session records on the target. An NTLM network logon can occur during authentication without establishing that the desktop session opened.
4. If these records agree, document the first failure, last failure, success, and session activity. For a production case, also verify whether the source and account were authorized and scope similar activity across other accounts.

[Investigation searches](../splunk/searches.md) · [Continue to endpoint tests](03-endpoint-tests.md)
