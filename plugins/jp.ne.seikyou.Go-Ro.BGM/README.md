# Selected full-length MIDI recordings

| Track | Bank | Opus | Lossless master |
| --- | --- | --- | --- |
| VALLEY TRAIN (445_FT.mid) | MuseScore General 0.2 SF3 | 445_FT.opus | 445_FT.flac |
| 摩天楼 (473_FT.mid) | FluidR3 GM SF2 | 473_FT.opus | 473_FT.flac |

Both were rendered with FluidSynth 2.6.4 at 48 kHz stereo, with its default reverb and chorus enabled. The last six seconds of each render were folded over the start of the MIDI loop period, followed by linear gain to −23 LUFS. The 24-bit FLAC masters contain exactly one period. The 96 kbit/s Ogg Opus files add 100 ms before and after the loop region, matching the existing player format. See `recordings.json` for MIDI, bank, master and output hashes and exact loop frames.

Bank sources:
- MuseScore General: https://ftp.osuosl.org/pub/musescore/soundfont/MuseScore_General/MuseScore_General.sf3
- FluidR3 GM: https://ftp.osuosl.org/pub/musescore/soundfont/fluid-soundfont.tar.gz (file `FluidR3 GM2-2.SF2`)

Both banks are MIT licensed. `MuseScore_General_License.md` is the license and acknowledgements published with the MuseScore bank; it also includes the FluidR3 copyright and MIT license text. Keep it with any distributed copy of these recordings.
