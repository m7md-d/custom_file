# custom file

A simple C program that writes a laptop configuration structure to a binary file.

## Build and Run
```bash
gcc customfile.c -o msi
./msi
```

## Verification

You can verify the binary content using `hexdump`:
```bash
❯ hexdump msi.lap
0000000 0009 13e2 0100
0000006
```

## Data Structure
- **CPU**: 9 (`0x0009`)
- **GPU**: 5090 (`0x13e2`)
- **RAM**: 256 (`0x0100`)
