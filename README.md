# SidecarTridge Enclosures

3D-printable enclosures, cases and accessories for [SidecarTridge](https://sidecartridge.com)
hardware for the Atari ST family.

Every design is a parametric [FreeCAD](https://www.freecad.org) model (`.FCStd`), stored next to
the STL files exported from it, ready to slice and print.

## Projects

| Folder | Design | Revision | Printable STLs |
| --- | --- | --- | --- |
| [`acsi2stm-compact`](acsi2stm-compact/README.md) | [ACSI2STM](https://sidecartridge.com/products/acsi2stm-atari-st/) Compact enclosure, plus a 3 mm lid variant | v1.0.0 | [Printables](https://www.printables.com/model/1679552-acsi2stm-compact-enclosure) |
| [`acsi2stm-megast-backplate`](acsi2stm-megast-backplate/README.md) | Add-on backplate to mount the [ACSI2STM Compact](https://sidecartridge.com/products/acsi2stm-atari-st/) in a Mega ST | v1.0.0 | — |
| [`acsi2stm-mini`](acsi2stm-mini/README.md) | [ACSI2STM Mini](https://sidecartridge.com/products/acsi2stm-mini-atari-st/) enclosure | v1.0.0 | [Printables](https://www.printables.com/model/1554968-acsi2stm-mini-enclosure) |
| [`DB192IDC20`](DB192IDC20/README.md) | [DB19 to IDC20 adapter](https://sidecartridge.com/products/db19-idc20-adapter-atari-st/) enclosure | v1.0.0 | In the folder |
| [`external-usb-c-pd-psu`](external-usb-c-pd-psu/README.md) | [External USB-C PD PSU](https://sidecartridge.com/products/external-usb-c-pd-psu-atari-st/) enclosure | v1.0.0 | — |
| [`internal-usb-c-psu`](internal-usb-c-psu/README.md) | Covers for the AC power switch and rocket switch openings when the [Internal USB-C PSU](https://sidecartridge.com/products/usb-c-pd-psu-atari-st/) is fitted | v1.0.0 | — |
| [`multidevice`](multidevice/README.md) | [Multi-device](https://sidecartridge.com/products/sidecartridge-multidevice-atari-st/) v3.3.0 case, with SELECT and RESET button caps | v1.0.0 | [Printables](https://www.printables.com/model/1945811-sidecartridge-multi-device-enclosure-official) |
| [`souffle-keyboard-emulator`](souffle-keyboard-emulator/README.md) | [Souffle keyboard emulator](https://sidecartridge.com/products/sidecartridge-souffle-mega-st/) enclosure | v1.0.0 | In the folder |
| [`st2vga`](st2vga/README.md) | [ST2VGA](https://sidecartridge.com/products/st2vga-atari-st/) enclosure | v1.0.0 | [Printables](https://www.printables.com/model/1409863-st2vga-enclosure-sidecartridge) |
| [`st2vga-enhanced`](st2vga-enhanced/README.md) | [ST2VGA Enhanced](https://sidecartridge.com/products/st2vga-enhanced-atari-st/) enclosure | v2.0.0 | [Printables](https://www.printables.com/model/1689407-st2vga-enhanced-enclosure-sidecartridge) |

Each folder's `README.md` lists its files, and `revision.txt` holds the revision of the design.

## Editing the designs

Open the `.FCStd` file in FreeCAD 1.1 or later; a few older models were last saved with
FreeCAD 1.0 and open fine in 1.1. In the parametric models, the key dimensions live in a
spreadsheet: change them there and recompute, then export the bodies to STL again.

Print a test part and check the fit before fixing anything to your computer. Tolerances depend
on your printer, filament and slicer settings.

## License

The designs in this repository (FreeCAD models, STL files and the documentation that comes with
them) are licensed under the
[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/)
(CC BY-NC-SA 4.0).

In short, you are free to print, share and modify the designs, under these terms:

- **Attribution:** give appropriate credit, link to the license, and indicate if you made
  changes. For example: *"Based on SidecarTridge Enclosures by GOODDATA LABS SL,
  https://github.com/sidecartridge/sidecartridge-enclosures, licensed under CC BY-NC-SA 4.0."*
- **NonCommercial:** you may not use the designs for commercial purposes. This includes selling
  printed parts, or kits that include them. For a commercial license, contact GOODDATA LABS SL
  through [sidecartridge.com](https://sidecartridge.com).
- **ShareAlike:** if you remix, adapt or build upon the designs, you must distribute your
  version under the same license.

This summary is not a substitute for the full legal code, which prevails. It is included in
the [LICENSE](LICENSE) file and published at
https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode.

### Third-party content

The license covers only the original designs in this repository. It does not cover:

- **Embedded reference models.** Some FreeCAD files include 3D models of printed circuit boards
  and electronic components, placed only to check fit. They remain under their own licenses and
  belong to their respective owners.
- **Linked resources.** Product pages, documentation, images and the Printables pages linked
  from this repository are covered by their own terms.

## Disclaimer

The designs are provided "as is", without warranty of any kind, express or implied. To the
extent permitted by law, GOODDATA LABS SL is not liable for any damage to your computer,
peripherals or other equipment arising from the use of these designs or of parts printed from
them. See Section 5 of the license for the full disclaimer of warranties and limitation of
liability.

## Trademarks

This project is not affiliated with, endorsed by or sponsored by Atari or any other company
except GOODDATA LABS SL and [SidecarTridge](https://sidecartridge.com). Atari, Atari ST, Mega ST
and other product names mentioned here are trademarks of their respective owners and are used
only to identify the hardware these designs fit.

## Copyright

Copyright © 2025–2026 GOODDATA LABS SL. Some rights reserved; see [License](#license).
