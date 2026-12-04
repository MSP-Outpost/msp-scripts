# Windows client repair ticket record

Use this record to hand a Windows repair or Active Directory lockout ticket to another technician. Record what was observed before the change, the reason to proceed or hold, and the test that proves the original symptom is gone. Store logs in the client’s approved ticket or evidence store. Use asset aliases and excerpts in tickets that may be shared outside the client team.

## Copy into the ticket

```text
Client / ticket / technician:
Asset, Windows build or AD domain, and a client-approved identifier:
Original symptom and reproduction step:
Scope, first seen (timezone), and business impact:
Check run, host or domain controller, time window, and evidence location:
What the output supports, and evidence gaps:
Decision (proceed, hold or escalate), owner, and approval reference if needed:
What changed, when, and by whom:
Verification of original symptom and observation window:
Outstanding risk, next check, or closure owner:
```

## Worked ticket · Windows image repair

**Fictional example.** A Windows 11 workstation at Alder Dental fails the same monthly update twice after restart. The technician records the KB identifier, OS build and update error, then runs the script in scan mode against that workstation. The scan reports a repairable component store. This supports trying an image repair during the approved maintenance window. The update error alone would not establish that.

The repair run reports that a source file could not be found. The technician keeps the repair result and relevant DISM log excerpt, then pauses the job. The endpoint lead checks which repair source policy applies and selects an approved source that matches the installed Windows release and servicing level. The next repair succeeds, and SFC reports no remaining integrity violations. After any required restart, the technician retries the original update and confirms its successful installation in Update History. If the update still fails, the ticket stays open for patch troubleshooting, with the new update error attached.

**Record at handoff:** Endpoint lead owns source selection and the next run. The service desk owns the update retry and sends the verified result to the client contact. Store the pre- and post-repair results with their timestamps and the update-history evidence.

[Outpost Windows image repair guide](https://mspoutpost.com/scripts/repair-windows-image) · [Microsoft Windows image servicing](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/repair-a-windows-image?view=windows-11) · [Microsoft repair source setup](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/configure-a-windows-repair-source?view=windows-11)

## Worked ticket · Recurring Active Directory lockout

**Fictional example.** A Northwind staff member is locked out after connecting in the morning. The desk records the domain, affected account and lockout time in UTC. The read-only monitor reports one recent 4740 event naming the same client workstation as caller on two occurrences. The desk preserves the event timestamps and queries the workstation owner about jobs that run when the machine reconnects. Caller name is a place to start. It cannot identify which process submitted an old password.

The client's endpoint administrator finds a job running under the affected user's identity. Its recorded failures line up with both timestamps. The administrator changes the job's credential through the client's approved process, then checks that the job completes. The desk confirms a normal sign-in and follows the case through the next scheduled run. A monitor result with no caller name would leave the source unresolved. Check the query permissions, relevant controller logs, coverage window and audit policy before ruling out a source.

**Record at handoff:** The endpoint administrator owns the job and keeps the evidence with the client. The desk owns checking for another lockout during the same scheduled window. The ticket contains event references and timestamps without passwords or raw authentication exports.

[Outpost account lockout investigation guide](https://mspoutpost.com/scripts/test-account-lockout-source) · [Microsoft event 4740 and caller field](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4740) · [Microsoft failed sign-in event 4625](https://learn.microsoft.com/en-us/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4625)
