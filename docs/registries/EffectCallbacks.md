# EffectCallbacks

- **Kind:** registry
- **Area:** [Battle](../areas/battle.md)
- **Resolved by:** [EffectScript_OpSetCallback](../functions/EffectScript_OpSetCallback.md), [EffectScript_OpCallCallback](../functions/EffectScript_OpCallCallback.md)

Confidence tags: **V** decoded, **M** measured, **I** inferred, **?** unknown.

## Summary

The 198 effect callbacks (tbl_EffectCallbacks, 0x1406759C0) that effect script opcodes 0x06 / 0x07 attach or call by number: 25 distinct functions. Most draw a particle or mesh effect from the effect file's emitter records (196 bytes each): ribbon-trail particle bursts, spinning tube and round meshes, swept surfaces, spirals, scrolling texture grids; a few run a work-record command or spawn emitters at event-given points.

## Entries

| Id | Name | Value | Conf | Meaning |
|---|---|---|---|---|
| <a id="none"></a>0 | `none` |  | V | Empty function (does nothing). |
| <a id="ribbonburst8x8"></a>1 | `RibbonBurst8x8` |  | V | EffectCb_RibbonBurst8x8 |
| <a id="tubemesh8x8"></a>2 | `TubeMesh8x8` |  | V | EffectCb_TubeMesh8x8 |
| <a id="spiraloverlay"></a>3 | `SpiralOverlay` |  | V | EffectCb_SpiralOverlay |
| <a id="tubemesh8x8"></a>4 | `TubeMesh8x8` |  | V | EffectCb_TubeMesh8x8 |
| <a id="tubemesh8x8"></a>5 | `TubeMesh8x8` |  | V | EffectCb_TubeMesh8x8 |
| <a id="tubemesh8x8"></a>6 | `TubeMesh8x8` |  | V | EffectCb_TubeMesh8x8 |
| <a id="tubemesh8x8"></a>7 | `TubeMesh8x8` |  | V | EffectCb_TubeMesh8x8 |
| <a id="sweptsurfacemesh"></a>8 | `SweptSurfaceMesh` |  | V | EffectCb_SweptSurfaceMesh |
| <a id="scrollgrid6x4"></a>9 | `ScrollGrid6x4` |  | V | EffectCb_ScrollGrid6x4 |
| <a id="spiraloverlay"></a>10 | `SpiralOverlay` |  | V | EffectCb_SpiralOverlay |
| <a id="wavyscrollgrid16x8"></a>11 | `WavyScrollGrid16x8` |  | V | EffectCb_WavyScrollGrid16x8 |
| <a id="spiraloverlay"></a>12 | `SpiralOverlay` |  | V | EffectCb_SpiralOverlay |
| <a id="wavyscrollgrid16x8"></a>13 | `WavyScrollGrid16x8` |  | V | EffectCb_WavyScrollGrid16x8 |
| <a id="tubemesh8x8"></a>14 | `TubeMesh8x8` |  | V | EffectCb_TubeMesh8x8 |
| <a id="scrollgrid6x4"></a>15 | `ScrollGrid6x4` |  | V | EffectCb_ScrollGrid6x4 |
| <a id="scrollgrid6x4"></a>16 | `ScrollGrid6x4` |  | V | EffectCb_ScrollGrid6x4 |
| <a id="spiraloverlay"></a>17 | `SpiralOverlay` |  | V | EffectCb_SpiralOverlay |
| <a id="tubemesh8x8"></a>18 | `TubeMesh8x8` |  | V | EffectCb_TubeMesh8x8 |
| <a id="tubemesh8x8"></a>19 | `TubeMesh8x8` |  | V | EffectCb_TubeMesh8x8 |
| <a id="scrollgrid6x4"></a>20 | `ScrollGrid6x4` |  | V | EffectCb_ScrollGrid6x4 |
| <a id="profiledtubemesh"></a>21 | `ProfiledTubeMesh` |  | V | EffectCb_ProfiledTubeMesh |
| <a id="tubemesh8x8"></a>22 | `TubeMesh8x8` |  | V | EffectCb_TubeMesh8x8 |
| <a id="ribbonburst4x16"></a>23 | `RibbonBurst4x16` |  | V | EffectCb_RibbonBurst4x16 |
| <a id="spiraloverlay"></a>24 | `SpiralOverlay` |  | V | EffectCb_SpiralOverlay |
| <a id="scrollgrid6x4"></a>25 | `ScrollGrid6x4` |  | V | EffectCb_ScrollGrid6x4 |
| <a id="scrollgrid6x4"></a>26 | `ScrollGrid6x4` |  | V | EffectCb_ScrollGrid6x4 |
| <a id="roundmesh16x8"></a>27 | `RoundMesh16x8` |  | V | EffectCb_RoundMesh16x8 |
| <a id="scrollgrid6x4"></a>28 | `ScrollGrid6x4` |  | V | EffectCb_ScrollGrid6x4 |
| <a id="tubemesh8x8"></a>29 | `TubeMesh8x8` |  | V | EffectCb_TubeMesh8x8 |
| <a id="wavyscrollgrid16x8"></a>30 | `WavyScrollGrid16x8` |  | V | EffectCb_WavyScrollGrid16x8 |
| <a id="scrollgrid6x4"></a>31 | `ScrollGrid6x4` |  | V | EffectCb_ScrollGrid6x4 |
| <a id="tubemesh8x8"></a>32 | `TubeMesh8x8` |  | V | EffectCb_TubeMesh8x8 |
| <a id="roundmesh16x8"></a>33 | `RoundMesh16x8` |  | V | EffectCb_RoundMesh16x8 |
| <a id="tubemesh8x8"></a>34 | `TubeMesh8x8` |  | V | EffectCb_TubeMesh8x8 |
| <a id="spiraloverlay"></a>35 | `SpiralOverlay` |  | V | EffectCb_SpiralOverlay |
| <a id="tubemesh8x8"></a>36 | `TubeMesh8x8` |  | V | EffectCb_TubeMesh8x8 |
| <a id="particleemitterspawner"></a>37 | `ParticleEmitterSpawner` |  | V | EffectCb_ParticleEmitterSpawner |
| <a id="tubemesh8x8"></a>38 | `TubeMesh8x8` |  | V | EffectCb_TubeMesh8x8 |
| <a id="wavyscrollgrid16x8"></a>39 | `WavyScrollGrid16x8` |  | V | EffectCb_WavyScrollGrid16x8 |
| <a id="wavyscrollgrid16x8"></a>40 | `WavyScrollGrid16x8` |  | V | EffectCb_WavyScrollGrid16x8 |
| <a id="sweptsurfacemesh"></a>41 | `SweptSurfaceMesh` |  | V | EffectCb_SweptSurfaceMesh |
| <a id="scrollgrid6x4"></a>42 | `ScrollGrid6x4` |  | V | EffectCb_ScrollGrid6x4 |
| <a id="sweptsurfacemesh"></a>43 | `SweptSurfaceMesh` |  | V | EffectCb_SweptSurfaceMesh |
| <a id="sweptsurfacemesh"></a>44 | `SweptSurfaceMesh` |  | V | EffectCb_SweptSurfaceMesh |
| <a id="sweptsurfacemesh"></a>45 | `SweptSurfaceMesh` |  | V | EffectCb_SweptSurfaceMesh |
| <a id="sweptsurfacemesh"></a>46 | `SweptSurfaceMesh` |  | V | EffectCb_SweptSurfaceMesh |
| <a id="sweptsurfacemesh"></a>47 | `SweptSurfaceMesh` |  | V | EffectCb_SweptSurfaceMesh |
| <a id="sweptsurfacemesh"></a>48 | `SweptSurfaceMesh` |  | V | EffectCb_SweptSurfaceMesh |
| <a id="sweptsurfacemesh"></a>49 | `SweptSurfaceMesh` |  | V | EffectCb_SweptSurfaceMesh |
| <a id="sweptsurfacemesh"></a>50 | `SweptSurfaceMesh` |  | V | EffectCb_SweptSurfaceMesh |
| <a id="tubemesh8x8"></a>51 | `TubeMesh8x8` |  | V | EffectCb_TubeMesh8x8 |
| <a id="tubemesh8x8"></a>52 | `TubeMesh8x8` |  | V | EffectCb_TubeMesh8x8 |
| <a id="particleemitterspawner"></a>53 | `ParticleEmitterSpawner` |  | V | EffectCb_ParticleEmitterSpawner |
| <a id="tubemesh8x8"></a>54 | `TubeMesh8x8` |  | V | EffectCb_TubeMesh8x8 |
| <a id="tubemesh8x8"></a>55 | `TubeMesh8x8` |  | V | EffectCb_TubeMesh8x8 |
| <a id="sweptsurfacemesh"></a>56 | `SweptSurfaceMesh` |  | V | EffectCb_SweptSurfaceMesh |
| <a id="scrollgrid6x4"></a>57 | `ScrollGrid6x4` |  | V | EffectCb_ScrollGrid6x4 |
| <a id="spiraloverlay"></a>58 | `SpiralOverlay` |  | V | EffectCb_SpiralOverlay |
| <a id="spiraloverlay"></a>59 | `SpiralOverlay` |  | V | EffectCb_SpiralOverlay |
| <a id="scrollgrid6x4"></a>60 | `ScrollGrid6x4` |  | V | EffectCb_ScrollGrid6x4 |
| <a id="tubemesh8x8"></a>61 | `TubeMesh8x8` |  | V | EffectCb_TubeMesh8x8 |
| <a id="scrollgrid16x8"></a>62 | `ScrollGrid16x8` |  | V | EffectCb_ScrollGrid16x8 |
| <a id="scrollgrid6x4"></a>63 | `ScrollGrid6x4` |  | V | EffectCb_ScrollGrid6x4 |
| <a id="wavyscrollgrid16x8"></a>64 | `WavyScrollGrid16x8` |  | V | EffectCb_WavyScrollGrid16x8 |
| <a id="spiraloverlay"></a>65 | `SpiralOverlay` |  | V | EffectCb_SpiralOverlay |
| <a id="scrollgrid6x4"></a>66 | `ScrollGrid6x4` |  | V | EffectCb_ScrollGrid6x4 |
| <a id="sweptsurfacemesh"></a>67 | `SweptSurfaceMesh` |  | V | EffectCb_SweptSurfaceMesh |
| <a id="scrollgrid6x4"></a>68 | `ScrollGrid6x4` |  | V | EffectCb_ScrollGrid6x4 |
| <a id="spiraloverlay"></a>69 | `SpiralOverlay` |  | V | EffectCb_SpiralOverlay |
| <a id="scrollgrid6x4"></a>70 | `ScrollGrid6x4` |  | V | EffectCb_ScrollGrid6x4 |
| <a id="spiraloverlay"></a>71 | `SpiralOverlay` |  | V | EffectCb_SpiralOverlay |
| <a id="ribbonburst8x8"></a>72 | `RibbonBurst8x8` |  | V | EffectCb_RibbonBurst8x8 |
| <a id="scrollgrid6x4"></a>73 | `ScrollGrid6x4` |  | V | EffectCb_ScrollGrid6x4 |
| <a id="tubemesh8x8"></a>74 | `TubeMesh8x8` |  | V | EffectCb_TubeMesh8x8 |
| <a id="spiraloverlay"></a>75 | `SpiralOverlay` |  | V | EffectCb_SpiralOverlay |
| <a id="tubemesh8x8"></a>76 | `TubeMesh8x8` |  | V | EffectCb_TubeMesh8x8 |
| <a id="spiraloverlay"></a>77 | `SpiralOverlay` |  | V | EffectCb_SpiralOverlay |
| <a id="scrollgrid6x4"></a>78 | `ScrollGrid6x4` |  | V | EffectCb_ScrollGrid6x4 |
| <a id="sweptsurfacemesh"></a>79 | `SweptSurfaceMesh` |  | V | EffectCb_SweptSurfaceMesh |
| <a id="tubemesh8x8"></a>80 | `TubeMesh8x8` |  | V | EffectCb_TubeMesh8x8 |
| <a id="tubemesh8x8"></a>81 | `TubeMesh8x8` |  | V | EffectCb_TubeMesh8x8 |
| <a id="tubemesh8x8"></a>82 | `TubeMesh8x8` |  | V | EffectCb_TubeMesh8x8 |
| <a id="tubemesh8x8"></a>83 | `TubeMesh8x8` |  | V | EffectCb_TubeMesh8x8 |
| <a id="tubemesh8x8"></a>84 | `TubeMesh8x8` |  | V | EffectCb_TubeMesh8x8 |
| <a id="sweptsurfacemesh"></a>85 | `SweptSurfaceMesh` |  | V | EffectCb_SweptSurfaceMesh |
| <a id="tubemesh8x8"></a>86 | `TubeMesh8x8` |  | V | EffectCb_TubeMesh8x8 |
| <a id="tubemesh8x8"></a>87 | `TubeMesh8x8` |  | V | EffectCb_TubeMesh8x8 |
| <a id="roundmesh16x8"></a>88 | `RoundMesh16x8` |  | V | EffectCb_RoundMesh16x8 |
| <a id="tubemesh8x8"></a>89 | `TubeMesh8x8` |  | V | EffectCb_TubeMesh8x8 |
| <a id="scrollgrid6x4"></a>90 | `ScrollGrid6x4` |  | V | EffectCb_ScrollGrid6x4 |
| <a id="ribbonburst8x8"></a>91 | `RibbonBurst8x8` |  | V | EffectCb_RibbonBurst8x8 |
| <a id="profiledtubemesh"></a>92 | `ProfiledTubeMesh` |  | V | EffectCb_ProfiledTubeMesh |
| <a id="ribbonburst8x8"></a>93 | `RibbonBurst8x8` |  | V | EffectCb_RibbonBurst8x8 |
| <a id="roundmesh16x8"></a>94 | `RoundMesh16x8` |  | V | EffectCb_RoundMesh16x8 |
| <a id="profiledtubemesh"></a>95 | `ProfiledTubeMesh` |  | V | EffectCb_ProfiledTubeMesh |
| <a id="ribbonburst8x8"></a>96 | `RibbonBurst8x8` |  | V | EffectCb_RibbonBurst8x8 |
| <a id="sweptsurfacemesh"></a>97 | `SweptSurfaceMesh` |  | V | EffectCb_SweptSurfaceMesh |
| <a id="ribbonburst8x8"></a>98 | `RibbonBurst8x8` |  | V | EffectCb_RibbonBurst8x8 |
| <a id="sweptsurfacemesh"></a>99 | `SweptSurfaceMesh` |  | V | EffectCb_SweptSurfaceMesh |
| <a id="roundmesh16x8"></a>100 | `RoundMesh16x8` |  | V | EffectCb_RoundMesh16x8 |
| <a id="ribbonburstwithheads"></a>101 | `RibbonBurstWithHeads` |  | V | EffectCb_RibbonBurstWithHeads |
| <a id="ribbonburstwithheads"></a>102 | `RibbonBurstWithHeads` |  | V | EffectCb_RibbonBurstWithHeads |
| <a id="ribbonburstwithheads"></a>103 | `RibbonBurstWithHeads` |  | V | EffectCb_RibbonBurstWithHeads |
| <a id="sweptsurfacemesh"></a>104 | `SweptSurfaceMesh` |  | V | EffectCb_SweptSurfaceMesh |
| <a id="tubemesh8x8"></a>105 | `TubeMesh8x8` |  | V | EffectCb_TubeMesh8x8 |
| <a id="profiledtubemesh"></a>106 | `ProfiledTubeMesh` |  | V | EffectCb_ProfiledTubeMesh |
| <a id="spiraloverlay"></a>107 | `SpiralOverlay` |  | V | EffectCb_SpiralOverlay |
| <a id="ribbonburstwithheads"></a>108 | `RibbonBurstWithHeads` |  | V | EffectCb_RibbonBurstWithHeads |
| <a id="scrollgrid6x4"></a>109 | `ScrollGrid6x4` |  | V | EffectCb_ScrollGrid6x4 |
| <a id="scrollgrid6x4"></a>110 | `ScrollGrid6x4` |  | V | EffectCb_ScrollGrid6x4 |
| <a id="tubemesh8x8"></a>111 | `TubeMesh8x8` |  | V | EffectCb_TubeMesh8x8 |
| <a id="ribbonburstwithheads"></a>112 | `RibbonBurstWithHeads` |  | V | EffectCb_RibbonBurstWithHeads |
| <a id="ribbonburst8x8"></a>113 | `RibbonBurst8x8` |  | V | EffectCb_RibbonBurst8x8 |
| <a id="ribbonburst4x16"></a>114 | `RibbonBurst4x16` |  | V | EffectCb_RibbonBurst4x16 |
| <a id="scrollgrid6x4"></a>115 | `ScrollGrid6x4` |  | V | EffectCb_ScrollGrid6x4 |
| <a id="spiraloverlay"></a>116 | `SpiralOverlay` |  | V | EffectCb_SpiralOverlay |
| <a id="spiraloverlay"></a>117 | `SpiralOverlay` |  | V | EffectCb_SpiralOverlay |
| <a id="ribbonburst8x8"></a>118 | `RibbonBurst8x8` |  | V | EffectCb_RibbonBurst8x8 |
| <a id="sweptsurfacemeshhalf"></a>119 | `SweptSurfaceMeshHalf` |  | V | EffectCb_SweptSurfaceMeshHalf |
| <a id="ribbonburst4x16"></a>120 | `RibbonBurst4x16` |  | V | EffectCb_RibbonBurst4x16 |
| <a id="scrollgrid6x4"></a>121 | `ScrollGrid6x4` |  | V | EffectCb_ScrollGrid6x4 |
| <a id="scrollgrid6x4"></a>122 | `ScrollGrid6x4` |  | V | EffectCb_ScrollGrid6x4 |
| <a id="workcmd72"></a>123 | `WorkCmd72` |  | V | EffectCb_WorkCmd72 |
| <a id="sweptsurfacemesh"></a>124 | `SweptSurfaceMesh` |  | V | EffectCb_SweptSurfaceMesh |
| <a id="workcmd71"></a>125 | `WorkCmd71` |  | V | EffectCb_WorkCmd71 |
| <a id="particleemitterspawner"></a>126 | `ParticleEmitterSpawner` |  | V | EffectCb_ParticleEmitterSpawner |
| <a id="sweptsurfacemesh"></a>127 | `SweptSurfaceMesh` |  | V | EffectCb_SweptSurfaceMesh |
| <a id="sweptsurfacemesh"></a>128 | `SweptSurfaceMesh` |  | V | EffectCb_SweptSurfaceMesh |
| <a id="roundmesh16x8"></a>129 | `RoundMesh16x8` |  | V | EffectCb_RoundMesh16x8 |
| <a id="scrollgrid2x2"></a>130 | `ScrollGrid2x2` |  | V | EffectCb_ScrollGrid2x2 |
| <a id="ribbonburstwithheads"></a>131 | `RibbonBurstWithHeads` |  | V | EffectCb_RibbonBurstWithHeads |
| <a id="spiraloverlay"></a>132 | `SpiralOverlay` |  | V | EffectCb_SpiralOverlay |
| <a id="wavyscrollgrid16x8"></a>133 | `WavyScrollGrid16x8` |  | V | EffectCb_WavyScrollGrid16x8 |
| <a id="workcmd98cmd80eight"></a>134 | `WorkCmd98Cmd80Eight` |  | V | EffectCb_WorkCmd98Cmd80Eight |
| <a id="eventpointemitters"></a>135 | `EventPointEmitters` |  | V | EffectCb_EventPointEmitters |
| <a id="workcmd80six"></a>136 | `WorkCmd80Six` |  | V | EffectCb_WorkCmd80Six |
| <a id="spiraloverlay"></a>137 | `SpiralOverlay` |  | V | EffectCb_SpiralOverlay |
| <a id="scrollgrid6x4"></a>138 | `ScrollGrid6x4` |  | V | EffectCb_ScrollGrid6x4 |
| <a id="sixrequests"></a>139 | `SixRequests` |  | V | EffectCb_SixRequests |
| <a id="workcmd80six"></a>140 | `WorkCmd80Six` |  | V | EffectCb_WorkCmd80Six |
| <a id="workcmd72"></a>141 | `WorkCmd72` |  | V | EffectCb_WorkCmd72 |
| <a id="workcmd71"></a>142 | `WorkCmd71` |  | V | EffectCb_WorkCmd71 |
| <a id="clearflagandwait"></a>143 | `ClearFlagAndWait` |  | V | EffectCb_ClearFlagAndWait |
| <a id="wavyscrollgrid16x8"></a>144 | `WavyScrollGrid16x8` |  | V | EffectCb_WavyScrollGrid16x8 |
| <a id="workcmd72"></a>145 | `WorkCmd72` |  | V | EffectCb_WorkCmd72 |
| <a id="workcmd71"></a>146 | `WorkCmd71` |  | V | EffectCb_WorkCmd71 |
| <a id="scrollgrid6x4"></a>147 | `ScrollGrid6x4` |  | V | EffectCb_ScrollGrid6x4 |
| <a id="starttimer"></a>148 | `StartTimer` |  | V | EffectCb_StartTimer |
| <a id="scrollgrid6x4"></a>149 | `ScrollGrid6x4` |  | V | EffectCb_ScrollGrid6x4 |
| <a id="ribbonburst4x16"></a>150 | `RibbonBurst4x16` |  | V | EffectCb_RibbonBurst4x16 |
| <a id="spiraloverlay"></a>151 | `SpiralOverlay` |  | V | EffectCb_SpiralOverlay |
| <a id="sweptsurfacemesh"></a>152 | `SweptSurfaceMesh` |  | V | EffectCb_SweptSurfaceMesh |
| <a id="ribbonburst4x16"></a>153 | `RibbonBurst4x16` |  | V | EffectCb_RibbonBurst4x16 |
| <a id="spiraloverlay"></a>154 | `SpiralOverlay` |  | V | EffectCb_SpiralOverlay |
| <a id="sweptsurfacemesh"></a>155 | `SweptSurfaceMesh` |  | V | EffectCb_SweptSurfaceMesh |
| <a id="ribbonburst4x16"></a>156 | `RibbonBurst4x16` |  | V | EffectCb_RibbonBurst4x16 |
| <a id="spiraloverlay"></a>157 | `SpiralOverlay` |  | V | EffectCb_SpiralOverlay |
| <a id="sweptsurfacemesh"></a>158 | `SweptSurfaceMesh` |  | V | EffectCb_SweptSurfaceMesh |
| <a id="roundmesh16x8"></a>159 | `RoundMesh16x8` |  | V | EffectCb_RoundMesh16x8 |
| <a id="sweptsurfacemeshhalf"></a>160 | `SweptSurfaceMeshHalf` |  | V | EffectCb_SweptSurfaceMeshHalf |
| <a id="eventpointemitters3"></a>161 | `EventPointEmitters3` |  | V | EffectCb_EventPointEmitters3 |
| <a id="ribbonburst4x16"></a>162 | `RibbonBurst4x16` |  | V | EffectCb_RibbonBurst4x16 |
| <a id="spiraloverlay"></a>163 | `SpiralOverlay` |  | V | EffectCb_SpiralOverlay |
| <a id="sweptsurfacemesh"></a>164 | `SweptSurfaceMesh` |  | V | EffectCb_SweptSurfaceMesh |
| <a id="ribbonburst4x16"></a>165 | `RibbonBurst4x16` |  | V | EffectCb_RibbonBurst4x16 |
| <a id="spiraloverlay"></a>166 | `SpiralOverlay` |  | V | EffectCb_SpiralOverlay |
| <a id="sweptsurfacemesh"></a>167 | `SweptSurfaceMesh` |  | V | EffectCb_SweptSurfaceMesh |
| <a id="spiralatunit"></a>168 | `SpiralAtUnit` |  | V | EffectCb_SpiralAtUnit |
| <a id="spiralatunit"></a>169 | `SpiralAtUnit` |  | V | EffectCb_SpiralAtUnit |
| <a id="spiralatunit"></a>170 | `SpiralAtUnit` |  | V | EffectCb_SpiralAtUnit |
| <a id="spiralatunit"></a>171 | `SpiralAtUnit` |  | V | EffectCb_SpiralAtUnit |
| <a id="spiralatunit"></a>172 | `SpiralAtUnit` |  | V | EffectCb_SpiralAtUnit |
| <a id="scrollgrid16x8"></a>173 | `ScrollGrid16x8` |  | V | EffectCb_ScrollGrid16x8 |
| <a id="scrollgrid16x8"></a>174 | `ScrollGrid16x8` |  | V | EffectCb_ScrollGrid16x8 |
| <a id="sweptsurfacemesh"></a>175 | `SweptSurfaceMesh` |  | V | EffectCb_SweptSurfaceMesh |
| <a id="roundmesh16x8"></a>176 | `RoundMesh16x8` |  | V | EffectCb_RoundMesh16x8 |
| <a id="scrollgrid16x8"></a>177 | `ScrollGrid16x8` |  | V | EffectCb_ScrollGrid16x8 |
| <a id="sweptsurfacemesh"></a>178 | `SweptSurfaceMesh` |  | V | EffectCb_SweptSurfaceMesh |
| <a id="roundmesh16x8"></a>179 | `RoundMesh16x8` |  | V | EffectCb_RoundMesh16x8 |
| <a id="scrollgrid16x8"></a>180 | `ScrollGrid16x8` |  | V | EffectCb_ScrollGrid16x8 |
| <a id="sweptsurfacemesh"></a>181 | `SweptSurfaceMesh` |  | V | EffectCb_SweptSurfaceMesh |
| <a id="roundmesh16x8"></a>182 | `RoundMesh16x8` |  | V | EffectCb_RoundMesh16x8 |
| <a id="scrollgrid16x8"></a>183 | `ScrollGrid16x8` |  | V | EffectCb_ScrollGrid16x8 |
| <a id="sweptsurfacemesh"></a>184 | `SweptSurfaceMesh` |  | V | EffectCb_SweptSurfaceMesh |
| <a id="roundmesh16x8"></a>185 | `RoundMesh16x8` |  | V | EffectCb_RoundMesh16x8 |
| <a id="scrollgrid16x8"></a>186 | `ScrollGrid16x8` |  | V | EffectCb_ScrollGrid16x8 |
| <a id="sweptsurfacemesh"></a>187 | `SweptSurfaceMesh` |  | V | EffectCb_SweptSurfaceMesh |
| <a id="roundmesh16x8"></a>188 | `RoundMesh16x8` |  | V | EffectCb_RoundMesh16x8 |
| <a id="scrollgrid6x4"></a>189 | `ScrollGrid6x4` |  | V | EffectCb_ScrollGrid6x4 |
| <a id="workcmd72"></a>190 | `WorkCmd72` |  | V | EffectCb_WorkCmd72 |
| <a id="sweptsurfacemesh"></a>191 | `SweptSurfaceMesh` |  | V | EffectCb_SweptSurfaceMesh |
| <a id="workcmd71"></a>192 | `WorkCmd71` |  | V | EffectCb_WorkCmd71 |
| <a id="scrollgrid2x2"></a>193 | `ScrollGrid2x2` |  | V | EffectCb_ScrollGrid2x2 |
| <a id="scrollgrid2x2"></a>194 | `ScrollGrid2x2` |  | V | EffectCb_ScrollGrid2x2 |
| <a id="sweptsurfacemeshhalf"></a>195 | `SweptSurfaceMeshHalf` |  | V | EffectCb_SweptSurfaceMeshHalf |
| <a id="particleemitterspawner"></a>196 | `ParticleEmitterSpawner` |  | V | EffectCb_ParticleEmitterSpawner |
| <a id="sweptsurfacemesh"></a>197 | `SweptSurfaceMesh` |  | V | EffectCb_SweptSurfaceMesh |

## Behavior

- V: a callback's parameters are start / end pairs in its emitter record, blended through a curve byte from the effect file's 160-byte curve rows (g_EffectCurves) chosen by a nibble of the emitter words +28..+36.
- V: the drawing callbacks double-buffer 184-byte sprite records and link them into the depth-ordered draw list by the emitter's depth word +104 (clamped 4..383).
- V: slot 0 is an empty function; ids 139, 143 and 148 are EffectCb_SixRequests, EffectCb_ClearFlagAndWait and EffectCb_StartTimer.

## Notes

Names are ours; read 2026-12-04 (the mesh and particle callbacks at purpose level).

## Open questions

? which game effects use the callbacks outside the ribbon-trail family (the ribbon-trail users are listed in record EffectRibbonTrails).
