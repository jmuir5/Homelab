# <Title: Homelab Backup System>

*last updated: 10/12/2026 · Whole Homelab*

## Summary

2-4 sentences: the problem, what you did, and the headline result
(with numbers). Someone should be able to stop reading here.

## Background and goal
Currently my system does not have any backups, and is not resillant against data corruption or drive failure. 
Previously this was a risk I was willing to accept as the data whas what I considered low value, and the amount of manual re-configuration that would have been required would have been low. Ultimately there was no unique data that I cared about losing. 
As time has gone on and as my homelab has advanced, that statement is no longer true. In partiular, using Nextcloud has introduced unique data of which loss would be deeply felt, and the amount of services that would need to be reconfigured is beyond an acceptable level, especially OPNsense and Proxmox. 
In order to address this gap in my security, the goals for my backup system are as follows:
- [] Create a backup system 
  - [] Data requirements:
    - [] All unique data is backed up (e.g. Nextcloud data)
    - [] All service configuration data is backed up
    - [] Any other data back up status will be determined based on recovery difficulty vs size 
    - [] Backup system supports between 250GB and 1TB of backups / data 
    - [] Backup data is saved on a daily basis
    - [] Cost of backup is as low as is feasable
    - [] Backups are encrypted(?)
  - [] Multiple backups:
    - [x] Live Data
    - [] Local backup
      - [] Live data and local backup do not share any hardware
    - [] Remote backup
  - [] Monitoring: notification in the event that a backup fails

Once the back up system has been established, I will conduct a test restoration of each area to ensure the backups are successful. 

## Starting state (baseline)
- X gb of unique/nextcloud data [evidence]
- x MB of service configuration data [evidence]
- 0 Backups (only live copy of data ) 

## Approach
- Identify data assets that need to be backed up (unique assets, service configuration data)

- How you decided what to do and in what order
- Alternatives considered and why you chose this one
- Tools and references (benchmarks, docs, framework)

## Implementation
- Numbered steps or a short table of changes
- Key commands/config (sanitised), with a one-line "why" for each
- Problems hit and how you fixed them (this is the valuable part)

## Verification
- How you proved it works (re-scan, test, restore drill, alert fired)
- Evidence: before-and-after screenshots or numbers

## Results
- Table: metric | before | after
- What improved, and what didn't

## Trade-offs and limitations
- Risks you accepted, controls you skipped on purpose and why
- What this does NOT protect against

## Lessons learned and next steps
- What you'd do differently
- Follow-ups (link to roadmap items)

## References
- Benchmarks, docs, standards (MITRE ATT&CK, CIS, vendor docs)

Backups

- What's protected and why: assets, data classification, what happens if it's lost.
- Requirements: RPO (how much data loss is acceptable) and RTO (how long recovery may take), even as rough targets.
- Design: the 3-2-1 idea (copies, media types, offsite), tools and schedule, retention, encryption, where the keys live and how they're backed up.
- Threat angle: protection against ransomware, such as immutable or offline copies and credentials that can't delete backups.
- Restore test: the most important section. Show a real restore, with timings and what you verified. A backup you haven't restored isn't proven.
- Monitoring: how you know a backup failed (Wazuh alert on job failure, for instance).