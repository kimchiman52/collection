# Power Stone 2 (kimchiman52's port)

<https://github.com/kimchiman52/REPOSITORY-NAME-TO-FILL-IN>. Nothing of it is built or carried here: Pinedra Collection
downloads the release's package, `powerstone2-mister-VERSION.tar.gz`, and unpacks it into `pinedra/powerstone2`, as
Chaos Field's (`ports/crazytaxi/README.md` describes the pattern). The game runs on the Pinedra SPEC VR2 core 0.2.2, the one
Pinedra Collection installs, with MiSTer's own main program. The port's standalone release has a main program of its
own; without it the OSD has no Button check and no Restart. Colour on S-Video and composite needs nothing on core
0.2.2 (no line in `yc.txt`). On a 15 kHz CRT, set Settings' VSync follows to Analog video: with HDMI there the game
keeps to the HDMI side's frames, not the CRT's fields.

| File | What |
|---|---|
| `VERSION` | The release's version |
| `build.sh` | The SHA-256 pinned for the release's package |
| `run.sh` | Pinedra's start script: the start animation, the processor clock, then the port's `ps2-mister.sh` |
| `prepare.sh` | Takes the disc's files out of the player's image, with the port's `prepare.py` |

## The game data

The image of the player's own USA Dreamcast disc (T-1211N, version 1.000) as a `.gdi` or `.cue` with its track
files, or a `.chd`, in `games/pinedra/powerstone2/disc/`. The install takes a `.gdi` or `.cue` only when the disc's
header says it is that release; `prepare.py` checks every image by `1ST_READ.BIN`'s SHA-1
(`5279581723942c1548c343cc78a7b8e4258ebbca`) and takes the disc's files into `data/`. Other releases do not work.
Saves: `vmu/`, the memory card.

Licences: no licence stated for the decompilation the program is built on or for the SPEC VR2 port kit it uses; the
program holds code made from the game's own program file. The package's `THIRD-PARTY.txt` names each part and says
it is for private use only.

Credits: the port is kimchiman52's, on Subarasheese's Power Stone 2 decompilation and its native port, with the
Sonic Adventure decompilation's SH-4 maths library (reshaped).
