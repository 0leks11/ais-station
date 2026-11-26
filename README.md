# ais-station

Coastal VHF AIS receiving station (Batumi–Poti, Georgia) built on a Raspberry Pi and an RTL-SDR dongle.

## Scope

- Capture local Class A/B AIS traffic (161.975 MHz and 162.025 MHz) within VHF line-of-sight.
- Decode NMEA (`!AIVDM`) messages locally for vessel tracks and port-call history.
- Optionally forward the raw feed to reciprocal networks ([AISHub](https://www.aishub.net/), [AISdb / Meridian](https://aisdb.meridian.cs.dal.ca/doc/receiver.html)).

Note: a coastal receiver only covers the local VHF horizon (~20–40 NM depending on antenna height and terrain). Global tracking of specific vessels by MMSI is a separate backend task (e.g. via [aisstream.io](https://aisstream.io/)).

## Hardware (Budget Build)

| Component | Source | Notes | Link |
| :--- | :--- | :--- | :--- |
| Raspberry Pi + 5V PSU + SD card | Existing | Pi 3/4/5; stable 5V 3A PSU needed for USB SDR | — |
| RTL-SDR USB dongle (RTL2832U + 1ppm TCXO, SMA) | Temu | Metal case with TCXO to avoid 25 kHz channel drift; avoid non-TCXO DVB-T sticks | [V4 listing](https://www.temu.com/kr-en/-v4-r828d-rtl2832u-1ppm----radio-dongle---compatible--with-sma-connector-aluminum-case--frequency-coverage-no-tuner-compatible-with--software-for-radio-broadcasting-streaming-hacking-surveillance-compatible-with--software--radio-receiver-g-601099663907963.html), [V3 listing](https://www.temu.com/om-en/-v3-rtl2832u-r860-operating-in--khz-1-7-ghz-frequency-range--with-a-1-ppm--and-ing-b-2-0-and-bias-tee-g-606687331232139.html) |
| RG58C/U 50 Ohm coax (1–5 m) | Edison (Tbilisi) | 6.50 GEL; keep cable short to limit 162 MHz loss | [RG58C/U](https://edisonstore.ge/shop/cables-and-wires/coaxial/cable-rg58c-u/) |
| SMA male plug for RG58 (Normal Polarity) | DAC (Tbilisi) | 3.60–6.40 GEL; confirm male center pin (`NP`, not `RP-SMA`) | [SMA-011NP](https://dac.ge/en/?product=4945), [SMA-013NP](https://dac.ge/en/?product=4946) |
| DIY 162 MHz antenna | DIY / scrap | Flower Pot coax dipole or 1/4-wave ground plane | — |
| Airtight enclosure (optional, outdoor mount) | Edison / DAC | 4.40–25.80 GEL; verify Pi dimensions | [Edison box](https://edisonstore.ge/shop/enclosures-and-their-parts/airtight/mounting-box/), [DAC Z59](https://dac.ge/en/?product=4975) |

No LNA or bandpass filter in the initial build — a broadband LNA in a port city typically overloads the RTL-SDR with FM broadcast and nearby VHF signals.

## DIY 162 MHz Antenna Options

1. **Flower Pot coaxial dipole** (recommended for balcony/mast, needs only the SMA plug at the SDR end):
   - Built from one continuous piece of RG-58 coax inside a 20–25 mm PVC pipe.
   - Top exposed center conductor (braid removed, dielectric kept): ~412 mm.
   - Bottom sleeve (intact jacket + braid): ~403 mm.
   - Choke balun directly below bottom section: 4–5 tight turns of coax around ~25–32 mm form.
2. **1/4-wave ground plane** (scrap 1.5–2.5 mm² solid copper wire + [BNC panel socket](https://edisonstore.ge/shop/connectors-and-plugs/highfreq/50ky-bnc-socket-panel-holder-q9-female-video-bnc-connector-oscilloscope-socket-signal-source-female/) + [BNC screw plug](https://dac.ge/en/?product=4666) + [SMA-BNC adapter](https://dac.ge/en/?product=3023)):
   - Vertical radiator: ~440 mm.
   - 4 radials: ~460 mm each, bent down at ~45°.

## Planned Software Stack

- **Decoder:** [AIS-catcher](https://github.com/jvde-github/AIS-catcher) (simultaneous dual-channel 161.975 / 162.025 MHz decoding on one RTL-SDR).
- **Forwarding:** UDP NMEA output to AISHub (requires 7-day avg >= 10 unique vessels, >= 90% uptime, <= 10 s delay) and/or AISdb `mproxy-client`.
- **Local storage:** SQLite/PostgreSQL for vessel tracks and port calls; logs in `tmpfs` to avoid SD card wear.
