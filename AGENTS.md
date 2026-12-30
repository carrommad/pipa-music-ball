# pipa-music-ball — Agent Guide

M5Stack Atom S3 (MPU6886 6-DoF IMU) bio-kinetic sphere instrument: 30 Hz MicroPython UDP streamer → Python asyncio WebSocket bridge → browser 3D visualizer & microtonal Web Audio synth.

## Key Paths (skip `gallery/`, `README.md` unless asked)
- `atom_s3_accel_udp.py` — MicroPython firmware on Atom S3 (packs `<ffff` UDP datagrams: ax, ay, az, mag)
- `udp_ws_bridge.py` — Python asyncio UDP-to-WebSocket broker
- `visualizer.html` — standalone browser 3D trajectory dashboard & Web Audio synth
- `osc_receiver_test.py` — receiver test helper
- `secrets.py.example` — Wi-Fi & target IP template

## Verify
- Local/Termux syntax: `python3 -m py_compile atom_s3_accel_udp.py udp_ws_bridge.py osc_receiver_test.py`

## Guardrails
- Never commit `secrets.py` (contains Wi-Fi SSID/password).
- Keep the binary `<ffff` UDP struct format synchronized between `atom_s3_accel_udp.py` and `udp_ws_bridge.py`.
- `atom_s3_accel_udp.py` runs on MicroPython; do not import CPython-only libraries there.
