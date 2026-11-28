# 3 · Atomic Red Team and Microsoft Defender

These September 13, 2026 lab captures record separate account-creation and PowerShell exercises. They illustrate two different sources of evidence: what the test runner reports and what endpoint protection detects.

## Local account creation · T1136.001

| Test output | Observed result |
|---|---|
| Command-prompt user creation | Windows rejected the password under the configured policy. The test returned exit code 2. |
| PowerShell user creation | The output lists the test account as enabled and reports exit code 0. |
| Local administrator creation | The output reports successful completion. The .NET test explicitly identifies NewLocalUser and reports adding it to Administrators. |

![Atomic Red Team account-creation outcomes](../evidence/04-endpoint/local-account-tests.png)

**Detection follow-up.** Look for Security event 4720 for account creation and 4732 for addition to a local security group. Match the new account SID to the member SID, check the destination group and actor, and look for event 4726 to verify cleanup. The screenshot describes a cleanup action in the test logic. It does not show an independent deletion audit event.

## PowerShell · T1059.001

The console shows mixed outcomes, including process-start errors and an alternate-data-stream test that reported exit code 0. Windows Security lists several severe, active detections at 3:52 PM on the displayed host clock, including Trojan:PowerShell/Mimikatz.A. The detection name alone does not establish credential access, and the screen asks the operator to start recommended actions.

![Defender detections alongside PowerShell test output](../evidence/04-endpoint/defender-alerts.png)

**Detection follow-up.** Review Defender Operational events 1116 and 1117 for the detection and subsequent protection action. Match the resource path, detection identifier, host, and time to the test. Use Sysmon process creation records where available to establish which process actually ran. The forwarder example collects Sysmon and Security logs; collecting Defender Operational events in Splunk requires that channel to be ingested as well.
