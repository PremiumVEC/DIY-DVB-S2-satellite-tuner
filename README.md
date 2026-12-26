# DIY DVB-S2 Satellite Tuner

A DIY USB satellite tuner designed to bring free-to-air satellite television directly to a Linux-based computer or home server.

The goal of this project is to build an affordable satellite tuner from scratch, allowing users to watch, record and manage satellite television through applications such as Jellyfin, Tvheadend and VLC.

> [!NOTE]
> This project is currently in the research and development stage. Hardware and software compatibility have yet to be tested.

## Why am I building this?

While building my own home media server, I wanted to integrate live satellite television directly into Jellyfin.

After researching commercially available DVB-S2 tuners, I found that most were either too expensive or difficult to find locally.

So I decided to build my own.

This project will document the entire development process, including hardware design, component selection, firmware development, PCB design, testing and troubleshooting.

## Project Goals

- Receive free-to-air DVB-S and DVB-S2 satellite channels.
- Connect directly to a computer through USB.
- Support Linux DVB drivers.
- Integrate with Jellyfin and Tvheadend.
- Allow individual channel selection.
- Stream television over a local network.
- Eliminate internet data consumption for satellite broadcasts.
- Support live TV recording.
- Maintain original broadcast quality.
- Keep manufacturing costs as low as possible.
- Eventually design a custom PCB and enclosure.

## How It Works

```mermaid
flowchart TD
    A[Satellite Dish] --> B[LNB]
    B --> C[Coaxial Cable]
    C --> D[RF Tuner]
    D --> E[DVB-S2 Demodulator]
    E --> F[USB Controller]
    F --> G[Linux Server]
    G --> H[Tvheadend]
    H --> I[Jellyfin]
    I --> J[Television]
    I --> K[Computer]
    I --> L[Mobile Device]
```

The tuner receives satellite signals through a coaxial cable. The demodulator converts the received signal into an MPEG transport stream, which is then transferred to the computer through USB.

Linux DVB provides the interface for controlling the tuner, while Tvheadend manages frequencies, channels and recordings.

Jellyfin provides the user interface for watching television across multiple devices.

## Proposed Hardware

| Component | Purpose |
|-----------|---------|
| BSBE2-401A NIM | Satellite tuner and demodulator module |
| CX24118 | RF tuning |
| CX24116 | DVB-S2 demodulation |
| CY7C68013A FX2LP | USB 2.0 communication |
| Voltage regulators | Component power management |
| LNB power controller | Satellite polarization and band selection |
| F-Type connector | Satellite coaxial input |
| Custom PCB | Hardware integration |
| External DC power supply | Device power |
| Custom enclosure | Hardware protection |

The CX24118 and CX24116 are integrated into the proposed NIM module. Future revisions may implement these components directly on a custom PCB.

All components are subject to change throughout development.

## Proposed Software

- Linux DVB API
- Ubuntu Server
- Tvheadend
- Jellyfin
- FFmpeg
- VLC
- Custom USB firmware
- KiCad

## Target Specifications

| Specification | Target |
|---------------|--------|
| Satellite standards | DVB-S / DVB-S2 |
| Interface | USB 2.0 High Speed |
| Operating system | Linux |
| Input frequency | 950–2150 MHz |
| LNB voltage | 13V / 18V |
| Band switching | 22 kHz |
| Video output | MPEG Transport Stream |
| Network streaming | Through the host server |
| Recording | Supported through software |
| Internet required for live broadcasts | No |
| Target budget | 4 KWD (~13 USD) |

## Development Roadmap

### Phase 1 — Research
- [x] Define project objectives
- [x] Research existing DIY satellite tuners
- [x] Identify potential hardware components
- [ ] Confirm component availability
- [ ] Study component datasheets
- [ ] Finalize hardware architecture

### Phase 2 — Hardware Development
- [ ] Design circuit schematic
- [ ] Design power regulation circuitry
- [ ] Implement LNB power control
- [ ] Connect tuner and demodulator
- [ ] Implement USB communication
- [ ] Assemble initial prototype

### Phase 3 — Firmware Development
- [ ] Configure USB controller
- [ ] Implement I2C communication
- [ ] Implement MPEG-TS data transfer
- [ ] Verify Linux DVB compatibility
- [ ] Test satellite frequency tuning

### Phase 4 — Server Integration
- [ ] Detect tuner in Linux
- [ ] Successfully receive satellite signals
- [ ] Scan available channels
- [ ] Configure Tvheadend
- [ ] Integrate with Jellyfin
- [ ] Test channel switching
- [ ] Test recording and network streaming

### Phase 5 — Final Design
- [ ] Design custom PCB
- [ ] Manufacture and assemble PCB
- [ ] Design custom enclosure
- [ ] Test thermal performance
- [ ] Test long-term stability
- [ ] Publish complete documentation
- [ ] Release Version 1.0

## Estimated Budget

| Component | Estimated Cost |
|-----------|----------------|
| Satellite tuner module | $7 |
| USB controller board | $3 |
| Electronic components | TBD |
| Power supply | TBD |
| PCB manufacturing | TBD |
| Enclosure | TBD |
| **Total** | **TBD** |

Initial estimates are based on existing DIY projects. Actual expenses will be documented as development progresses.

## Planned Repository Structure

    DIY-DVB-S2-satellite-tuner/
    ├── hardware/
    │   ├── schematics/
    │   ├── pcb/
    │   └── components/
    ├── firmware/
    ├── software/
    ├── documentation/
    ├── enclosure/
    ├── images/
    ├── tests/
    └── README.md

## References and Inspiration

This project is heavily inspired by the following projects and resources.

- [xenpac — Linux DVB-S2 SatReceiver](https://github.com/xenpac/Linux-DVB-S2-SatReceiver)
- [Linux DVB Documentation](https://docs.kernel.org/userspace-api/media/dvb/)
- [Tvheadend](https://github.com/tvheadend/tvheadend)
- [Jellyfin](https://github.com/jellyfin/jellyfin)
- [KiCad](https://www.kicad.org/)

Special thanks to xenpac for documenting an affordable DIY DVB-S2 receiver and making the hardware design and firmware source available.

## Contributing

Suggestions, improvements and contributions are welcome.

If you have experience with any of the following, feel free to open an issue or pull request.

- RF electronics
- Satellite communications
- Embedded systems
- USB firmware development
- Linux kernel drivers
- PCB design
- Hardware reverse engineering

## Disclaimer

This is an experimental hardware project intended for educational purposes and receiving free-to-air satellite broadcasts.

Incorrect wiring or power regulation may damage connected equipment. All hardware should be properly tested before connecting it to a computer or satellite dish.

---

**Project Status:** Research & Development

**Author:** [PremiumVEC](https://github.com/PremiumVEC)

**Version:** Pre-Alpha
