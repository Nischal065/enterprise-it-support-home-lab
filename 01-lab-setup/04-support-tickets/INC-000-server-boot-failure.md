# INC-000: Windows Server VM Boot Failure

## Incident Details

- Incident ID: INC-000
- Date: 17 December 2026
- Category: Virtualisation / Operating System
- Priority: Medium
- Environment: VMware Workstation Pro
- Affected Device: DC01
- Status: Resolved

## Problem Description

The Windows Server virtual machine failed to boot
during the initial operating system installation.

The UEFI boot manager reported "No Media" for both
the virtual NVMe disk and SATA CDROM drive before
attempting a network boot.

## Initial Troubleshooting

1. Examined the UEFI boot manager messages.
2. Attempted to boot from the virtual CDROM drive.
3. Checked the VMware CD/DVD configuration.
4. Verified that Connect at power on was enabled.
5. Inspected the selected ISO filename.
6. Compared the ISO type with the required
   Windows Server installation media.

## Root Cause

The selected ISO was a Windows Server Languages
and Optional Features package rather than a
bootable operating system installation image.

Incorrect ISO identifier:

SERVER_LOF_PACKAGES_OEM

## Resolution

1. Powered off the virtual machine.
2. Accessed the Microsoft Evaluation Centre.
3. Downloaded the Windows Server Evaluation ISO.
4. Replaced the incorrect ISO in VMware settings.
5. Powered on the virtual machine.

Correct ISO:

SERVER_EVAL_x64FRE_en-us.iso

## Verification

The virtual machine successfully booted into
Microsoft Server Operating System Setup.

The language and keyboard selection screen
confirmed that the installation media was working.

The boot incident was resolved. Operating system
installation is a separate activity.

## Customer Communication

The virtual machine could not start because the
selected installation file contained additional
Windows features rather than the operating system.

I replaced it with the correct installation image
and verified that Windows Setup started successfully.

## Preventive Measures

- Verify ISO filenames before installation.
- Confirm that installation media is bootable.
- Download software from official sources.
- Check virtual CD/DVD connection settings.

## Skills Demonstrated

- Structured technical troubleshooting
- UEFI boot diagnostics
- VMware virtual machine administration
- Installation media verification
- Root cause analysis
- Incident documentation
- Clear technical communication

## Evidence

### Boot Failure

![Boot failure](../07-screenshots/05-server-boot-failure.png.png)

### Incorrect ISO Configuration

![Incorrect ISO](../07-screenshots/06-incorrect-iso-configuration.png.png)

### Successful Boot After Resolution

![Successful boot](../07-screenshots/07-server-boot-resolved.png.png)
