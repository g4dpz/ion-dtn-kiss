# ION Configuration

Per-node ION-DTN configuration for LTP over serial AX.25/KISS.

- **node_a/**: ipn:1, G4DPZ-1 (source)
- **node_b/**: ipn:2, G4DPZ-2 (destination/relay)
- **node_c/**: ipn:3, G4DPZ-3 (future)

The `ltprc` span line controls the serial CLA. The `DEVICE` placeholder is replaced by the start script with the actual serial port path.
