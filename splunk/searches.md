# Splunk investigation searches

These are example searches derived from the screenshots. Select the relevant capture dates in Splunk’s time picker. The screenshots contain separate training examples and lab runs. The searches have not been executed against the original event store.

## Check collection by host and source

```spl
index=endpoint
| stats count by host source sourcetype
| sort host source
```

Find the Windows Security source and check whether Sysmon Operational appears. A configured index or input alone cannot confirm ingestion.

## Review individual logons before counting them

```spl
index=endpoint source="WinEventLog:Security" (EventCode=4624 OR EventCode=4625)
| sort 0 _time
| table _time host ComputerName EventCode Account_Name Source_Network_Address Logon_Type Failure_Reason _raw
```

Start with both successes and failures. Inspect the raw record when a field is blank or contains multiple account names. Compare target host, source, account, and time before describing a sequence.

## Check account-creation and membership events

```spl
index=endpoint source="WinEventLog:Security" (EventCode=4720 OR EventCode=4732 OR EventCode=4726)
| sort 0 _time
| table _time host EventCode _raw
```

Look for the account created during the test, the group that received the account, and any later deletion. A missing result also warrants checking the time window, source name, audit policy, and forwarder coverage.
