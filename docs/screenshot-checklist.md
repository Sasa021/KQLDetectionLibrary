# Screenshot checklist

Status: all 15 screenshots are pending. I take them myself. Do not download a sample image and do not edit a row into an empty result.

Save the files in `evidence/` with the names below. Read [evidence/README.md](../evidence/README.md) before I commit them. Redact IP addresses, tenant IDs, subscription IDs, workspace IDs, email addresses, and secrets.

If I skip a step, do not create a fake image. Write one sentence in the report that says I skipped it and why.

1. **`evidence/01-sentinel-workspace.png`** (Screenshot pending)
   Microsoft Sentinel overview for the workspace from SentinelHomeSOCLab. The workspace name and resource group must be readable. Cover the subscription ID and tenant ID.

2. **`evidence/02-daily-cap.png`** (Screenshot pending)
   Log Analytics workspace, Usage and estimated costs, with the daily cap turned on. The cap value must be readable.

3. **`evidence/03-windows-security-events-connector.png`** (Screenshot pending)
   The Windows Security Events data connector page. The status must be visible (Connected, or the exact status the portal shows if it is not connected).

4. **`evidence/04-entra-signin-connector.png`** (Screenshot pending)
   The Microsoft Entra ID connector page with the Sign-in logs checkbox visible. If the tenant cannot export sign-in logs, capture the message that says so. That is a real result.

5. **`evidence/05-audit-policy.png`** (Screenshot pending)
   Administrator command prompt on the lab VM showing `auditpol /get` for Logon, User Account Management, Security Group Management, and Security System Extension. Success and Failure settings must be readable.

6. **`evidence/06-defender-device-onboarded.png`** (Screenshot pending)
   Defender portal device inventory with the lab VM onboarded. Cover any tenant or user email in the corner. If I am not using Defender for this lab, skip this file and say so in the report.

7. **`evidence/07-sentinel-query.png`** (Screenshot pending)
   Sentinel Logs with one `.kql` file pasted in full, the time range set to Last 7 days, and the Run control visible. The result grid can be empty if I have not run the matching test yet. The query file name must be written in the report next to this shot.

8. **`evidence/08-defender-hunting-query.png`** (Screenshot pending)
   Defender XDR advanced hunting with a `DeviceProcessEvents` or `DeviceFileEvents` query visible and the time range visible. Skip this file if the lab VM is not onboarded, and say so in the report.

9. **`evidence/09-atomic-showdetails.png`** (Screenshot pending)
   `Invoke-AtomicTest` with `-ShowDetails` for one test, before I run it. The technique ID, test number, and test name must be readable.

10. **`evidence/10-atomic-prereqs.png`** (Screenshot pending)
    `-CheckPrereqs` output for that same test. If there are no prerequisites, the command output saying so is enough.

11. **`evidence/11-atomic-execution.png`** (Screenshot pending)
    The test running on the lab VM. Cover any password the tool prints. Prefer a test from the safe list in [atomic-red-team-testing.md](atomic-red-team-testing.md).

12. **`evidence/12-query-after-test.png`** (Screenshot pending)
    The matching query after the test, with the time range visible. If a row fired, the computer name and the command line or event ID must be visible, with IPs and emails covered. If no row fired, keep the empty grid. Do not add a row in an editor.

13. **`evidence/13-empty-result.png`** (Screenshot pending)
    A query in a window where I did not perform the matching action, or a query I expected to stay quiet. The empty grid and the query text must both be visible. Write the file name of the query in the report.

14. **`evidence/14-atomic-cleanup.png`** (Screenshot pending)
    Cleanup output for the test in screenshot 11, plus a check that the change is gone. Examples: `net user` no longer lists the lab account, `schtasks /query` does not list the test task, or Windows Security shows real time protection on again.

15. **`evidence/15-detections-index.png`** (Screenshot pending)
    `detections-index.md` after I have filled Tested and Fired only for queries I actually ran. Cells for queries I did not run must still say "Pending lab run".
