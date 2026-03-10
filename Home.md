Welcome to the cpq4800 wiki.

## Documentation

- [[BOOTSECT.BIN contents|BOOTSECT.BIN-contents]]
- [[Computer identification checks|Computer-identification-checks]]
- [[Serial number validation|Serial-number-validation]]
- [[ZIP password decoding|ZIP-password-decoding]]

## Key Findings

- The ZIP password for the recovery archives is **`SMDCONSUMER`**, encoded in
  `.SCP` script files using a three-step scheme: length prefix in the low 5
  bits of the first byte, XOR each payload byte with `0x03`, then reverse.
- The serial number screen accepts any 12-character alphanumeric string -- the
  real access control is the UIA sector written at the factory, not the serial
  itself.
- All protection-relevant executables are compressed with either PKLITE
  (`QR.EXE`, `CPQZ.EXE`) or DIET (`UIABOMWR.EXE`) and must be unpacked
  before patching.

## ISO Details

| Field            | Value                                                         |
| ---------------- | ------------------------------------------------------------- |
| Volume ID        | `WAN05921Q8`                                                  |
| Format           | ISO 9660:1999 (level 4), El Torito                            |
| Boot media       | 1.44 MB floppy emulation (`BOOTSECT.BIN`)                     |
| Supported models | Presario 4808, Presario 4816                                  |
| OS               | Windows 95 OEM                                                |
| Archive          | [Internet Archive](https://archive.org/details/wan-05921-q-8) |