# MountCraft

<p align="center"> <img src="assets/app-icon/penguin.png" width="128" height="128" alt="MountCraft icon: an engraved penguin on an orange rounded square"> </p>
<h1 align="center">MountCraft</h1>
<p align="center"> <b>Linux disk management; an open-source, clean-room reimplementation of Paragon Linux disk utilities for Windows.</b>
 Mount, inspect, repair, and format Linux file systems (such as Ext4) on Windows via WSL,
 with automatic drive mapping, partition details, and built-in diagnostics. Open source and yours. </p>
<p align="center"> <img alt="Windows 10 / 11" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6?style=flat-square"> <img alt="WSL" src="https://img.shields.io/badge/backend-WSL%20%28Ubuntu%29-E95420?style=flat-square"> <img alt="Clean-Room" src="https://img.shields.io/badge/approach-clean--room-2f7bf5?style=flat-square"> <img alt="License: TBD" src="https://img.shields.io/badge/license-TBD-3a3a3a?style=flat-square"> </p>


<p align="center"> <img src="docs/screenshot-disco.png" alt="MountCraft main view showing Disco locale (E:) mounted with Linux Ext4 metadata, partition details, and mount controls" width="100%"> 
 <sub>Mounted Linux Ext4 volume exposed via WSL, with volume metadata, partition table fields, and mount controls.</sub> </p>
[!NOTE] Independent clean-room project. MountCraft is not affiliated with, endorsed by, or associated with Paragon Software Group or any other commercial vendor.
<p align="center"> <a href="#features">Features</a> · <a href="#settings--wsl">Settings & WSL</a> · <a href="#get-started">Get started</a> · <a href="#clean-room-notes">Clean-room</a> · <a href="#license-and-credits">License</a> </p>


<table> <tr> <td width="25%" valign="top"> <h3>💽 Direct mounting</h3> Assign automatic or manual drive letters on Windows and access volumes through <code>\wsl.localhost\Ubuntu\mnt\wsl...</code>. </td> <td width="25%" valign="top"> <h3>🔍 Volume inspector</h3> Read file system type (<code>Linux Ext4</code>), label, block size, volume UUID, state, capacity bar, and partition attributes. </td> <td width="25%" valign="top"> <h3>🐧 WSL-backed</h3> Uses Microsoft's WSL with Ubuntu—free, and set up automatically by the app if missing. </td> <td width="25%" valign="top"> <h3>🛡️ Safe controls</h3> Toggle auto-mount or read-only mode per volume, inspect logs, and export diagnostics before filing an issue. </td> </tr> </table>


Features
<table> <tr> <td width="50%" valign="top"> <img src="docs/screenshot-disco.png" alt="MountCraft volume inspector for Disco locale (E:)" width="100%"> 
 <sub><code>Disco locale (E:)</code> · 931.51 GB · Linux Ext4 · 4096-byte blocks</sub> <h3>Inspect volumes and partitions</h3> View volume path, file system (<code>Linux Ext4</code>), label, block size (<code>4096 byte (8 settori)</code>), volume UUID, state (<code>Chiuso correttamente</code>), and space usage (total, used, free). 

 Partition details include type (<code>Primary, Linux Native (83)</code>), GUID type (<code>N/A</code>), <code>PARTUUID</code>, partition number, and sector range. </td> <td width="50%" valign="top"> <img src="docs/screenshot-impostazioni.png" alt="MountCraft settings screen showing startup, progress window, auto-refresh, language, and WSL controls" width="100%"> 
 <sub>Application settings, language selector, and WSL status (<code>Pronto (Ubuntu)</code>)</sub> <h3>Configure once, stay out of the way</h3> Start minimized with Windows to auto-mount configured drives, keep the progress window open on warnings/errors, auto-refresh connected disks (or trigger <em>Aggiorna l'elenco</em> from the <code>...</code> menu), and switch UI language (<code>Italiano</code>). 

 Includes <b>Salva il registro</b> and <b>Segnala un problema</b> for reproducible bug reports. </td> </tr> </table>


Settings & WSL
Monta automaticamente quando disponibile: mounts matching volumes automatically (subject to Windows confirmation).
Monta in sola lettura: prevents accidental writes during inspection.
Lettera di unità: choose <code>Automatica</code> or assign a drive letter; option changes take effect on the next mount.
WSL integration: checks status (<code>Pronto (Ubuntu)</code>), supports <b>Aggiorna WSL</b> and <b>Verifica di nuovo</b>, and installs WSL + Ubuntu automatically if absent.
Quick actions: <b>Controlla file system</b>, <b>Formatta</b>, <b>Apri cartella</b>, and <b>Monta / Smonta</b>.
Get started
Requirements
Windows 10 / 11 with administrator privileges for full disk access.
WSL (Windows Subsystem for Linux) with Ubuntu (installed automatically by MountCraft if missing).
Run from source or release
git clone https://github.com/<your-username>/MountCraft.git
cd MountCraft
Launch MountCraft and approve full disk access when prompted by Windows.
Open Impostazioni → WSL, il componente Linux di Microsoft and confirm the status reads <code>Pronto (Ubuntu)</code>.
Connect a Linux-formatted disk (such as <code>Ext4</code>) to inspect and mount its volumes.
[!IMPORTANT] Data safety: Back up important data before running file system checks or formatting. Use read-only mounting when inspecting unfamiliar disks.
Clean-room notes
MountCraft is developed as an independent, clean-room open-source utility without proprietary binaries, source code, assets, or strings extracted from commercial disk suites.
License and credits
Add your chosen LICENSE file (for example MIT, Apache-2.0, or GPL-3.0) and update the badge at the top of this file.
<sub>Paragon is a trademark of its respective owner. MountCraft is an independent open-source project and is not affiliated with, sponsored by, or endorsed by Paragon Software Group.</sub>
