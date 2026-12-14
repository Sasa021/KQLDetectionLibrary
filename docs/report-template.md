# Detection lab report

Status: Pending lab run. I replace every "Pending lab run" with my own notes after the lab. Delete any section I did not do, and write one line that says I skipped it. Do not invent rows, counts, or host names.

| Field | My answer |
| --- | --- |
| Author | Pending lab run |
| Date | Pending lab run |
| Lab repo | https://github.com/Sasa021/KQLDetectionLibrary |
| Sentinel lab | https://github.com/Sasa021/SentinelHomeSOCLab |
| Workspace name | Pending lab run |
| Azure region | Pending lab run |
| Lab VM name | Pending lab run |
| Windows version | Pending lab run |

## 1. Purpose

Pending lab run. One short paragraph on what I wanted to show. A useful version says I wrote KQL, mapped it to ATT&CK, and checked it on my own lab VM.

## 2. Scope

In scope:

- My lab tenant and the Sentinel workspace from SentinelHomeSOCLab.
- My lab VM.
- The queries I actually ran.

Out of scope:

- Any employer or customer tenant.
- Production data.
- Queries still marked "Pending lab run" in `detections-index.md`.

## 3. Environment

Pending lab run. Record the connectors that were connected, the daily cap I set, and whether Defender advanced hunting was available. If Entra sign-in export was blocked by a license, say that here. Do not paste tenant IDs, subscription IDs, or workspace IDs.

## 4. Cost and cleanup

Pending lab run. Say whether I saw charges in Cost Management, whether the daily cap stayed on, and which lab accounts, tasks, services, and files I removed. If I restored a snapshot, say so.

## 5. Tests

One row per test I performed. Until then the row below stays as it is. I add rows. Do not fill them with guesses.

| Query file | ATT&CK | Action I ran | Time range I used | Fired (yes/no) | Evidence file |
| --- | --- | --- | --- | --- | --- |
| Pending lab run | Pending lab run | Pending lab run | Pending lab run | Pending lab run | Screenshot pending |

## 6. Results

Pending lab run. For each `yes`, describe the row in my own words: event ID or file name, account, and computer. Cover IPs and emails. For each `no`, say how long I waited and what I would check next. An empty result is allowed.

Do not paste a screenshot that is not in `evidence/`.

## 7. False positives I saw

Pending lab run. Only list noise I actually observed. If I saw none, write that I did not judge false positives yet, because the lab window was short.

## 8. Lessons learned

Pending lab run. Answer these in my own words:

- Which hunt was too noisy to alert on?
- Which test failed to show up, and what might explain it?
- What would I change in a threshold or an exclusion?
- Which atomic test should a later student skip?

## 9. What I would tell a hiring manager

Pending lab run. Three to six sentences. Stick to what I ran. Do not say the library detected an intrusion.

## Appendix

List the evidence files I committed. Example format, with my real file names only:

- `evidence/01-sentinel-workspace.png`: workspace overview, subscription covered.
