# Windows-11-Autounattend-XML

This repository contains an `autounattend.xml` for a mostly unattended Windows 11 Pro installation on UEFI/GPT systems.

## What this autounattend does

The file automates Windows Setup across the `windowsPE`, `specialize`, and `oobeSystem` passes.

### 1) Language and regional settings

- UI language: `en-US`
- Keyboard layout: `0409:00020409` (US International)
- System/User locale: `nl-NL`
- Time zone: `W. Europe Standard Time`

These settings are applied in WinPE, specialize, and OOBE to keep setup and first boot consistent.

### 2) Disk partitioning and formatting (Disk 0 is wiped)

The target disk is `Disk 0` and is fully erased (`WillWipeDisk=true`).

Partitions created:

1. EFI System Partition: `512 MB`, `FAT32`, label `System`
2. Microsoft Reserved (MSR): `16 MB`
3. Recovery Partition: `1024 MB`, `NTFS`, label `Recovery`, recovery TypeID
4. Windows Partition: remaining space, `NTFS`, drive letter `C`, label `Windows`

### 3) OS image selection and install target

- Installs image named: `Windows 11 Pro`
- Installs to: `Disk 0`, `Partition 4` (the `C:` Windows partition)
- Setup UI behavior for disk/image actions: `OnError`

### 4) Licensing and key handling

- EULA acceptance is automated: `AcceptEula=true`
- Product key is prefilled with the generic Windows 11 Pro install key (`VK7JG-NPHTM-C97JM-9MPGT-3V66T`)

Note: this generic key is used to install Pro edition and does not activate Windows by itself.

### 5) OOBE behavior

Current OOBE settings are:

- `HideEULAPage=false`
- `HideOnlineAccountScreens=false`
- `HideWirelessSetupInOOBE=false`
- `HideOEMRegistrationScreen=true`
- `ProtectYourPC=1`

This means the install is not fully zero-touch during OOBE. Some user interaction can still be required for EULA/account/network screens.

## High-level flow

```mermaid
flowchart TD
	A[Boot from Windows media with autounattend.xml] --> B[windowsPE pass]
	B --> B1[Set WinPE language and locale]
	B --> B2[Wipe Disk 0]
	B2 --> B3[Create GPT partitions: EFI, MSR, Recovery, Windows]
	B3 --> B4[Format and label partitions]
	B4 --> B5[Select image: Windows 11 Pro]
	B5 --> B6[Install OS to Disk 0 Partition 4]
	B6 --> C[specialize pass]
	C --> C1[Apply locale and timezone]
	C1 --> D[oobeSystem pass]
	D --> D1[Re-apply locale and timezone]
	D1 --> D2[OOBE screens follow configured visibility]
	D2 --> E[First logon ready]
```

## Important safety note

Because `WillWipeDisk=true` on `Disk 0`, all existing data on Disk 0 will be destroyed during setup.
