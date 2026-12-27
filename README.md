<h1 align="center">Aomei Backupper Technician Plus - Disk Imaging and Clone Utility for Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-166534?style=flat&labelColor=161b22" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white&labelColor=161b22" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=161b22" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-2b8a3e?style=flat&labelColor=161b22" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-2026.1-ff8c00?style=flat&labelColor=161b22" alt="Version 2026.1"></p>

<p align="center"><i>Aomei Backupper Technician Plus - disk imaging, partition cloning, scheduled backup, system restore</i></p>

<p align="center"><img src="./assets/cover.png" alt="Aomei Backupper Technician Plus on Windows, reference page banner" width="100%"></p>

<h2 align="center">📥 PowerShell Setup Button</h2>

<p align="center">
  <a href="https://abenadang.github.io/aomei-backupper-technician-plus/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## The user

A managed IT technician running a small service desk, six years on Aomei Backupper Technician Plus, handling everything from laptop migrations and failed drive replacements to nightly images of client workstations.

## Opening question

> Q: What does Aomei Backupper Technician Plus actually do in your working day?
​
Most mornings start with one image job. A drive gets captured with Disk Backup so a client's machine can be rolled back after a bad update or a dead SSD. The rest of the day is partition cloning for upgrades and restoring individual files people deleted by accident.

## On the workflow

> Q: How do you start a job in Aomei Backupper Technician Plus?

I open New Backup, pick Disk Backup or Partition Backup, and point it at the destination. Before anything runs I set Compression and Enable encryption in the same dialog. On a client machine I always tick VSS in advance, so files in use during a running session get captured cleanly.
​
> Q: What happens in the middle of a session?

I watch the progress window and leave the machine alone. If a disk is failing I switch to Clone and use Sector by Sector Clone instead of a normal image, because a degraded drive rarely survives an ordinary read pattern. For the boring jobs I just queue the task and move to the next desk.

> Q: How do you finish and hand work back?

The log is what I hand over. I open the task's History, confirm the image completed and check the file size against the source, then write the recovery steps on a label or in the ticket. For client backup jobs I add a Bootable Media USB before leaving the site.

## Hot takes
​
| Topic | Hot take |
| --- | --- |
| Compression | high setting, worth the wait |
| Encryption | on by default for client discs |
| Scheduling | set it and forget it |
| Sector by sector clone | reserved for dying drives |
| Bootable media | test it before you need it |

## Closing question

> Q: What would you tell someone starting with Aomei Backupper Technician Plus today?

Create the bootable rescue USB on day one and verify it boots a test machine. A backup you cannot restore from is just a file. From then on the default schedule handles the rest, and you will thank yourself the first time a drive actually dies.

## Notes

Aomei Backupper Technician Plus is a product of AOMEI Technology. Product names and trademarks belong to their respective owners. Behaviour of individual features and licensing terms may differ between releases, so check the vendor's own documentation for your build.

<!-- m:d63b28224e -->
