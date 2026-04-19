# Tools

## DTN Link Simulator

`sim/sim_link.py` creates a virtual serial link between two ION nodes using pseudo-terminals, with configurable delay, bandwidth, packet loss, and contact schedules. No radio hardware needed.

```bash
python3 sim/sim_link.py --delay 0.05 --baud 1200 --loss 0.02 --verbose
```

See `sim/README.md` for full documentation.

## Wireshark KISS/AX.25/LTP Dissector

`kiss_ltp_dissector.lua` decodes the KISS → AX.25 → LTP protocol stack in Wireshark.

Install by copying to your Wireshark personal plugins folder:
```bash
mkdir -p ~/.local/lib/wireshark/plugins/
cp kiss_ltp_dissector.lua ~/.local/lib/wireshark/plugins/
```

See comments in the file for capture instructions.
