# Getting JLCPCB parts into KiCad

Every symbol, footprint and 3D model this design uses is stored in this repo or
ships with KiCad. This guide covers adding parts, how it works, and what each
file is for. It applies to Basic and Extended parts alike.

## Add a part

1. Find the part's **C number** on [jlcpcb.com/parts](https://jlcpcb.com/parts)
   or in KiCad's JLCPCB Tools plugin.
2. Open Terminal, go to the project folder, and run `add-part` with that number:

   ```bash
   cd "/Users/sethconnell/Documents/GitHub/Engr 433/fmcw-phased-array"
   ./add-part C97521
   ```

   That path is Seth's Mac. Use wherever you cloned the repo. You can list
   several numbers: `./add-part C97521 C1525`.
3. Wait for the line that says **OK**:

   ```
   C97521: OK, W25Q128JVSIQTR has its symbol, footprint and 3D model
   ```

4. In KiCad, place the part from the library named **EasyEDA**. If the project
   was already open and the part isn't listed, close and reopen the project.
5. Compare the symbol's pins and the footprint with the datasheet. EasyEDA's
   drawings are not guaranteed to be right.
6. Commit the changed `FMCW/EasyEDA...` files together with your schematic.

**The one rule:** place parts only from `EasyEDA` or from the libraries that come
with KiCad. A part from any other library lives only on your computer, so it will
be missing for everyone else.

## Commands

| Command | What it does |
|---|---|
| `./add-part C97521` | Adds a part. If it is already in the library, checks its files and downloads nothing. |
| `./add-part --update C97521` | Downloads the part again and **replaces** its files, including any edits you made to them. |
| `./add-part --check` | Checks that every EasyEDA and JLCPCB part in the schematics has its files in the repo. Downloads nothing. |
| `./add-part --help` | Shows a short summary. |

Run `./add-part --check` before you push. It should end with
`every part file is in the repo`. It reads the saved schematics, so save in KiCad
first. It looks at sheets that `FMCW.kicad_sch` includes, not at the board file.
It only knows about libraries named `EasyEDA` or `PCM_...`; it assumes any other
library comes with KiCad.

## Setting up a new computer

1. Install KiCad 10.
2. Clone the repo and open `FMCW/FMCW.kicad_pro`.

That is all you need to view and edit the design. The libraries load by
themselves, with nothing to add in KiCad's library settings.

To add parts you also need Python 3.9 or newer and an internet connection:

- **Mac:** run `python3 --version`. If it is missing, macOS offers to install it.
- **Windows:** install Python from [python.org](https://www.python.org/downloads/)
  and type `py add-part C97521` in place of `./add-part C97521`. This has not
  been tested on Windows; it was built and tested on a Mac.

The first `add-part` run installs its download tool inside the repo folder, which
takes a little longer. You don't need to install anything into KiCad.

## How add-part works

`add-part` is a Python script of about 180 lines at the top of the repo. For each
C number it:

1. **Checks the library.** If a symbol already carries that C number, it skips to
   step 4.
2. **Gets the tool ready.** On the first run it creates a private Python
   environment in `.tools/` and installs
   [easyeda2kicad](https://github.com/uPesy/easyeda2kicad.py) 1.0.1 there. Git
   ignores `.tools/`, and you can delete it at any time; it is rebuilt when needed.
3. **Downloads and converts the part.** easyeda2kicad fetches the part's drawings
   from EasyEDA, a sister company of JLCPCB, and converts them to KiCad files. The
   script runs:

   ```
   easyeda2kicad --full --lcsc_id C97521 --output <repo>/FMCW/EasyEDA --project-relative
   ```

   `--full` asks for the symbol, footprint and 3D model. `--project-relative`
   makes the footprint find its 3D model relative to the project, so it works on
   any computer.
4. **Checks the result.** It follows the symbol to its footprint and the footprint
   to its 3D model, and reports anything missing. EasyEDA's tool can finish
   without all three.

It never changes your schematics or board, and never commits or pushes.

The symbol stores the C number in a hidden field called `LCSC Part`. The JLCPCB
Tools plugin recognizes that field, so the part number carries through to ordering.

## What each file is for

At the top of the repo:

| File | Purpose |
|---|---|
| `add-part` | The command described above. |
| `PARTS.md` | This guide. |
| `.gitignore` | Tells git to skip `.tools/` and KiCad's lock files. |
| `.tools/` | The download tool. Created by `add-part`; not stored in git. |

In `FMCW/`:

| File | Purpose |
|---|---|
| `sym-lib-table`, `fp-lib-table` | Tell KiCad which symbol and footprint libraries belong to this project. `${KIPRJMOD}` in them means "the folder the project is in". |
| `EasyEDA.kicad_sym` | Symbols of every part added with `add-part`. |
| `EasyEDA.pretty/` | Their footprints, one file each. |
| `EasyEDA.3dshapes/` | Their 3D models. Each has a `.wrl` and a `.step` version. |
| `PCM_JLCPCB-*.kicad_sym` | Symbols copied from the JLCPCB KiCad Library. See below. |
| `PCM_JLCPCB.pretty/`, `PCM_JLCPCB.3dshapes/` | Their footprints and 3D models. |
| `PCM_JLCPCB-LICENSE.txt` | The license that library requires us to keep with the copies. |

### The PCM_JLCPCB files

Before `add-part`, some parts were placed from the
[JLCPCB KiCad Library](https://github.com/CDFER/JLCPCB-Kicad-Library), an add-on
installed on one Mac. The parts this design used from version 2025.07.18 were
copied into the repo:

| Library | Parts |
|---|---|
| Capacitors | 100nF, 10uF, 1nF, 330pF (0402) |
| Inductors | 1uH 50mA, 68nH 300mA |
| Resistors | 150Ω, 27kΩ (0402) |
| Memory | 16MByte, SPI (W25Q128 flash) |

They keep their original library names, so the schematics did not have to change.
Inside this project KiCad uses these copies in place of the add-on's libraries of
the same name, so those four libraries show only the parts above. This is
expected. The add-on's other libraries still appear on a computer that has it
installed, so follow the one rule and use `add-part` for new parts.

### Parts added when this was set up

`SIM-83+` (C3176663) was already in the EasyEDA library. Four more that the
schematics used but the repo lacked were added with `add-part`:

| Part | C number |
|---|---|
| PGA-103+ | C3008207 |
| ADF4158CCPZ-RL7 | C462162 |
| SE2576L-R | C80315 |
| SKY13414-485LF | C255353 |

## When something is missing

**`no symbol was saved`:** EasyEDA has nothing for that number, or the download
failed. Check the C number and your internet connection, then try again. If
EasyEDA has no drawing, look for the part in KiCad's own libraries, or draw it in
KiCad's Symbol and Footprint editors and save it in the `EasyEDA` library. Add a
field named `LCSC Part` holding the C number.

**`footprint ... has no 3D model`:** The part can still be ordered and assembled;
it just won't appear in the 3D view. To add a model, download a STEP file from the
manufacturer, put it in `FMCW/EasyEDA.3dshapes/`, open the footprint in KiCad's
Footprint Editor, and add it under Footprint Properties > 3D Models as
`${KIPRJMOD}/EasyEDA.3dshapes/<file name>.step`.

**`footprint ... is not in the repo` or `3D model file is missing`:** Run
`./add-part --update` with the C number. If this came from `--check` and names a
`PCM_` library, the part was placed from the add-on. Add it with `add-part`, then
replace it in the schematic with the version from `EasyEDA`.

**`symbols carry this C number`:** easyeda2kicad 1.0.1 has a known bug that can
save a symbol twice when its name contains a space. Open the EasyEDA library in
KiCad's Symbol Editor and delete the extra copies.

**The download tool won't install or start:** Delete the `.tools` folder and run
`add-part` again.

**KiCad says it can't find a library:** Open `FMCW/FMCW.kicad_pro` rather than a
sheet on its own, and check that `FMCW/sym-lib-table` and `FMCW/fp-lib-table` exist.
