[dragon-panda.html](https://github.com/user-attachments/files/36270102/dragon-panda.html)
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Dragon and Panda, a Chinese Ink Scroll</title>
<meta name="claude:search" content="An interactive Chinese ink-painting scroll: a mighty dragon coils through golden clouds chasing a glowing pearl while a panda sits on a rock eating bamboo. Tap the panda for a speech bubble. Halftone mountains, auspicious clouds, a red seal and a dark mode. Like Chinese-style illustration or an ink animation poster.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,700;1,500&display=swap">
<style>
:root{
  --bg:#D8CBAB; --text:#2a2218; --paper:#EFE6D2; --ink:#1b1b1b; --red:#C8372D; --jade:#2F4A4A; --gold:#B8923A;
  --brush:"Cormorant Garamond","Palatino Linotype",Georgia,serif;
  --serif:"Cormorant Garamond","Palatino Linotype",Georgia,serif;
  box-sizing:border-box; padding-top:env(safe-area-inset-top,0px); padding-bottom:env(safe-area-inset-bottom,0px);
}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#101314;--text:#E9DFC4}}
:root[data-theme="dark"]{--bg:#101314;--text:#E9DFC4}
html{height:100%}
body{margin:0;min-height:100%;background:var(--bg);color:var(--text);font-family:var(--serif);display:flex;flex-direction:column;align-items:center;padding:28px 16px 40px;box-sizing:border-box}
header{text-align:center;margin-bottom:34px}
h1{font-family:var(--brush);font-weight:700;font-size:clamp(34px,6.4vw,72px);letter-spacing:.04em;margin:0;line-height:1.1}
header p{margin:10px 0 0;font-size:clamp(17px,2.4vw,21px);letter-spacing:.06em;font-style:italic;opacity:.8}
.scroll{position:relative;width:100%;max-width:1100px;background:var(--paper);box-shadow:0 18px 40px rgba(0,0,0,.28)}
.scroll::before,.scroll::after{content:"";position:absolute;left:-12px;right:-12px;height:16px;border-radius:8px;background:linear-gradient(#4a2e1b,#8a5a34 50%,#4a2e1b);z-index:2}
.scroll::before{top:-12px}.scroll::after{bottom:-12px}
svg{display:block;width:100%;height:auto}
footer{margin-top:40px;font-size:18px;letter-spacing:.04em;font-style:italic;opacity:.75;text-align:center;line-height:1.9}

/* Dragon is drawn in stroke by stroke, then floats */
.draw{stroke-dasharray:1;stroke-dashoffset:1;animation:draw 3.2s cubic-bezier(.5,.1,.3,1) .3s forwards}
@keyframes draw{to{stroke-dashoffset:0}}
.mane{transform-box:fill-box;transform-origin:left center;animation:sway 3.4s ease-in-out infinite}
.head{opacity:0;animation:show .8s ease 3s forwards}
@keyframes show{to{opacity:1}}
.float{animation:float 6s ease-in-out 3.6s infinite}
@keyframes float{50%{transform:translateY(-7px)}}
.whisk{transform-box:fill-box;transform-origin:right center;animation:sway 3s ease-in-out infinite}
.whisk.b{animation-delay:-1.4s}
@keyframes sway{50%{transform:rotate(6deg)}}
.cloud{animation:drift 26s ease-in-out infinite alternate}
.cloud.c2{animation-duration:34s;animation-delay:-9s}
.cloud.c3{animation-duration:30s;animation-delay:-17s}
@keyframes drift{to{transform:translateX(46px)}}
.pearl{transform-box:fill-box;transform-origin:center;animation:pulse 2.6s ease-in-out infinite}
@keyframes pulse{50%{transform:scale(1.18)}}
.panda{cursor:pointer;outline:none}
.bob{animation:bob 3.2s ease-in-out infinite}
@keyframes bob{50%{transform:translateY(3px)}}
.eyes{transform-box:fill-box;transform-origin:center;animation:blink 5s infinite}
@keyframes blink{0%,94%,100%{transform:scaleY(1)}97%{transform:scaleY(.1)}}
.bam{transform-box:fill-box;transform-origin:bottom center;animation:bam 5s ease-in-out infinite alternate}
.bam.b2{animation-duration:6.5s;animation-delay:-2s}
.bam.b3{animation-duration:5.6s;animation-delay:-3.5s}
@keyframes bam{to{transform:rotate(2.2deg)}}
#bub{opacity:0;transition:opacity .25s}
#bub.on{opacity:1}
.panda:focus-visible .focus{opacity:1}
.focus{opacity:0}
@media (prefers-reduced-motion:reduce){
  *{animation:none!important}
  .draw{stroke-dashoffset:0}.head{opacity:1}
}
</style>
</head>
<body>
<header>
  <h1>Dragon Above, Panda Below</h1>
  <p>Tap the panda to hear what it has to say</p>
</header>

<main class="scroll">
<svg viewBox="0 0 1200 700" role="img" aria-label="Ink-style scroll: a mighty dragon coils through clouds toward a glowing pearl, a panda sits on a rock eating bamboo, and bamboo sways on the right">
<defs>
  <pattern id="ht" width="9" height="9" patternUnits="userSpaceOnUse" patternTransform="rotate(45)"><circle cx="4.5" cy="4.5" r="1.4" fill="#1b1b1b"/></pattern>
  <filter id="mist"><feGaussianBlur stdDeviation="14"/></filter>
  <linearGradient id="bd" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#262a2b"/><stop offset="1" stop-color="#0f1112"/></linearGradient>
  <radialGradient id="pg"><stop offset="0" stop-color="#fff3c4"/><stop offset=".45" stop-color="#E8523F"/><stop offset="1" stop-color="#C8372D"/></radialGradient>
  <path id="D" d="M1160.0,410.0 L1148.0,389.2 L1132.9,370.5 L1113.9,355.8 L1091.1,348.8 L1067.6,352.7 L1047.3,365.4 L1031.1,383.1 L1018.1,403.3 L1005.1,423.5 L990.1,442.3 L972.3,458.5 L951.1,469.6 L927.4,471.5 L905.1,462.8 L886.7,447.5 L871.3,429.1 L857.0,409.7 L843.4,389.8 L829.9,369.9 L815.9,350.4 L800.6,331.8 L783.0,315.5 L762.0,303.9 L738.4,300.0 L715.0,304.6 L694.0,316.4 L676.0,332.2 L659.3,349.5 L642.1,366.4 L622.0,379.3 L598.4,382.1 L576.8,372.2 L562.8,352.9 L555.9,329.9 L552.5,306.1 L550.1,282.2 L546.9,258.3 L540.1,235.3 L525.2,216.9 L510.0,212.0"/>
  <mask id="rv"><path d="M1160.0,410.0 L1148.0,389.2 L1132.9,370.5 L1113.9,355.8 L1091.1,348.8 L1067.6,352.7 L1047.3,365.4 L1031.1,383.1 L1018.1,403.3 L1005.1,423.5 L990.1,442.3 L972.3,458.5 L951.1,469.6 L927.4,471.5 L905.1,462.8 L886.7,447.5 L871.3,429.1 L857.0,409.7 L843.4,389.8 L829.9,369.9 L815.9,350.4 L800.6,331.8 L783.0,315.5 L762.0,303.9 L738.4,300.0 L715.0,304.6 L694.0,316.4 L676.0,332.2 L659.3,349.5 L642.1,366.4 L622.0,379.3 L598.4,382.1 L576.8,372.2 L562.8,352.9 L555.9,329.9 L552.5,306.1 L550.1,282.2 L546.9,258.3 L540.1,235.3 L525.2,216.9 L510.0,212.0" class="draw" pathLength="1" fill="none" stroke="#fff" stroke-width="130" stroke-linecap="round"/></mask>
  <symbol id="cloud" viewBox="0 0 120 50"><path d="M4,44 C-2,26 18,16 30,28 C34,6 68,4 74,24 C92,16 112,30 104,44 Z" fill="#fbf4e2" stroke="#B8923A" stroke-width="2"/><path d="M40,34 c6,-9 18,-3 13,6 c-4,5 -11,3 -10,-2 M80,36 c5,-7 14,-2 10,5" fill="none" stroke="#B8923A" stroke-width="2" stroke-linecap="round"/></symbol>
  <path id="leaf" d="M0,0 C10,-7 28,-5 44,7 C28,11 10,9 0,0Z" fill="#4F7A5A"/>
</defs>

<!-- Sun, mountains, mist -->
<circle cx="760" cy="150" r="64" fill="#C8372D" opacity=".92"/>
<path d="M0,470 L0,360 C80,300 140,330 210,290 C290,240 340,300 420,330 C500,360 560,300 640,320 C720,340 790,280 880,300 C980,320 1040,270 1200,330 L1200,470Z" fill="#2F4A4A" opacity=".22"/>
<ellipse cx="520" cy="430" rx="420" ry="34" fill="#EFE6D2" filter="url(#mist)"/>
<path d="M0,700 L0,520 C120,440 200,500 300,470 C420,430 470,500 580,490 C700,480 760,430 880,460 C1000,490 1100,430 1200,480 L1200,700Z" fill="#2a3a38" opacity=".5"/>
<path d="M0,700 L0,520 C120,440 200,500 300,470 C420,430 470,500 580,490 C700,480 760,430 880,460 C1000,490 1100,430 1200,480 L1200,700Z" fill="url(#ht)" opacity=".45"/>
<ellipse cx="600" cy="672" rx="620" ry="34" fill="#1b1b1b" opacity=".14"/>

<!-- Clouds -->
<use class="cloud" href="#cloud" x="880" y="70" width="150" height="62"/>
<use class="cloud c2" href="#cloud" x="420" y="330" width="170" height="70"/>
<use class="cloud c3" href="#cloud" x="40" y="400" width="190" height="78"/>

<!-- Pearl -->
<circle class="pearl" cx="170" cy="262" r="32" fill="url(#pg)"/>
<circle cx="170" cy="262" r="52" fill="none" stroke="#B8923A" stroke-width="1.5" stroke-dasharray="3 7"/>

<!-- Dragon -->
<g class="float">
  <g mask="url(#rv)">
    
    <path d="M1131.9,359.4 L1142.5,358.0 L1125.2,353.7Z M1117.8,348.7 L1128.3,345.1 L1109.8,344.6Z M1101.0,341.5 L1110.4,335.0 L1091.8,339.8Z M1082.3,339.6 L1089.4,330.2 L1072.9,340.9Z M1063.9,343.5 L1068.1,332.1 L1055.4,347.3Z M1047.6,352.0 L1049.0,339.6 L1040.3,357.3Z M1033.7,363.2 L1032.9,350.4 L1027.6,369.6Z M1021.9,376.2 L1019.4,363.2 L1016.7,383.1Z M1011.9,390.2 L1008.0,377.2 L1007.6,397.1Z M1003.4,403.6 L999.6,390.2 L999.1,409.9Z M994.6,416.1 L991.5,402.1 L989.9,422.0Z M985.1,427.8 L983.0,413.2 L980.1,433.2Z M974.9,438.2 L974.2,423.2 L969.5,442.9Z M963.9,447.1 L965.5,431.7 L958.2,450.6Z M952.5,453.5 L957.1,438.4 L946.7,455.5Z M940.9,456.7 L949.6,443.1 L935.4,456.9Z M929.8,456.3 L942.6,445.9 L924.4,454.8Z M919.0,452.4 L934.5,445.9 L913.6,449.2Z M908.5,445.4 L925.4,442.2 L903.5,440.9Z M898.7,436.0 L916.3,435.4 L894.1,430.6Z M889.5,424.7 L907.4,425.7 L884.9,418.5Z M880.4,412.3 L898.6,414.0 L876.0,405.9Z M871.6,399.4 L890.1,401.7 L867.3,392.9Z M863.0,386.2 L881.8,388.8 L858.7,379.5Z M854.3,372.8 L873.5,375.5 L850.0,366.0Z M845.5,359.2 L865.1,361.7 L841.0,352.3Z M836.3,345.5 L856.3,347.6 L831.5,338.6Z M826.4,331.8 L846.8,333.0 L821.0,325.0Z M815.4,318.3 L836.2,318.0 L809.2,311.7Z M802.6,305.2 L823.6,302.7 L795.4,299.1Z M787.4,293.4 L808.1,287.5 L778.7,288.3Z M769.2,284.0 L788.5,273.7 L759.1,280.9Z M748.6,279.0 L765.0,264.0 L738.0,278.5Z M727.6,279.1 L740.3,260.4 L717.1,281.0Z M707.1,284.0 L715.4,262.5 L697.6,288.0Z M688.7,292.8 L692.8,269.8 L680.6,298.2Z M673.1,303.9 L673.9,280.2 L666.2,309.8Z M659.7,315.8 L658.5,291.8 L653.6,321.8Z M647.8,327.6 L645.8,303.3 L642.2,333.3Z M636.8,338.7 L635.3,313.9 L631.6,343.6Z M626.4,348.1 L627.0,322.9 L621.5,351.8Z M616.9,354.7 L622.2,329.7 L612.8,356.6Z M609.2,357.5 L622.1,335.1 L605.8,357.7Z M602.3,357.3 L622.7,340.8 L598.9,356.4Z M596.2,354.9 L621.5,346.8 L593.3,352.7Z M590.8,349.9 L617.8,350.8 L588.6,346.5Z M586.5,342.2 L612.5,350.5 L584.6,337.0Z M583.1,331.2 L607.6,344.0 L581.8,324.8Z M580.8,317.9 L604.2,333.3 L579.9,310.7Z M579.2,303.3 L602.2,319.9 L578.6,295.5Z M578.0,287.5 L601.1,304.7 L577.4,279.3Z M576.6,270.9 L600.4,287.6 L575.6,262.2Z M574.2,253.1 L599.4,268.4 L572.3,243.8Z M569.7,234.0 L597.0,246.0 L565.8,223.4Z" fill="#C8372D"/>
    <path d="M1163.6,408.2 L1162.2,404.3 L1160.6,400.6 L1158.8,396.8 L1156.9,393.1 L1154.9,389.5 L1152.9,385.9 L1150.7,382.3 L1148.4,378.9 L1146.0,375.4 L1143.4,372.0 L1140.7,368.7 L1137.9,365.5 L1135.0,362.4 L1131.9,359.4 L1128.6,356.5 L1125.2,353.7 L1121.6,351.1 L1117.8,348.7 L1113.9,346.5 L1109.8,344.6 L1105.5,342.9 L1101.0,341.5 L1096.4,340.5 L1091.8,339.8 L1087.1,339.5 L1082.3,339.6 L1077.6,340.1 L1072.9,340.9 L1068.4,342.1 L1063.9,343.5 L1059.6,345.3 L1055.4,347.3 L1051.4,349.5 L1047.6,352.0 L1043.9,354.6 L1040.3,357.3 L1037.0,360.2 L1033.7,363.2 L1030.6,366.4 L1027.6,369.6 L1024.7,372.8 L1021.9,376.2 L1019.3,379.6 L1016.7,383.1 L1014.3,386.6 L1011.9,390.2 L1009.7,393.8 L1007.6,397.1 L1005.5,400.4 L1003.4,403.6 L1001.3,406.8 L999.1,409.9 L996.9,413.0 L994.6,416.1 L992.3,419.1 L989.9,422.0 L987.5,424.9 L985.1,427.8 L982.6,430.5 L980.1,433.2 L977.5,435.7 L974.9,438.2 L972.2,440.6 L969.5,442.9 L966.7,445.1 L963.9,447.1 L961.1,448.9 L958.2,450.6 L955.3,452.1 L952.5,453.5 L949.6,454.6 L946.7,455.5 L943.8,456.2 L940.9,456.7 L938.1,456.9 L935.4,456.9 L932.5,456.7 L929.8,456.3 L927.1,455.6 L924.4,454.8 L921.7,453.7 L919.0,452.4 L916.3,450.9 L913.6,449.2 L911.1,447.4 L908.5,445.4 L906.0,443.2 L903.5,440.9 L901.1,438.5 L898.7,436.0 L896.4,433.3 L894.1,430.6 L891.8,427.7 L889.5,424.7 L887.2,421.6 L884.9,418.5 L882.6,415.4 L880.4,412.3 L878.2,409.1 L876.0,405.9 L873.8,402.7 L871.6,399.4 L869.5,396.1 L867.3,392.9 L865.1,389.5 L863.0,386.2 L860.8,382.9 L858.7,379.5 L856.5,376.2 L854.3,372.8 L852.2,369.4 L850.0,366.0 L847.8,362.6 L845.5,359.2 L843.3,355.7 L841.0,352.3 L838.7,348.9 L836.3,345.5 L833.9,342.0 L831.5,338.6 L829.0,335.2 L826.4,331.8 L823.8,328.4 L821.0,325.0 L818.3,321.6 L815.4,318.3 L812.3,314.9 L809.2,311.7 L806.0,308.4 L802.6,305.2 L799.1,302.1 L795.4,299.1 L791.5,296.2 L787.4,293.4 L783.2,290.8 L778.7,288.3 L774.0,286.1 L769.2,284.0 L764.2,282.3 L759.1,280.9 L753.8,279.8 L748.6,279.0 L743.2,278.6 L738.0,278.5 L732.8,278.6 L727.6,279.1 L722.3,279.9 L717.1,281.0 L712.1,282.3 L707.1,284.0 L702.2,285.9 L697.6,288.0 L693.1,290.3 L688.7,292.8 L684.6,295.5 L680.6,298.2 L676.8,301.0 L673.1,303.9 L669.6,306.8 L666.2,309.8 L662.9,312.8 L659.7,315.8 L656.6,318.8 L653.6,321.8 L650.7,324.7 L647.8,327.6 L645.0,330.5 L642.2,333.3 L639.5,336.0 L636.8,338.7 L634.2,341.2 L631.6,343.6 L629.0,346.0 L626.4,348.1 L624.0,350.0 L621.5,351.8 L619.2,353.4 L616.9,354.7 L614.8,355.7 L612.8,356.6 L610.9,357.1 L609.2,357.5 L607.5,357.7 L605.8,357.7 L604.1,357.6 L602.3,357.3 L600.4,356.9 L598.9,356.4 L597.7,355.8 L596.2,354.9 L594.7,353.8 L593.3,352.7 L592.0,351.4 L590.8,349.9 L589.6,348.3 L588.6,346.5 L587.5,344.4 L586.5,342.2 L585.5,339.7 L584.6,337.0 L583.8,334.2 L583.1,331.2 L582.4,328.0 L581.8,324.8 L581.3,321.4 L580.8,317.9 L580.3,314.4 L579.9,310.7 L579.6,307.0 L579.2,303.3 L578.9,299.4 L578.6,295.5 L578.3,291.6 L578.0,287.5 L577.7,283.5 L577.4,279.3 L577.0,275.1 L576.6,270.9 L576.1,266.5 L575.6,262.2 L574.9,257.7 L574.2,253.1 L573.3,248.5 L572.3,243.8 L571.1,238.9 L569.7,234.0 L568.0,229.0 L565.8,223.4 L563.0,217.9 L560.1,212.9 L556.5,207.7 L552.1,202.4 L546.7,197.1 L540.1,192.4 L532.9,188.6 L526.0,186.0 L520.1,184.5 L515.6,183.6 L504.4,240.4 L507.7,241.0 L509.7,241.4 L510.3,241.5 L510.2,241.4 L510.2,241.3 L510.6,241.5 L511.3,242.4 L512.4,243.7 L513.5,245.6 L514.5,247.2 L515.3,249.0 L516.3,251.6 L517.2,254.3 L518.0,257.2 L518.8,260.3 L519.5,263.5 L520.2,266.9 L520.8,270.3 L521.4,273.9 L521.9,277.5 L522.5,281.2 L522.9,285.0 L523.4,288.8 L523.8,292.7 L524.3,296.7 L524.8,300.7 L525.2,304.8 L525.7,308.9 L526.3,313.1 L526.8,317.4 L527.5,321.7 L528.2,326.1 L529.0,330.5 L529.9,335.0 L531.0,339.6 L532.2,344.3 L533.5,349.0 L535.1,353.8 L537.0,358.6 L539.1,363.6 L541.6,368.5 L544.5,373.4 L547.8,378.3 L551.6,383.0 L555.7,387.5 L560.4,391.7 L565.4,395.4 L570.6,398.7 L576.1,401.5 L582.3,404.0 L588.6,405.7 L594.5,406.8 L600.7,407.4 L607.0,407.5 L613.3,407.0 L619.5,405.9 L625.5,404.2 L631.2,402.1 L636.5,399.6 L641.4,396.9 L646.0,394.0 L650.2,390.9 L654.1,387.8 L657.8,384.6 L661.3,381.4 L664.5,378.3 L667.7,375.1 L670.7,372.0 L673.6,368.9 L676.4,365.8 L679.2,362.8 L681.8,359.8 L684.5,356.9 L687.1,354.1 L689.7,351.3 L692.2,348.6 L694.8,346.0 L697.3,343.5 L699.9,341.1 L702.4,338.8 L704.9,336.6 L707.5,334.5 L710.0,332.6 L712.6,330.8 L715.1,329.2 L717.7,327.7 L720.3,326.4 L722.8,325.3 L725.4,324.3 L728.1,323.4 L730.7,322.7 L733.3,322.2 L736.1,321.8 L738.9,321.6 L741.7,321.5 L744.3,321.6 L747.0,321.9 L749.6,322.3 L752.3,322.9 L754.9,323.7 L757.5,324.6 L760.1,325.8 L762.8,327.0 L765.4,328.5 L768.0,330.1 L770.6,331.9 L773.2,333.8 L775.8,335.9 L778.3,338.1 L780.9,340.4 L783.4,342.9 L785.9,345.4 L788.4,348.0 L790.8,350.7 L793.2,353.4 L795.6,356.3 L798.0,359.2 L800.4,362.1 L802.7,365.1 L805.1,368.1 L807.4,371.2 L809.7,374.3 L812.0,377.5 L814.4,380.6 L816.7,383.8 L819.0,387.1 L821.3,390.3 L823.6,393.6 L825.9,396.8 L828.2,400.1 L830.5,403.4 L832.9,406.7 L835.3,410.0 L837.6,413.3 L840.0,416.6 L842.5,419.9 L844.9,423.2 L847.4,426.5 L849.9,429.8 L852.4,433.1 L855.0,436.3 L857.6,439.6 L860.2,442.8 L862.9,446.0 L865.7,449.3 L868.5,452.5 L871.5,455.8 L874.7,459.0 L877.9,462.2 L881.4,465.3 L884.9,468.3 L888.6,471.1 L892.5,473.8 L896.6,476.5 L900.9,478.8 L905.3,481.0 L910.0,482.9 L914.8,484.6 L919.8,485.9 L924.9,486.8 L930.2,487.3 L935.4,487.4 L940.6,487.1 L945.8,486.3 L950.7,485.2 L955.6,483.8 L960.3,482.0 L964.7,480.0 L969.0,477.7 L973.1,475.3 L977.0,472.7 L980.7,469.9 L984.3,467.0 L987.7,464.1 L991.0,461.0 L994.1,457.9 L997.1,454.7 L1000.0,451.4 L1002.9,448.1 L1005.6,444.8 L1008.2,441.4 L1010.7,437.9 L1013.2,434.5 L1015.6,431.0 L1017.9,427.4 L1020.1,423.9 L1022.3,420.3 L1024.5,416.7 L1026.5,413.1 L1028.6,409.5 L1030.5,405.9 L1032.3,402.5 L1034.2,399.3 L1036.1,396.1 L1038.1,393.0 L1040.2,389.9 L1042.3,387.0 L1044.6,384.1 L1046.9,381.2 L1049.3,378.5 L1051.7,376.0 L1054.3,373.5 L1056.9,371.1 L1059.6,368.9 L1062.5,366.9 L1065.3,365.0 L1068.3,363.3 L1071.3,361.8 L1074.4,360.6 L1077.5,359.5 L1080.7,358.7 L1083.9,358.2 L1087.2,357.9 L1090.5,357.8 L1093.8,358.0 L1097.1,358.5 L1100.4,359.3 L1103.6,360.3 L1106.9,361.5 L1110.1,362.9 L1113.2,364.6 L1116.3,366.4 L1119.3,368.5 L1122.2,370.6 L1125.1,373.0 L1127.9,375.5 L1130.6,378.1 L1133.2,380.8 L1135.8,383.6 L1138.3,386.5 L1140.7,389.4 L1143.1,392.5 L1145.4,395.6 L1147.6,398.8 L1149.8,402.0 L1152.0,405.2 L1154.1,408.5 L1156.4,411.8Z" fill="url(#bd)" stroke="#B8923A" stroke-width="1.8" stroke-linejoin="round"/>
    <path d="M1148.4,378.9 Q1139.9,378.1 1138.3,386.5 M1140.7,368.7 Q1131.5,368.8 1130.6,378.1 M1131.9,359.4 Q1122.0,360.6 1122.2,370.6 M1121.6,351.1 Q1111.3,354.1 1113.2,364.6 M1109.8,344.6 Q1099.6,349.7 1103.6,360.3 M1096.4,340.5 Q1087.2,348.1 1093.8,358.0 M1082.3,339.6 Q1074.8,349.6 1083.9,358.2 M1068.4,342.1 Q1063.0,354.0 1074.4,360.6 M1055.4,347.3 Q1052.4,360.6 1065.3,365.0 M1043.9,354.6 Q1043.0,368.7 1056.9,371.1 M1033.7,363.2 Q1034.6,377.9 1049.3,378.5 M1024.7,372.8 Q1027.2,387.8 1042.3,387.0 M1016.7,383.1 Q1020.6,398.3 1036.1,396.1 M1009.7,393.8 Q1014.6,409.2 1030.5,405.9 M1003.4,403.6 Q1008.1,419.6 1024.5,416.7 M996.9,413.0 Q1000.9,429.7 1017.9,427.4 M989.9,422.0 Q993.2,439.3 1010.7,437.9 M982.6,430.5 Q984.8,448.4 1002.9,448.1 M974.9,438.2 Q975.7,456.7 994.1,457.9 M966.7,445.1 Q965.6,464.0 984.3,467.0 M958.2,450.6 Q954.6,469.6 973.1,475.3 M949.6,454.6 Q942.6,473.1 960.3,482.0 M940.9,456.7 Q930.0,473.7 945.8,486.3 M932.5,456.7 Q917.6,470.9 930.2,487.3 M924.4,454.8 Q906.2,465.4 914.8,484.6 M916.3,450.9 Q896.0,457.9 900.9,478.8 M908.5,445.4 Q887.0,449.3 888.6,471.1 M901.1,438.5 Q878.9,439.9 877.9,462.2 M894.1,430.6 Q871.4,430.0 868.5,452.5 M887.2,421.6 Q864.2,420.1 860.2,442.8 M880.4,412.3 Q857.1,410.1 852.4,433.1 M873.8,402.7 Q850.1,399.9 844.9,423.2 M867.3,392.9 Q843.3,389.7 837.6,413.3 M860.8,382.9 Q836.5,379.5 830.5,403.4 M854.3,372.8 Q829.6,369.3 823.6,393.6 M847.8,362.6 Q822.6,359.2 816.7,383.8 M841.0,352.3 Q815.5,349.3 809.7,374.3 M833.9,342.0 Q808.0,339.5 802.7,365.1 M826.4,331.8 Q800.0,330.2 795.6,356.3 M818.3,321.6 Q791.4,321.3 788.4,348.0 M809.2,311.7 Q782.1,313.3 780.9,340.4 M799.1,302.1 Q771.9,306.3 773.2,333.8 M787.4,293.4 Q760.6,301.0 765.4,328.5 M774.0,286.1 Q748.4,297.9 757.5,324.6 M759.1,280.9 Q735.7,297.4 749.6,322.3 M743.2,278.6 Q723.1,299.4 741.7,321.5 M727.6,279.1 Q711.0,303.3 733.3,322.2 M712.1,282.3 Q699.9,309.3 725.4,324.3 M697.6,288.0 Q689.8,316.9 717.7,327.7 M684.6,295.5 Q680.6,325.5 710.0,332.6 M673.1,303.9 Q672.1,334.5 702.4,338.8 M662.9,312.8 Q663.9,343.7 694.8,346.0 M653.6,321.8 Q655.8,353.0 687.1,354.1 M645.0,330.5 Q647.5,362.0 679.2,362.8 M636.8,338.7 Q638.8,370.6 670.7,372.0 M629.0,346.0 Q629.2,378.2 661.3,381.4 M621.5,351.8 Q618.3,384.3 650.2,390.9 M614.8,355.7 Q605.9,387.4 636.5,399.6 M609.2,357.5 Q592.6,386.3 619.5,405.9 M604.1,357.6 Q580.0,381.0 600.7,407.4 M598.9,356.4 Q569.2,372.7 582.3,404.0 M594.7,353.8 Q561.3,361.4 565.4,395.4 M590.8,349.9 Q556.3,348.8 551.6,383.0 M587.5,344.4 Q553.7,335.8 541.6,368.5 M584.6,337.0 Q552.3,323.1 535.1,353.8 M582.4,328.0 Q551.5,310.7 531.0,339.6 M580.8,317.9 Q550.8,298.3 528.2,326.1 M579.6,307.0 Q550.2,286.1 526.3,313.1 M578.6,295.5 Q549.4,273.9 524.8,300.7 M577.7,283.5 Q548.1,261.7 523.4,288.8 M576.6,270.9 Q546.3,249.6 521.9,277.5 M574.9,257.7 Q543.4,237.7 520.2,266.9 M572.3,243.8 Q539.1,226.1 518.0,257.2 M568.0,229.0 Q532.6,215.3 515.3,249.0 M560.1,212.9 Q522.3,206.8 512.4,243.7" fill="none" stroke="#D8A93C" stroke-width="1.3" opacity=".5"/>
  </g>
  <g class="head" transform="translate(430,215) scale(1.25) rotate(-3)">
    <g class="mane">
      <path d="M50,-40 C90,-76 140,-64 190,-100" fill="none" stroke="#C8372D" stroke-width="10" stroke-linecap="round"/>
      <path d="M58,-18 C110,-34 160,-12 214,-34" fill="none" stroke="#C8372D" stroke-width="10" stroke-linecap="round"/>
      <path d="M60,4 C112,14 150,36 204,22" fill="none" stroke="#C8372D" stroke-width="9" stroke-linecap="round"/>
      <path d="M50,-40 C90,-76 140,-64 190,-100 M58,-18 C110,-34 160,-12 214,-34 M60,4 C112,14 150,36 204,22" fill="none" stroke="#F0C45A" stroke-width="3" stroke-linecap="round"/>
    </g>
    <path d="M30,-48 C40,-92 82,-112 134,-114" fill="none" stroke="#B8923A" stroke-width="11" stroke-linecap="round"/>
    <path d="M62,-86 C72,-112 72,-132 94,-148 M98,-104 C108,-120 122,-124 140,-142" fill="none" stroke="#B8923A" stroke-width="7" stroke-linecap="round"/>
    <path d="M12,-50 C16,-80 40,-98 70,-104" fill="none" stroke="#8a6a24" stroke-width="7" stroke-linecap="round"/>
    <path d="M62,-4 C84,6 104,30 134,30 C112,16 102,6 88,-14Z" fill="#C8372D"/>
    <path d="M40,14 C10,34 -40,42 -100,52 C-122,54 -132,46 -124,38 C-100,30 -70,24 -40,20 C-20,18 10,18 40,14Z" fill="#17191a" stroke="#B8923A" stroke-width="1.5"/>
    <path d="M-112,30 C-70,28 -30,26 0,24 C-30,38 -80,40 -114,38Z" fill="#C8372D"/>
    <path d="M62,-14 C50,-52 0,-58 -35,-44 C-75,-34 -110,-34 -138,-14 C-146,-6 -140,4 -126,6 C-100,12 -60,10 -30,20 C0,26 40,22 62,8Z" fill="#17191a" stroke="#B8923A" stroke-width="1.8" stroke-linejoin="round"/>
    <path d="M-122,6 l5,19 l8,-18z M-96,11 l5,17 l8,-16z M-118,38 l5,-15 l6,15z" fill="#F7F0DC"/>
    <path d="M-132,-20 q8,-9 15,0" fill="none" stroke="#D8A93C" stroke-width="2.5" stroke-linecap="round"/>
    <circle cx="-123" cy="-11" r="3.4" fill="#EFE6D2"/>
    <path d="M-8,-44 Q-34,-42 -58,-24" fill="none" stroke="#5a1710" stroke-width="8" stroke-linecap="round"/>
    <path d="M-48,-22 Q-30,-40 -10,-22 Q-30,-14 -48,-22Z" fill="#F0C45A"/>
    <ellipse cx="-29" cy="-26" rx="2.6" ry="8" fill="#17191a"/>
    <path d="M-132,-8 C-190,-44 -232,0 -300,-30" class="whisk" fill="none" stroke="#17191a" stroke-width="3.5" stroke-linecap="round"/>
    <path d="M-128,2 C-196,34 -240,0 -310,32" class="whisk b" fill="none" stroke="#17191a" stroke-width="3.5" stroke-linecap="round"/>
  </g>
</g>

<!-- Bamboo -->
<g stroke-linecap="round">
  <g class="bam"><path d="M1090,700 L1086,300" stroke="#4F7A5A" stroke-width="12" fill="none"/><path d="M1080,600h14M1081,520h14M1083,440h14M1084,370h14" stroke="#2c4a35" stroke-width="3"/><use href="#leaf" x="1086" y="370" transform="rotate(-20 1086 370)"/><use href="#leaf" x="1086" y="450" transform="rotate(-160 1086 450)" /><use href="#leaf" x="1086" y="320" transform="rotate(10 1086 320)"/></g>
  <g class="bam b2"><path d="M1135,700 L1142,250" stroke="#5c8a67" stroke-width="10" fill="none"/><path d="M1130,620h12M1132,540h12M1134,450h12M1137,350h12" stroke="#2c4a35" stroke-width="3"/><use href="#leaf" x="1139" y="350" transform="rotate(-30 1139 350)"/><use href="#leaf" x="1139" y="280" transform="rotate(-170 1139 280)"/><use href="#leaf" x="1142" y="256" transform="rotate(-5 1142 256)"/></g>
  <g class="bam b3"><path d="M1175,700 L1170,380" stroke="#4F7A5A" stroke-width="9" fill="none"/><path d="M1170,620h11M1171,540h11M1170,460h11" stroke="#2c4a35" stroke-width="3"/><use href="#leaf" x="1170" y="460" transform="rotate(-150 1170 460)"/><use href="#leaf" x="1170" y="390" transform="rotate(-15 1170 390)"/></g>
</g>

<!-- Rock and panda -->
<path d="M430,650 C440,604 520,596 560,598 C620,596 700,602 712,650 Z" fill="#3b3b3b"/>
<path d="M430,650 C440,604 520,596 560,598 C620,596 700,602 712,650 Z" fill="url(#ht)" opacity=".5"/>
<g class="panda" id="panda" tabindex="0" role="button" aria-label="Panda. Activate to hear it speak" transform="translate(570,520)">
  <rect class="focus" x="-90" y="-100" width="180" height="220" rx="20" fill="none" stroke="#C8372D" stroke-width="3" stroke-dasharray="6 6"/>
  <g class="bob">
    <ellipse cx="-48" cy="84" rx="23" ry="16" fill="#1b1b1b"/><ellipse cx="48" cy="84" rx="23" ry="16" fill="#1b1b1b"/>
    <ellipse cx="0" cy="40" rx="62" ry="55" fill="#fbf8f0" stroke="#1b1b1b" stroke-width="3"/>
    <path d="M-40,48 L34,-36" stroke="#6f9a5c" stroke-width="10" stroke-linecap="round"/><path d="M-6,22l12,-9M16,0l12,-9" stroke="#2c4a35" stroke-width="3"/>
    <use href="#leaf" x="32" y="-38" transform="rotate(-30 32 -38)"/><use href="#leaf" x="32" y="-38" transform="rotate(-70 32 -38)"/>
    <ellipse cx="-50" cy="34" rx="15" ry="30" fill="#1b1b1b" transform="rotate(25 -50 34)"/>
    <ellipse cx="50" cy="26" rx="15" ry="30" fill="#1b1b1b" transform="rotate(-35 50 26)"/>
    <circle cx="-36" cy="-76" r="15" fill="#1b1b1b"/><circle cx="36" cy="-76" r="15" fill="#1b1b1b"/>
    <circle cx="0" cy="-38" r="46" fill="#fbf8f0" stroke="#1b1b1b" stroke-width="3"/>
    <ellipse cx="-18" cy="-40" rx="11" ry="15" fill="#1b1b1b" transform="rotate(20 -18 -40)"/>
    <ellipse cx="18" cy="-40" rx="11" ry="15" fill="#1b1b1b" transform="rotate(-20 18 -40)"/>
    <g class="eyes"><circle cx="-17" cy="-41" r="3.6" fill="#fff"/><circle cx="17" cy="-41" r="3.6" fill="#fff"/></g>
    <circle cx="-31" cy="-22" r="6" fill="#e8a09a" opacity=".55"/><circle cx="31" cy="-22" r="6" fill="#e8a09a" opacity=".55"/>
    <ellipse cx="0" cy="-26" rx="7" ry="5" fill="#1b1b1b"/>
    <path d="M-9,-17 Q0,-8 9,-17" fill="none" stroke="#1b1b1b" stroke-width="2.5" stroke-linecap="round"/>
  </g>
</g>
<g id="bub" transform="translate(650,452)" aria-live="polite">
  <rect id="br" x="0" y="-20" width="120" height="40" rx="20" fill="#EFE6D2" stroke="#1b1b1b" stroke-width="2"/>
  <path d="M3,8 L-16,26 L16,19Z" fill="#EFE6D2" stroke="#1b1b1b" stroke-width="2" stroke-linejoin="round"/><rect x="2" y="6" width="14" height="10" fill="#EFE6D2"/>
  <text id="bt" x="18" y="6" font-size="21" font-weight="700" fill="#1b1b1b" font-family="'Cormorant Garamond',Georgia,serif">Yum!</text>
</g>

<!-- Seal -->
<g transform="translate(1108,86) rotate(-4)"><rect width="64" height="64" rx="4" fill="#C8372D"/><rect x="5" y="5" width="54" height="54" fill="none" stroke="#EFE6D2" stroke-width="2"/><text x="32" y="44" text-anchor="middle" font-size="30" font-weight="700" fill="#EFE6D2" font-family="'Cormorant Garamond',Georgia,serif">FU</text></g>
</svg>
</main>

<footer>The dragon brings luck from the sky.<br>The panda brings calm from the ground.</footer>

<script>
(function(){
  var p=document.getElementById('panda'),b=document.getElementById('bub'),t=document.getElementById('bt');
  var br=document.getElementById('br'),words=['Yum!','Dragon, come rest!','One more bamboo?','Rawr… I mean hi!','Good luck is coming!'],i=0,timer;
  function say(){
    t.textContent=words[i++%words.length];
    br.setAttribute('width',Math.ceil(t.getBBox().width)+36);
    b.classList.add('on');
    clearTimeout(timer);
    timer=setTimeout(function(){b.classList.remove('on')},2400);
  }
  p.addEventListener('click',say);
  p.addEventListener('keydown',function(e){if(e.key==='Enter'||e.key===' '){e.preventDefault();say()}});
})();
</script>
</body>
</html>
