# kicad-libs
Custom components (symbols, footprints, 3d models) aggregated for KiCAD EDA.

## Component review

Pull requests that touch `lib_fp/`, `lib_sch/` or `lib_3d/` are reviewed automatically by
[kipr](https://github.com/CoolNamesAllTaken/kipr) (`kipr library`): the changed footprints,
symbols and 3D models are rendered before/after, checked against KLC-style rules and the
official KLC checker, and published as a sticky PR comment with a Pages preview and a
**Component review** check. Each run also has the artifacts `component-review.html` (a
report that opens in the browser), `component-review-site` (the interactive viewer; unzip
and open `index.html`) and `component-review-data` (JSON).

The workflows in `.github/workflows/component-review*.yml` are thin callers of kipr's
reusable workflows, pinned to one kipr commit (update the `uses:` ref and `kipr-ref` together
in all three files). Setup, the security model, the optional `CR_*` repository variables
(`CR_PUBLISH`, `CR_KICAD_IMAGE`, `CR_FETCH_STOCK_MODELS`, `CR_KLC`, `CR_PAGES_URL`,
`CR_FAIL_CONCLUSION`) and how to run the review locally are in kipr's
[docs/library.md](https://github.com/CoolNamesAllTaken/kipr/blob/main/docs/library.md).

## 3D models from other sources

`LICENSE.txt` (MIT) does not cover these files. They keep their own terms:

| File | Source | Terms |
|---|---|---|
| `lib_3d/Custom_Connector_JST/JST_SH_BM03B-SRSS-TB_1x03-1MP_P1.00mm_Vertical_KiCad.step`<br>`lib_3d/Custom_Connector_JST/JST_SH_BM08B-SRSS-TB_1x08-1MP_P1.00mm_Vertical_KiCad.step` | KiCad's 3D model library ([BM03B](https://gitlab.com/kicad/libraries/kicad-packages3D/-/blob/master/Connector_JST.3dshapes/JST_SH_BM03B-SRSS-TB_1x03-1MP_P1.00mm_Vertical.step), [BM08B](https://gitlab.com/kicad/libraries/kicad-packages3D/-/blob/master/Connector_JST.3dshapes/JST_SH_BM08B-SRSS-TB_1x08-1MP_P1.00mm_Vertical.step)), contents unchanged, `_KiCad` added to the name | CC-BY-SA 4.0 with KiCad's exception: boards made with them, and files generated from them, need neither name KiCad nor share alike ([text](LICENSE-KiCad-libraries.md)) |
| `lib_3d/Custom_Connector_RF/Hirose_*.stp`<br>`lib_3d/Custom_Connector_FFC-FPC/Hirose_*.stp`<br>`lib_3d/Custom_Connector_Hirose/Hirose_*.stp` | Hirose | Hirose's |

## 3D models drawn by us

| File | Source |
|---|---|
| `lib_3d/Custom_Button_Switch_SMD/TS32-7-35-BK-B-260-RA-SMT-TR.STEP` | Drawn by us from the maker's datasheet ([Same Sky TS32](https://www.sameskydevices.com/product/resource/ts32.pdf), 12/09/2024, page 3) |
