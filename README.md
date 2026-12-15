# Impossible Ports Inc
 
**We put things on the Dreamcast that were never supposed to fit, and we are rebuilding the Dreamcast itself in an FPGA.**
 
Impossible Ports Inc is the shared home of several groups and projects around the Sega Dreamcast. It started with The Gang and dca3, and now covers hardware as well as games.
 
[Join us on Discord](https://discord.gg/q4VMkcNJ39)
 
| Group | What they do |
| --- | --- |
| [The Gang](#the-gang) | Grand Theft Auto III and Vice City on the Dreamcast |
| [fpgadc / DreamSTer](#fpgadc--dreamster) | The Dreamcast, reimplemented in FPGA |
 
## The Gang
 
The Gang made **dca3**, the port of Grand Theft Auto III and Grand Theft Auto: Vice City to the Dreamcast. It is based on re3 and librw, and runs on [KallistiOS](https://kos-docs.dreamcast.wiki/).
 
| Port | Game | Source |
| --- | --- | --- |
| **dca3-liberty** | Grand Theft Auto III | [`dca3-game/liberty`](https://github.com/Impossible-Ports-Inc/dca3-game/tree/main/liberty) |
| **dca3-miami** | Grand Theft Auto: Vice City | [`dca3-game/miami`](https://github.com/Impossible-Ports-Inc/dca3-game/tree/main/miami) |
 
The first alpha came out in December 2024 with GTA III. The beta followed in April 2025 and added Vice City.
 
**To play:** you need your own PC copy of the game. The [dca3-game README](https://github.com/Impossible-Ports-Inc/dca3-game#readme) explains how to turn it into a disc image, for an optical drive emulator or a burned CD-R.
 
More at [dca3.net](https://dca3.net).
 
## fpgadc / DreamSTer
 
**fpgadc** is the long-running effort to reimplement the Dreamcast in an FPGA. **DreamSTer** is the part you can try today: it runs Dreamcast games on MiSTer hardware, with the graphics chip in the FPGA and the rest of the console emulated on the ARM CPU.
 
| Project | What it is |
| --- | --- |
| [DreamSTer](https://github.com/skmp/DreamSTer) | polly2-rtl, minicast and a launcher, packaged for MiSTer |
| [polly2-rtl](https://github.com/skmp/polly2-rtl) | The PowerVR2 CORE, the Dreamcast's pixel renderer, in SystemVerilog. The goal is to match a real console bit for bit and cycle for cycle |
| [shrike4-rtl](https://github.com/skmp/shrike4-rtl) | The SH7091, the Dreamcast's SH-4 CPU, in SystemVerilog, checked against a real console |
| [minicast](https://github.com/skmp/minicast) | A reicast fork that runs on the DE10-Nano's ARM CPU and feeds the FPGA renderer |
| [dreamcast-tests](https://github.com/skmp/dreamcast-tests) | Tests and timing probes that run on a real console |
| [fpgadc](https://github.com/skmp/fpgadc) | The original fpgadc experiments |
 
DreamSTer is **very experimental**. It is not a regular MiSTer core: it stops the MiSTer process, takes over the FPGA, and restarts MiSTer when you exit. You supply the Dreamcast BIOS and flash files. Setup steps are in the [DreamSTer README](https://github.com/skmp/DreamSTer#readme).
 
## Get involved
 
- **Test games on DreamSTer.** We need results from across the Dreamcast library. Update an [existing issue](https://github.com/skmp/DreamSTer/issues) or open one for a game that has none.
- **Report dca3 bugs.** Open a [ticket](https://gitlab.com/skmp/dca3-game/-/issues/new) with a photo of your TV and VMU, and describe what went wrong.
- **Send code.** Pull requests belong in each project's own repository. For anything large, talk to us on Discord first.
- **Bring your own impossible port.** If you are working on something that shouldn't run where you are running it, come and show us.
 
## Legal
 
Impossible Ports Inc is an independent community. It is not affiliated with or endorsed by Sega, Rockstar Games, Take-Two Interactive, or the MiSTer project. All trademarks belong to their owners.
 
We do not encourage piracy. Use game and BIOS files that you are entitled to use.
 
Each project has its own terms, so check its repository before you reuse the code.
 
