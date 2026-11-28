# Windows Troubleshooting Portfolio
**James Kwabena Incoom | IT Support and Network Support**

Practical evidence of investigating Windows startup problems, checking firmware boot settings, reviewing recovery options, and inspecting laptop hardware. This collection documents informal PC support and personal learning. Several laptops appear in the evidence, so images are grouped by observation rather than presented as one complete repair timeline.

## Skills demonstrated
- Recording startup symptoms and exact error messages.
- Reviewing firmware boot priority and storage detection.
- Accessing Windows Recovery Environment and identifying recovery tools.
- Starting a memory diagnostic and recognizing the need for final results.
- Identifying laptop memory and storage components.
- Recording Windows sign-in, desktop access, update status and memory information.
- Distinguishing observations, possible explanations and verified outcomes.

## Case 1 — HP Windows startup failure
**Observed** — Recovery screen reports error `0xc0000185` and says a required device is disconnected or inaccessible.

**Impact** — Windows cannot start normally at the moment captured.

**Assessment** — The screen establishes a startup failure. It does not identify a failed SSD, a corrupt boot configuration, or a particular driver as the cause.

**Next investigation** — Record the device model, check storage detection in firmware, establish backup and encryption status, and choose appropriate Windows recovery options. Record each change and result before attempting another step.

**Outcome** — Error documented. Final cause and resolution remain unverified for this HP laptop.

![HP recovery error](evidence/01-hp-recovery-error.jpg)

## Case 2 — ThinkPad network boot and firmware settings
**Observed** — Intel Boot Agent tries to establish a network link. The firmware boot list places PCI LAN first, with an ADATA SU800 storage entry fifth.

**Assessment** — Network-first boot priority is a plausible explanation for the network boot attempt. The storage entry establishes detection at capture time, rather than disk health or bootability.

**Next investigation** — Confirm the intended OS disk and its boot mode, record existing settings, test the correct local boot entry using the one-time boot menu, and capture the result. Persistent failure requires further storage and boot investigation.

**Outcome** — Boot configuration documented. No screenshot proves a saved boot-order change or the resulting boot outcome.

![Network boot](evidence/02-thinkpad-network-boot.jpg)
![Firmware boot order](evidence/03-thinkpad-boot-order.jpg)

## Recovery and diagnostic evidence
The following images are additional observations. Their device-to-case association and exact sequence are not fully established.

| Evidence | Confirmed observation | Limit of evidence |
| --- | --- | --- |
| Recovery options | Startup Repair, Command Prompt, System Restore and other tools are available | No completed repair report |
| Memory diagnostic | Test started at 0%, pass 1 of 2 | No final pass/fail result |
| Welcome screen | Windows reached the welcome stage | No desktop or stability test in that photo |
| Desktop and Windows Update | A PC reached the desktop and displayed update status | No proof every case was repaired or all security coverage was current |
| Task Manager | Memory usage, speed and slot information are visible | No baseline or measured performance gain |
| Hardware photograph | SO-DIMM and M.2 storage are visible | No proof of component replacement or failure |

See [the captioned photo gallery](EVIDENCE.md) and [the investigation log](TROUBLESHOOTING_LOG.md).

## Wider practical experience
In separate support work, I have used bootable Windows USB media, assisted with Windows installations, investigated startup problems and checked SSD connections. My study practice also includes SFC and DISM. These activities are background experience, and this photo set does not prove that each was performed on each pictured laptop.

## Safe workflow for future cases
1. Confirm permission to work on the device and agree the scope.
2. Record symptoms, device identity, recent changes, existing settings and backup status.
3. Preserve important files and secure any required BitLocker recovery key before recovery operations.
4. Verify the correct disk and installation media before making changes. Resetting, formatting and reinstalling can remove data.
5. For physical inspection, shut down, disconnect power, follow the model service manual, isolate the internal battery as directed and use ESD precautions.
6. Apply one justified change, record the exact result and reassess.
7. Validate repeated boots, sign-in, devices, connectivity, applications, updates and user data before closing a case.

## Closure checklist — still to document for each device
- [ ] Device-specific repair steps and exact result recorded
- [ ] Final memory and storage diagnostic results retained
- [ ] Repeated normal boots completed
- [ ] Drivers, networking and relevant applications checked
- [ ] User files and backup checked
- [ ] Supported operating-system and security-update coverage verified
- [ ] User confirms normal operation

The Windows 10 update screenshot is historical evidence. Its “up to date” label alone does not establish current support or security coverage. Microsoft ended standard Windows 10 support on October 14, 2025. Edition and Extended Security Updates eligibility need separate verification.

## References
- [Microsoft Windows Recovery Environment](https://support.microsoft.com/en-us/windows/experience/backup-recovery/windows-recovery-environment)
- [Microsoft Startup Repair](https://support.microsoft.com/en-us/windows/experience/startup-boot/startup-repair)
- [Microsoft recovery options](https://support.microsoft.com/en-us/windows/experience/backup-recovery/recovery-options-in-windows)

## Evidence handling
Original filenames have been replaced with descriptive names. Images are retained without retouching. The unrelated internship request form was excluded because it contains contact details and does not document Windows troubleshooting. Device labels remain visible in the hardware photograph. Review them and confirm the device owner's permission before publishing that photo.
