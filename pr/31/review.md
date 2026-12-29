## Component review

Reviewed **6** item(s): 0 fail, 2 warn, 4 pass.

| Component | Status | Verdict | Top findings |
|---|---|---|---|
| [`Custom_Audio:TLV320DAC3100` (symbol)](https://pantsforbirds.github.io/kicad-libs/pr/31/#symbol__Custom_Audio__TLV320DAC3100) | added | ⚠️ warn | ⚠️ KLC S4.2: For a power converter symbol, positive power pins should be placed at left of symbol; - This symbol has power input and output pins, so it is assumed…<br>… +1 more |
| [`Custom_Connector_Audio:Jack_3.5mm_Same-Sky_SJ-3566AN` (symbol)](https://pantsforbirds.github.io/kicad-libs/pr/31/#symbol__Custom_Connector_Audio__Jack_3.5mm_Same-Sky_SJ-3566AN) | added | ⚠️ warn | ⚠️ KLC S4.6: NC pins are not correct pin-type:; - Pin NC (4) @ (-300,-100) should be of type NOT CONNECTED, but is of type passive<br>… +2 more |
| [`Custom_Driver_LED:TPS61169DCK` (symbol)](https://pantsforbirds.github.io/kicad-libs/pr/31/#symbol__Custom_Driver_LED__TPS61169DCK) | added | ✅ pass | — |
| [`Custom_Memory_Flash:W25Q256JVE` (symbol)](https://pantsforbirds.github.io/kicad-libs/pr/31/#symbol__Custom_Memory_Flash__W25Q256JVE) | added | ✅ pass | — |
| [`Custom_Sensor_Pressure:BMP384` (symbol)](https://pantsforbirds.github.io/kicad-libs/pr/31/#symbol__Custom_Sensor_Pressure__BMP384) | added | ✅ pass | ℹ️ KLC S4.3: Found legacy pin-stack, please convert it to a native pin-stack Pin VSS (3) @ (0,-400) (L439)<br>… +1 more |
| [`Custom_Transformer:Bourns_SM-LP-5001` (symbol)](https://pantsforbirds.github.io/kicad-libs/pr/31/#symbol__Custom_Transformer__Bourns_SM-LP-5001) | added | ✅ pass | ℹ️ KLC S5.1: Symbol possibly missing default footprint; - Symbol has a single footprint filter string '*SM*LP*5001*' (i.e. it may be intended for a single default… |

<sub>Checks: deterministic checks + KLC. Line numbers refer to the PR head.</sub>
