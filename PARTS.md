# Getting JLCPCB parts into KiCad

Parts in this design come from three places:

| Source | Library names in KiCad | Where the files are |
|---|---|---|
| KiCad's own libraries | `Device`, `power` and so on | Come with KiCad |
| JLCPCB KiCad Library | Start with `PCM_JLCPCB` | Installed on each computer, **not loaded from this repo** |
| `add-part` | `EasyEDA` | In this repo |

This guide covers adding parts, setting up a computer, how it works, and what
each file is for.

## Which one to use

- **Common parts**, such as resistors, capacitors and other Basic or Preferred
  parts: use the JLCPCB KiCad Library. It has about 1,500 symbols.
- **Anything it doesn't have**, including most Extended parts: use `add-part`.

Everyone who works on this design needs the JLCPCB KiCad Library installed. See
[Setting up a new computer](#setting-up-a-new-computer).

## Place a part from the JLCPCB KiCad Library

1. In the schematic editor, press **A** and search by C number, such as `C97521`,
   or open one of the `PCM_JLCPCB` libraries.
2. Place the symbol. Its footprint and C number are already filled in.

Searching by manufacturer part number doesn't work at first. To turn it on,
right-click a column header in that window, choose **Select Columns**, and add
`Part`.

## Add a part with add-part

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

**The one rule:** place parts only from KiCad's own libraries, the JLCPCB KiCad
Library, or `EasyEDA`. A part from any other library lives only on your computer,
so it will be missing for everyone else.

## Commands

| Command | What it does |
|---|---|
| `./add-part C97521` | Adds a part. If it is already in the library, checks its files and downloads nothing. |
| `./add-part --update C97521` | Downloads the part again and **replaces** its files, including any edits you made to them. |
| `./add-part --check` | Lists EasyEDA and `PCM_...` parts in the schematics whose files are not in the repo. Downloads nothing. |
| `./add-part --help` | Shows a short summary. |

Run `./add-part --check` before you push. It reads the saved schematics, so save
in KiCad first. It looks at sheets that `FMCW.kicad_sch` includes, not at the
board file. How to read the result:

| Line | What to do |
|---|---|
| Names an `EasyEDA` part | Fix it. See [When something is missing](#when-something-is-missing). |
| Says a `PCM_JLCPCB` part `is not in the repo` | Nothing. The part comes from the installed JLCPCB KiCad Library. |
| `every part file is in the repo` | Nothing. No problems were found. |

The check was written when JLCPCB parts were stored in the repo, so it still
counts each new one as a problem. It does not look at whether the JLCPCB KiCad
Library is installed. It assumes any library not named `EasyEDA` or `PCM_...`
comes with KiCad.

## Setting up a new computer

1. Install KiCad 10.
2. Install the JLCPCB KiCad Library:
   1. In KiCad's main window, open **Plugin and Content Manager**.
   2. Click **Manage...** and add this repository:

      ```
      https://raw.githubusercontent.com/CDFER/cd_fer-kicad-repository/main/repository.json
      ```

   3. Select CD_FER's repository in the dropdown and find **JLCPCB KiCad Library**.
      This design was made with version **2025.07.18**, so choose that version if
      it is offered.
   4. Click **Install**, then **Apply Pending Changes**, and restart KiCad.
3. Clone the repo and open `FMCW/FMCW.kicad_pro`.
4. In the schematic editor, press **A** and check that libraries starting with
   `PCM_JLCPCB` are listed.

The `EasyEDA` library loads by itself with the project. Without the JLCPCB KiCad
Library you can still open and view the schematics, but KiCad warns about missing
libraries and can't bring those parts' footprints onto the board.

**Before updating the JLCPCB KiCad Library:** newer versions can move or remove
symbols. The W25Q128 flash symbol (`16MByte, SPI`) has been moved to an archive
folder in the library's current source. Parts already in the schematic stay there.

To use `add-part` you also need Python 3.9 or newer and an internet connection:

- **Mac:** run `python3 --version`. If it is missing, macOS offers to install it.
- **Windows:** install Python from [python.org](https://www.python.org/downloads/)
  and type `py add-part C97521` in place of `./add-part C97521`. This has not
  been tested on Windows; it was built and tested on a Mac.

The first `add-part` run installs its download tool inside the repo folder, which
takes a little longer.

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
| `sym-lib-table`, `fp-lib-table` | Tell KiCad which symbol and footprint libraries belong to this project. Only `EasyEDA` is listed. `${KIPRJMOD}` in them means "the folder the project is in". |
| `EasyEDA.kicad_sym` | Symbols of every part added with `add-part`. |
| `EasyEDA.pretty/` | Their footprints, one file each. |
| `EasyEDA.3dshapes/` | Their 3D models. Each has a `.wrl` and a `.step` version. |
| `PCM_JLCPCB-*.kicad_sym` | Unused copies from the JLCPCB KiCad Library. See below. |
| `PCM_JLCPCB.pretty/`, `PCM_JLCPCB.3dshapes/` | Unused copies of footprints and 3D models. |
| `PCM_JLCPCB-LICENSE.txt` | The license that library requires us to keep with the copies. |

### The PCM_JLCPCB files

These are copies of nine parts from version 2025.07.18 of the
[JLCPCB KiCad Library](https://github.com/CDFER/JLCPCB-Kicad-Library):

| Library | Parts |
|---|---|
| Capacitors | 100nF, 10uF, 1nF, 330pF (0402) |
| Inductors | 1uH 50mA, 68nH 300mA |
| Resistors | 150Ω, 27kΩ (0402) |
| Memory | 16MByte, SPI (W25Q128 flash) |

**KiCad no longer uses them.** They were listed in the project's library tables
under the same names as the installed libraries, which hid the rest of the
installed parts. Those entries were removed, so KiCad now uses the installed
library. Don't add them back under the same names.

Only `./add-part --check` still reads these files, which is why it doesn't report
these nine parts.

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

**`footprint ... is not in the repo` or `3D model file is missing`:** For
an `EasyEDA` part, run `./add-part --update` with the C number. If it names a
`PCM_JLCPCB` library, ignore it: the part comes from the installed JLCPCB KiCad
Library.

**`symbols carry this C number`:** easyeda2kicad 1.0.1 has a known bug that can
save a symbol twice when its name contains a space. Open the EasyEDA library in
KiCad's Symbol Editor and delete the extra copies.

**The download tool won't install or start:** Delete the `.tools` folder and run
`add-part` again.

**KiCad says it can't find a library:** If the name starts with `PCM_JLCPCB`,
install the JLCPCB KiCad Library as described in
[Setting up a new computer](#setting-up-a-new-computer). If it is `EasyEDA`, open
`FMCW/FMCW.kicad_pro` rather than a sheet on its own, and check that
`FMCW/sym-lib-table` and `FMCW/fp-lib-table` exist.
