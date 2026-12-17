# KQL Detection Library

> **Status: 80% complete, pending screenshots.**
> The 20 queries, the index, the guides, the Atomic Red Team notes and the header checker are done. I have not run the lab yet. Every query is marked `status: untested`. Results and tuning notes say "Pending lab run" or are written as what I expect to see. Screenshots are marked "Screenshot pending". I will add them after I run the lab and redact them first.

This is my lab library of Kusto Query Language (KQL) hunts for Microsoft Sentinel and Microsoft Defender XDR. The hunts are mapped to MITRE ATT&CK. I run them against my own lab tenant and my own lab VM, with simulated activity only.

Nothing in this repository is a tested detection yet. The results tables are marked as pending on purpose. I add screenshots, rows and lessons only after I produce them. I will not invent a finding to fill a gap.

This repo does not build the Sentinel workspace. I use the workspace from [SentinelHomeSOCLab](https://github.com/Sasa021/SentinelHomeSOCLab) and I do not create a second one for these queries.

## What this shows

When the lab is finished, the repo can show that I can:

- Write KQL against real Sentinel and Defender tables.
- Map a hunt to a current ATT&CK technique.
- Generate the matching activity on a lab VM I own, with Atomic Red Team or a small manual step.
- Say whether the query fired, and what would make it noisy.

It does not show that the queries are production ready. A row in a lab is not an incident.

## What is still pending

- Running each query against my lab data, one at a time, with its matching test.
- The 15 screenshots in [docs/screenshot-checklist.md](docs/screenshot-checklist.md).
- The Tested and Fired columns in [detections-index.md](detections-index.md). They say "Pending lab run" for now.
- The tuning notes in each query. They hold what I expect for now, and I replace them with what I really kept.
- The report from [docs/report-template.md](docs/report-template.md).

## Skills and tools

- KQL in Microsoft Sentinel Logs and in Defender XDR advanced hunting
- Windows Security auditing (`SecurityEvent` IDs such as 4625, 4720, 4732 and 1102)
- Defender tables (`DeviceProcessEvents`, `DeviceFileEvents`)
- Entra ID sign in logs (`SigninLogs`), if the tenant can export them
- MITRE ATT&CK Enterprise
- Atomic Red Team and Invoke-AtomicRedTeam, on the lab VM only
- The Azure Monitor Agent collection I already set up in SentinelHomeSOCLab

I prefer free tiers. I read the cost section in [docs/lab-guide.md](docs/lab-guide.md) before I enable a connector. Ingestion can cost money after a trial ends. A daily cap is part of the lab, not an optional extra.

## ATT&CK techniques

ATT&CK v19 renumbered two techniques used here. Clear Windows Event Logs is **T1685.005** (previously T1070.001). Disable or Modify Tools is **T1685** (previously T1562.001). This repo uses the current IDs.

Some techniques sit in more than one tactic. The folder is the tactic used for the hunt. The query header names the technique ID.

| Technique | Name | Folder in this repo |
| --- | --- | --- |
| T1110.001 | Brute Force: Password Guessing | credential-access |
| T1110.003 | Brute Force: Password Spraying | credential-access |
| T1003.001 | OS Credential Dumping: LSASS Memory | credential-access |
| T1003.002 | OS Credential Dumping: Security Account Manager | credential-access |
| T1059.001 | Command and Scripting Interpreter: PowerShell | execution |
| T1105 | Ingress Tool Transfer | command-and-control |
| T1136.001 | Create Account: Local Account | persistence |
| T1098.007 | Account Manipulation: Additional Local or Domain Groups | persistence |
| T1053.005 | Scheduled Task | persistence |
| T1543.003 | Windows Service | persistence |
| T1547.001 | Registry Run Keys / Startup Folder | persistence |
| T1685.005 | Clear Windows Event Logs | defense-impairment |
| T1685 | Disable or Modify Tools | defense-impairment |
| T1082 | System Information Discovery | discovery |
| T1087.001 | Account Discovery: Local Account | discovery |
| T1057 | Process Discovery | discovery |
| T1049 | System Network Connections Discovery | discovery |
| T1021.001 | Remote Desktop Protocol | lateral-movement |
| T1074.001 | Local Data Staging | collection |

T1053.005 is also Execution and Privilege Escalation. T1098.007, T1543.003, and T1547.001 are also Privilege Escalation.

The full list of files, with the Tested and Fired columns marked pending, is [detections-index.md](detections-index.md).

## Architecture

I do not need a new Azure resource for this repo. Queries read data the Sentinel lab already collects, plus Defender advanced hunting if the lab VM is onboarded.

```mermaid
flowchart LR
  labVm[Lab VM]
  ama[Azure Monitor Agent]
  sentinel[Sentinel workspace]
  mde[Defender for Endpoint]
  hunting[Defender XDR advanced hunting]
  kql[KQL files in this repo]
  review[Analyst review]

  labVm --> ama --> sentinel
  labVm --> mde --> hunting
  mde -.->|optional raw events| sentinel
  kql --> sentinel
  kql --> hunting
  sentinel --> review
  hunting --> review
```

The dotted line is optional. Streaming Defender raw events into Sentinel copies data I can already search in advanced hunting, and it can increase the ingestion bill. For this lab, run `DeviceProcessEvents` and `DeviceFileEvents` queries in the Defender portal.

`SecurityEvent` and `SigninLogs` use `TimeGenerated`. Defender device tables use `Timestamp`. That difference is expected.

## Repo structure

```
LICENSE
README.md
detections-index.md
.gitignore
detections/credential-access/
detections/execution/
detections/persistence/
detections/defense-impairment/
detections/discovery/
detections/lateral-movement/
detections/collection/
detections/command-and-control/
docs/lab-guide.md
docs/screenshot-checklist.md
docs/report-template.md
docs/atomic-red-team-testing.md
evidence/README.md
tools/validate-kql-headers.py
```

Each `.kql` file starts with a header:

```
// name:
// attack_technique:
// data_source:
// description:
// false_positives:
// tuning_notes:
// atomic_test:
// status:
```

`tuning_notes` starts with "Pending lab run" and says what I expect. I replace it with what I actually kept after I run the query. `status` stays `untested` until I have run that query. Check the files with:

```bash
python3 tools/validate-kql-headers.py
```

On Windows I can use `py -3 tools\validate-kql-headers.py`.

## How to reproduce

Lab only. My tenant, my VM, no employer data and no customer data.

1. Read [docs/lab-guide.md](docs/lab-guide.md) and set a daily cap before I hunt.
2. Confirm `SecurityEvent` is arriving in the Sentinel workspace from SentinelHomeSOCLab.
3. Onboard the lab VM to Defender only if I want the `Device*` queries. Use advanced hunting rather than a second copy of the data in Sentinel.
4. Follow [docs/atomic-red-team-testing.md](docs/atomic-red-team-testing.md). Run one test at a time on the lab VM, then run the cleanup for that test.
5. Save screenshots under `evidence/` using the names in [docs/screenshot-checklist.md](docs/screenshot-checklist.md). Redact IPs, tenant IDs, emails, and secrets.
6. Fill the Tested and Fired columns in [detections-index.md](detections-index.md) only for queries I ran.
7. Write the report from [docs/report-template.md](docs/report-template.md).

Planning time is in the lab guide. A first pass of the safe discovery hunts is an afternoon if the workspace already exists. Credential dumps and log clearing need a snapshot and a separate sitting.

## Results

Status: Pending lab run.

I will not paste sample rows here. For each query I test, I record the date, the atomic test or the manual step, whether it fired, and the evidence file name. The "What I expect" column is my plan and not an observed result.

| Group | Queries | What I expect | Date tested | Fired (yes/no) | Evidence file |
| --- | --- | --- | --- | --- | --- |
| Credential access | 4 | The brute force and spray checks should fire on a small manual test. The LSASS and SAM checks should fire on the atomic test command line, even if Defender blocks the action | Pending lab run | Pending lab run | Screenshot pending |
| Execution and command and control | 2 | Both should fire on the atomic test. Admin scripts and updates may add noise | Pending lab run | Pending lab run | Screenshot pending |
| Persistence | 5 | Each should fire on its matching atomic test. Installers will add noise to the Run key, task and service checks | Pending lab run | Pending lab run | Screenshot pending |
| Defense impairment | 3 | Should fire only on the matching test. The Security log clear check may show no rows unless I clear the Security log | Pending lab run | Pending lab run | Screenshot pending |
| Discovery | 4 | Should fire, but they are noisy by design. I expect to need a parent process pivot | Pending lab run | Pending lab run | Screenshot pending |
| Lateral movement | 1 | My own RDP sessions will show until I tune my management address out | Pending lab run | Pending lab run | Screenshot pending |
| Collection | 1 | Should fire on the zip test. Browser and installer archives add noise | Pending lab run | Pending lab run | Screenshot pending |

Screenshot pending: one query in Sentinel Logs after its atomic test, with the time range visible (evidence/12-query-after-test.png).

Screenshot pending: a query that returns an empty grid, with the query text visible (evidence/13-empty-result.png).

## Lessons learned

### From planning and building

These come from how I built the library. They are not results from a run.

- **Table names differ.** `SecurityEvent` and `SigninLogs` use `TimeGenerated`. Defender device tables use `Timestamp`. I keep this in mind when I move a query between portals.
- **Technique IDs move.** ATT&CK v19 renumbered two techniques I use, so I use the current IDs and say so.
- **A header on every query helps.** Each file says what it hunts, what could be a false positive and what I tested. The checker script keeps the headers honest.
- **Starter thresholds are low on purpose.** They let a tiny lab test show up. They are not production values.
- **One test at a time.** I run one atomic test, then clean it up before the next.

### What I expect to learn from the run

Pending lab run. After the lab I will write these in my own words:

- Which hunt was too noisy to alert on.
- Which test did not show up, and what might explain it.
- What I would change in a threshold or an exclusion.
- Which atomic tests I would not run again.

## About me

Mosa Mofokeng, Cyber Security Analyst in Cape Town. I hold the ISC2 Certified in Cybersecurity (CC) certification and a NEMISA Certificate of Completion for the Microsoft SC-200 Security Operations Analyst Associate course, and I am constantly in pursuit of skills, knowledge, and opportunities.

- LinkedIn: [linkedin.com/in/mosa-m-159919264](https://www.linkedin.com/in/mosa-m-159919264)
- GitHub: [github.com/Sasa021](https://github.com/Sasa021)
