# Festival synthesizer for NVDA

NVDA add-on for the Festival Speech Synthesis System 2.5.1, with English and
Czech voices, for 64-bit NVDA 2026.1 to 2026.3.2. More voices can be downloaded
from festvox.org inside NVDA (NVDA menu, Tools, Festival voices).

## Credits

This add-on is built on the work of **Olga Yakovleva**
(<Yakovleva.O.V@gmail.com>), who wrote the original Festival synthesizer driver
for NVDA and festlib, the library that runs Festival for it (2008–2011). Her
design is still the heart of the add-on: festlib, the text handling in
`festlib_helper.scm`, the per-voice settings in `festsettings.xml` and the
patches that made Festival work on Windows. Her original sources are kept
unchanged in `festlib64/original-festlib-src`. Thank you, Olga.

Jiří Holzinger ported it to current NVDA: the 64-bit festlib.dll, the helper
process festhost64.exe, the new driver, pitch, the voice downloader and the
Czech translation.

The add-on also contains the work of:

- **Festival and the Edinburgh Speech Tools** – Centre for Speech Technology
  Research, University of Edinburgh; Alan W Black, Paul Taylor, Richard Caley,
  Rob Clark and others (festvox.org).
- **Czech voices** czech_ph, czech_dita, czech_krb, czech_machac, the Czech
  language support and the Scheme utilities festlib uses (prosody-param,
  tokenize, voice-select, nopauses) – Brailcom, o.p.s.
- **English voices** – kal_diphone: Alan W Black and Kevin Lenzo;
  ked_diphone: Centre for Speech Technology Research, University of Edinburgh.
- **HTS engine** – the HTS Working Group; **TinyXML-2** – Lee Thomason.

## Repository

| folder | content |
|---|---|
| `festival/` | Festival 2.5.1 sources with the Windows x64 patches and `CMakeLists.txt`; `festival/lib` holds the Scheme library and the voices that go into the add-on |
| `festlib64/` | festlib.dll (64-bit port), `festhost64.exe`, the NVDA driver, the voice downloader, the Czech translation, patches and tests (details in `festlib64/README.md`) |
| `addon/` | manifest, documentation (English, Czech), licence and `festsettings.xml` |
| `tools/build-addon.sh` | builds everything and packs `dist/festival-<version>.nvda-addon` |
| `.github/workflows/build.yml` | GitHub Actions: builds the add-on on every push and attaches it to releases |

The Edinburgh Speech Tools are not stored here: the build downloads them from
https://github.com/festvox/speech_tools at the tested commit (63ff019) and
applies `festlib64/patches_speech_tools-2.5.1_win64.diff`.

## Building

The add-on is cross-compiled for Windows x64 with llvm-mingw. Build on Linux
(Ubuntu 22.04 or later, or WSL), or on Windows in an MSYS2 shell.

1. Install the tools:

   ```
   sudo apt install git python3 meson ninja-build cmake zip xz-utils curl
   ```

   (meson 0.55 or later is needed; Ubuntu 22.04 and later have it.)

2. Download llvm-mingw release 20251104 from
   https://github.com/mstorsjo/llvm-mingw/releases
   (`llvm-mingw-20251104-ucrt-ubuntu-22.04-x86_64.tar.xz` on Linux) and unpack it,
   e.g. to `~/llvm-mingw`:

   ```
   curl -LO https://github.com/mstorsjo/llvm-mingw/releases/download/20251104/llvm-mingw-20251104-ucrt-ubuntu-22.04-x86_64.tar.xz
   tar -xf llvm-mingw-20251104-ucrt-ubuntu-22.04-x86_64.tar.xz
   mv llvm-mingw-20251104-ucrt-ubuntu-22.04-x86_64 ~/llvm-mingw
   ```

3. In this folder, build with the version the add-on should get:

   ```
   sh tools/build-addon.sh 2026.11.6 ~/llvm-mingw
   ```

   The result is `dist/festival-2026.11.6.nvda-addon`. The first build takes
   a few minutes; later ones only rebuild what changed. With the same tool
   versions, building the same sources again gives byte-identical festlib.dll
   and festhost64.exe.

What the script does:

1. downloads the Speech Tools (once) and patches them,
2. builds the Speech Tools, Festival and festlib.dll (`festlib64/build.sh`) and
   festhost64.exe,
3. runs the voice downloader tests,
4. puts the driver, the binaries, `festival/lib` with the voices, the voice
   downloader and the compiled translations together with `addon/`, sets the
   version in `manifest.ini` and zips it.

To build only festlib.dll and festhost64.exe:
`sh festlib64/build.sh ~/llvm-mingw` (the files land in `festlib64/build-win64`).

## Licence

GNU General Public License version 2 or later (driver, festlib, voice
downloader). Festival and the Speech Tools: X11-style licence (University of
Edinburgh and others). The voices have their own licences in their folders.
