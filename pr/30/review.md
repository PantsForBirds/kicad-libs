## Component review

Reviewed **1** item(s): 0 fail, 1 warn, 0 pass. 1 PR-level finding(s) (unreferenced 3D model files).

| Component | Status | Verdict | Top findings |
|---|---|---|---|
| [`Custom_Button_Switch_SMD:SW_SPST_Same-Sky_TS32_with-boss` (footprint)](https://pantsforbirds.github.io/kicad-libs/pr/30/#footprint__Custom_Button_Switch_SMD__SW_SPST_Same-Sky_TS32_with-boss) | modified | ⚠️ warn | ⚠️ Courtyard clearance is only 0.175 mm on at least one side (KLC typical 0.25 mm; bounding-box approximation). (L98)<br>⚠️ KLC F5.2: Some fabrication layer lines have a width outside allowed range of [0.1mm - 0.15mm]; - Line (-3.5,-1.3) -> (3.5,-1.3) on layer 'F.Fab' has width '0.0…<br>⚠️ KLC F5.3: Courtyard lines are not on 0.01mm grid; - Line (-4.5,2.175) -> (-4.5,-2.175) on layer 'F.CrtYd'; - Line (4.5,-2.175) -> (-4.5,-2.175) on layer 'F.Crt…<br>… +4 more |

**PR-level findings**

- ⚠️ 3D model file `lib_3d/Custom_Button_Switch_SMD/TS32-7-35-BK-B-RA.step` is added/changed in this PR but no footprint references it.

<sub>Checks: deterministic checks + KLC. Line numbers refer to the PR head.</sub>
