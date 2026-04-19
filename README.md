# ION-DTN over KISS/AX.25 Packet Radio

DTN file transfer over amateur packet radio using NASA JPL's ION-DTN, LTP, and AX.25/KISS via TNC devices.

## Architecture

```
bpsendfile → ION BP → LTP → ionserialcla → AX.25/KISS → TNC → RF
RF → TNC → AX.25/KISS → ionserialcla → LTP → ION BP → bprecvfile
```

`ionserialcla` is a custom ION CLA that links directly against `libltp`, handling both TX and RX on a single serial port. It wraps LTP segments in AX.25 UI frames with callsign addressing, KISS-encodes them, and writes to the TNC. On receive, it decodes KISS/AX.25 and feeds segments back into ION's LTP engine.

## Structure

```
ion-dtn-kiss/
├── cla/              ionserialcla source and Makefile
├── config/           ION configuration per node
│   ├── node_a/       ipn:1, G4DPZ-1
│   ├── node_b/       ipn:2, G4DPZ-2
│   └── node_c/       ipn:3, G4DPZ-3 (future)
├── scripts/          Node start scripts
├── docs/             Architecture, setup guides, roadmap
├── tools/            Wireshark dissector, link simulator
├── contact_plans/    Contact plan definitions
├── logs/             ION log output
└── data/             Bundle storage
```

## Quick Start

```bash
# Build the CLA (requires ION-DTN compiled nearby)
cd cla && make

# Start Node B (receiver) first
export ION_SERIAL_DEBUG=1
./scripts/start_node_b.sh /dev/tty.usbmodemXXX

# On Node B, start file receiver
cd /tmp/ion_node_b && bprecvfile ipn:2.1 1

# Start Node A (sender)
export ION_SERIAL_DEBUG=1
./scripts/start_node_a.sh /dev/tty.usbmodemYYY

# Send a file
cd /tmp/ion_node_a
bpsendfile ipn:1.1 ipn:2.1 /path/to/file
```

## Key Parameters (1200 baud)

| Parameter | Value | Reason |
|-----------|-------|--------|
| LTP segment size | 64 bytes | TNC3 truncates larger frames |
| Aggregation size | 256 bytes | Smaller blocks recover faster |
| OWLT | 30-60 seconds | Slow link needs patience |
| TX pacing | ~783ms/frame | Auto-calculated from 1200 baud RF |

## Hardware

- Mobilinkd TNC3/TNC4 or Kantronics KPC-9612+
- Yaesu FT-817 or Icom IC-9100
- Mac or Linux host with ION-DTN compiled

## Callsigns

Every AX.25 frame carries source and destination callsigns in the header, satisfying amateur radio identification requirements.

## Licence

Apache License 2.0
