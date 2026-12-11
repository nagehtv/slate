<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#0b1f1c">
<link rel="manifest" href="manifest.webmanifest">
<link rel="icon" href="icon-192.png">
<link rel="apple-touch-icon" href="icon-192.png">
<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-capable" content="yes">
<title>مواقيت الصلاة</title>
<style>
:root{--bg:#081612;--card:#15403a;--card2:#1f564d;--tx:#ffffff;--mut:#cfe3dc;--gold:#ffd65c;--ok:#5af2b4;--warn:#ffb340;--bd:rgba(255,214,92,.5)}
:root[data-t=light]{--bg:#eef0e4;--card:#ffffff;--card2:#dfe6d2;--tx:#08201a;--mut:#38544c;--gold:#7a5200;--ok:#046c4e;--warn:#9a3d00;--bd:rgba(0,0,0,.3)}
@media(prefers-color-scheme:light){:root[data-t=auto]{--bg:#eef0e4;--card:#ffffff;--card2:#dfe6d2;--tx:#08201a;--mut:#38544c;--gold:#7a5200;--ok:#046c4e;--warn:#9a3d00;--bd:rgba(0,0,0,.3)}}
*{box-sizing:border-box;margin:0;padding:0;-webkit-tap-highlight-color:transparent}
html{overflow-x:hidden}
body{background:var(--bg);color:var(--tx);font-family:system-ui,"Segoe UI",Tahoma,Arial,sans-serif;min-height:100dvh;padding:env(safe-area-inset-top) 0 env(safe-area-inset-bottom)}
.app{max-width:560px;margin:0 auto;padding:10px 12px 18px}
header{display:flex;justify-content:space-between;align-items:center;margin-bottom:10px}
h1{font-size:1.15rem;color:var(--gold)}
h1 small{display:block;font-size:.72rem;color:var(--mut);font-weight:400}
button,select,input{font:inherit;color:inherit}
.ib{background:var(--card);border:1px solid var(--bd);border-radius:10px;min-width:40px;height:40px;font-size:1.1rem;cursor:pointer;color:var(--tx)}
.hb{display:flex;gap:6px}.ib.on{border-color:var(--gold);color:var(--gold);background:var(--card2)}
.stk{position:sticky;top:env(safe-area-inset-top,0px);z-index:6;background:var(--bg);padding-bottom:2px}
.hero{display:flex;align-items:center;justify-content:space-between;gap:10px;background:var(--card);border:1px solid var(--bd);border-radius:14px;padding:6px 14px;margin-bottom:8px}
.hero .r{text-align:start;min-width:0}.hero .l{text-align:end}
.hero .lb{color:var(--mut);font-size:.72rem;line-height:1.3}
.hero .nx{font-size:1.2rem;font-weight:800;color:var(--gold);line-height:1.2}
.hero .tm{font-size:1.45rem;font-weight:800;font-variant-numeric:tabular-nums;line-height:1.15}
.hero .cd{color:var(--mut);font-size:.78rem;font-variant-numeric:tabular-nums;white-space:nowrap;line-height:1.3}
.hero.one{padding:6px 10px}
.nav .ib{width:44px;height:44px;flex:none;font-size:1.2rem;padding:0}
.day small{display:block;font-size:.7rem;color:var(--mut);line-height:1.4;font-weight:600}
.mbar{position:sticky;top:env(safe-area-inset-top,0px);z-index:6;background:var(--bg);padding:2px 0 6px}
.nav{display:flex;align-items:center;gap:8px;margin-bottom:8px}
.nav .day{flex:1;text-align:center;background:var(--card);border:1px solid var(--bd);border-radius:12px;padding:6px 4px;cursor:pointer}
.day b{display:block;font-size:.98rem}
.list{background:var(--card);border:1px solid var(--bd);border-radius:16px;overflow:hidden}
.row{display:flex;justify-content:space-between;align-items:center;padding:13px 16px;border-bottom:1px solid var(--bd);font-size:1.1rem}
.row:last-child{border:0}.row .t{font-weight:800;font-variant-numeric:tabular-nums}
.row.minor{font-size:.95rem;color:var(--mut);padding:9px 16px;font-weight:600}
.row.next{background:rgba(90,242,180,.22);border-inline-start:5px solid var(--ok);color:var(--ok)}
.row.past{opacity:.7}
.warn{margin-top:10px;background:rgba(245,158,11,.14);border:1px solid var(--warn);color:var(--warn);border-radius:12px;padding:8px 12px;font-size:.8rem;display:none}
.mbar{display:flex;gap:8px;margin-bottom:8px}.mbar select{flex:1;background:var(--card);border:1px solid var(--bd);border-radius:10px;padding:9px}
.tw{overflow-x:clip;border:1px solid var(--bd);border-radius:12px;background:var(--card)}
table{width:100%;border-collapse:collapse;font-size:clamp(.62rem,2.9vw,.82rem);text-align:center;font-variant-numeric:tabular-nums}
th,td{padding:7px 2px;white-space:nowrap}th{background:var(--card2);color:var(--gold);position:sticky;top:var(--mh,48px);z-index:3;font-weight:800;border-bottom:1px solid var(--bd)}
tr.tdy td{background:rgba(52,211,153,.18);font-weight:800}tbody tr{border-top:1px solid var(--bd);cursor:pointer}
td.d{text-align:start;padding-inline-start:6px;color:var(--mut)}td.d small{display:none}
.sheet{position:fixed;inset:0;background:rgba(0,0,0,.55);display:none;align-items:flex-end;z-index:10}
.sheet.show{display:flex}.sheet .p{background:var(--bg);width:100%;max-width:560px;margin:0 auto;border-radius:18px 18px 0 0;padding:16px;max-height:85dvh;overflow:auto}
.opt{display:flex;justify-content:space-between;align-items:center;padding:12px 0;border-bottom:1px solid var(--bd)}
.opt select{background:var(--card);border:1px solid var(--bd);border-radius:8px;padding:6px}
.opt input[type=checkbox]{width:22px;height:22px;accent-color:var(--ok)}
footer{margin-top:16px;text-align:center;color:var(--mut);font-size:.85rem;font-weight:600}
.eb{width:100%;margin-top:10px;padding:11px;background:var(--card2);border:1px solid var(--gold);border-radius:12px;color:var(--gold);font-weight:800;cursor:pointer}
.emsg{color:var(--warn);min-height:1.2em;font-size:.85rem;margin:6px 0}.btns{display:flex;gap:8px;margin-bottom:8px}.btns button,.pb{flex:1;padding:11px;border-radius:10px;border:1px solid var(--bd);background:var(--card);color:var(--tx);font-weight:700;cursor:pointer}.btns .pri{background:var(--gold);color:#111;border:0}
.about h3{color:var(--gold);margin:12px 0 4px;font-size:1rem}.about p,.about li{line-height:1.8;font-size:.92rem}.about ul{padding-inline-start:18px}.note{color:var(--mut);font-size:.8rem;margin:6px 0}
.hid{display:none}
</style>
</head>
<body>
<div class="app">
<header>
 <h1>مواقيت الصلاة<small>لمركز أرمنت الوابورات</small></h1>
 <div class="hb"><button class="ib on" id="tDay" aria-label="اليوم" title="اليوم">🕌</button><button class="ib" id="tMonth" aria-label="جدول الشهر" title="جدول الشهر">📅</button><button class="ib" id="bAbout" aria-label="حول" title="حول">ℹ</button><button class="ib" id="bSet" aria-label="الإعدادات" title="الإعدادات">⚙</button></div>
</header>
<section id="vDay">
 <div class="stk">
 <div class="hero" id="hero"></div>
 <div class="nav">
  <button class="ib" id="bPrev" aria-label="اليوم السابق">›</button>
  <div class="day" id="dayBox"></div>
  <button class="ib" id="bNext" aria-label="اليوم التالي">‹</button>
  <button class="ib" id="bEdit" aria-label="تعديل توقيت اليوم" title="تعديل توقيت اليوم">✏️</button>
 </div>
 </div>
 <div class="list" id="list"></div>
 <input type="date" id="dp" class="hid">
</section>
<section id="vMonth" class="hid">
 <div class="mbar"><select id="mSel"></select><button class="ib" id="bToday2" style="padding:0 12px">اليوم</button></div>
 <div class="tw"><table><thead id="th"></thead><tbody id="tb"></tbody></table></div>
</section>
<footer>تطوير ناجح رسلان ٢٠٢٦ م</footer>
</div>
<div class="sheet" id="sheet"><div class="p">
 <h2 style="color:var(--gold);margin-bottom:6px">الخيارات</h2>
 <div class="opt"><span>نظام الوقت</span><select id="oH"><option value="12">12 ساعة</option><option value="24">24 ساعة</option></select></div>
 <div class="opt"><span>الأرقام</span><select id="oD"><option value="ar">عربية ١٢٣</option><option value="la">إنجليزية 123</option></select></div>
 <div class="opt"><span>المظهر</span><select id="oT"><option value="auto">تلقائي</option><option value="dark">داكن</option><option value="light">فاتح</option></select></div>
 <div class="opt"><span>إظهار الإمساك</span><input type="checkbox" id="oI"></div>
 <div class="opt"><span>إظهار الغروب</span><input type="checkbox" id="oG"></div>
 <div class="opt"><span>إظهار الشروق</span><input type="checkbox" id="oS"></div>
 <div class="opt"><span>التاريخ القبطي</span><input type="checkbox" id="oC"></div>
 <div class="opt"><span>التاريخ الهجري</span><input type="checkbox" id="oHj"></div>
 <div class="opt" style="border:0"><span>حجم الخط</span><select id="oF"><option value="1">عادي</option><option value="1.12">كبير</option><option value="1.25">كبير جدًا</option></select></div>
 <button class="ib" id="bClose" style="width:100%;margin-top:8px;background:var(--gold);color:#111;border:0;font-weight:800">تم</button>
</div></div>
<div class="sheet" id="sEdit"><div class="p">
 <h2 style="color:var(--gold)">تعديل توقيت اليوم</h2>
 <div id="eDate" style="color:var(--mut);margin-bottom:4px"></div>
 <div id="eFields"></div>
 <div class="emsg" id="eMsg"></div>
 <div class="btns"><button class="pri" id="eSave">حفظ</button><button id="eReset">إعادة الأصلي</button></div>
 <button class="pb" id="eExport" style="width:100%">⬇ تصدير نسخة محدّثة من الملف</button>
 <p class="note">التعديل يُحفظ على هذا الجهاز دائمًا. ولتثبيته داخل الملف نفسه اضغط «تصدير» ثم استبدل الملف القديم بالجديد.</p>
 <button class="pb" id="eClose" style="width:100%;margin-top:6px">إغلاق</button>
</div></div>
<div class="sheet" id="sAbout"><div class="p about">
 <h2 style="color:var(--gold)">مواقيت الصلاة – لمركز أرمنت الوابورات</h2>
 <p>الإصدار 2.5</p>
 <p>تطوير: <b>ناجح رسلان</b></p>
 <h3>كيف تُحسب التوقيتات؟</h3>
 <ul>
  <li>الأوقات منقولة كما هي من الجداول الشهرية المعتمدة لمركز أرمنت الوابورات، يومًا بيوم، ولا يعيد التطبيق حسابها فلكيًا. وطريقة الحساب التي أعدّ بها المركز جداوله غير مذكورة في الجدول نفسه.</li>
  <li>الجدول يبيّن الإمساك والفجر والشروق والظهر والعصر والغروب والمغرب والعشاء، مع التاريخ القبطي المقابل لكل يوم.</li>
  <li>الجداول بالتوقيت الصيفي من 1 مايو إلى 31 أكتوبر، وبالتوقيت الشتوي في بقية السنة.</li>
  <li>الصلاة القادمة والوقت المتبقي محسوبان من ساعة جهازك، وبعد العشاء يُعرض فجر الغد.</li>
  <li>يوم 29 فبراير يعرض توقيت 28 فبراير لأنه غير موجود في الجدول.</li>
  <li>التاريخ الهجري يُحسب من المتصفح (تقويم أم القرى) وقد يختلف يومًا عن رؤية دار الإفتاء.</li>
  <li>ما تعدّله يدويًا من أوقات يبقى محفوظًا على جهازك، ويمكن تصديره في نسخة جديدة من الملف.</li>
 </ul>
 <button class="pb" id="aClose" style="width:100%;margin-top:10px">إغلاق</button>
</div></div>
<script id="edjson" type="application/json">{"rev":0,"e":{}}</script>
<script>
const VER="2.6";
const DATA={"d":{"1":[[0,23,283,313,401,729,897,1027,1035,1114],[0,24,283,313,401,729,897,1027,1035,1114],[0,25,283,313,402,729,898,1028,1036,1115],[0,26,283,313,402,729,898,1029,1037,1116],[0,27,284,314,403,729,899,1030,1038,1117],[0,28,285,315,403,730,900,1031,1039,1118],[0,29,285,315,403,730,900,1031,1039,1118],[0,30,285,315,403,731,901,1032,1040,1119],[1,1,285,315,403,731,902,1033,1041,1120],[1,2,286,316,403,732,903,1034,1042,1121],[1,3,286,316,403,733,904,1034,1043,1121],[1,4,287,317,403,733,905,1035,1044,1122],[1,5,287,317,403,733,906,1036,1045,1123],[1,6,287,317,403,733,906,1036,1045,1123],[1,7,287,317,403,734,907,1037,1046,1124],[1,8,287,317,403,734,908,1038,1047,1125],[1,9,287,317,403,735,909,1039,1048,1126],[1,10,287,317,402,735,910,1040,1049,1127],[1,11,287,317,402,735,910,1040,1049,1127],[1,12,287,317,402,736,911,1041,1050,1128],[1,13,287,317,402,736,912,1042,1051,1128],[1,14,287,317,402,736,913,1043,1052,1129],[1,15,287,317,401,736,913,1043,1052,1129],[1,16,287,317,401,736,914,1044,1053,1130],[1,17,287,317,401,736,915,1045,1054,1131],[1,18,287,317,401,736,915,1046,1055,1132],[1,19,286,316,401,736,915,1046,1055,1132],[1,20,286,316,400,736,916,1047,1056,1133],[1,21,286,316,400,736,917,1048,1057,1134],[1,22,285,315,399,736,917,1048,1057,1134],[1,23,285,315,399,735,918,1049,1058,1135]],"2":[[1,24,284,314,398,735,918,1049,1058,1135],[1,25,284,314,398,735,918,1050,1059,1136],[1,26,284,313,398,735,919,1051,1060,1137],[1,27,283,313,397,735,919,1051,1060,1137],[1,28,283,313,397,735,920,1052,1061,1139],[1,29,282,312,396,735,920,1053,1062,1139],[1,30,282,312,396,735,920,1054,1063,1140],[2,1,281,311,395,735,921,1054,1063,1140],[2,2,280,310,395,735,922,1055,1064,1140],[2,3,279,309,394,735,922,1055,1064,1140],[2,4,278,308,393,735,922,1056,1065,1141],[2,5,278,308,392,734,923,1057,1066,1142],[2,6,278,308,392,734,924,1058,1067,1143],[2,7,278,308,391,734,924,1059,1068,1144],[2,8,276,306,390,734,925,1059,1068,1144],[2,9,276,306,389,734,925,1060,1069,1145],[2,10,275,305,389,733,925,1060,1069,1145],[2,11,275,305,388,733,925,1061,1070,1146],[2,12,273,303,388,733,925,1061,1070,1146],[2,13,272,302,387,733,926,1061,1070,1146],[2,14,272,302,386,733,926,1062,1071,1147],[2,15,271,301,385,733,927,1063,1072,1148],[2,16,270,300,384,733,927,1063,1072,1148],[2,17,270,300,383,732,928,1064,1073,1149],[2,18,268,298,382,732,928,1064,1073,1149],[2,19,268,298,381,732,928,1065,1074,1150],[2,20,266,296,379,732,928,1065,1074,1150],[2,21,266,296,378,732,928,1066,1075,1150]],"3":[[2,22,265,295,378,732,929,1067,1076,1151],[2,23,264,294,376,731,929,1067,1076,1151],[2,24,263,293,376,731,929,1068,1077,1152],[2,25,262,292,374,731,929,1068,1077,1152],[2,26,261,291,373,731,930,1069,1078,1153],[2,27,260,290,372,730,930,1069,1078,1153],[2,28,259,289,371,730,930,1069,1079,1154],[2,29,259,289,371,730,931,1070,1080,1155],[2,30,257,287,370,729,931,1070,1080,1155],[3,1,257,287,369,728,931,1071,1081,1155],[3,2,255,285,367,728,931,1071,1081,1155],[3,3,254,284,366,728,931,1071,1081,1155],[3,4,252,282,365,728,931,1071,1081,1155],[3,5,251,281,364,727,931,1071,1082,1156],[3,6,250,280,363,727,931,1072,1083,1157],[3,7,249,279,362,727,931,1073,1083,1157],[3,8,247,277,361,726,931,1073,1083,1157],[3,9,246,276,360,725,932,1074,1084,1158],[3,10,245,275,359,725,932,1074,1084,1158],[3,11,244,274,358,725,932,1075,1085,1159],[3,12,242,272,356,724,932,1075,1085,1159],[3,13,242,272,355,724,932,1076,1086,1160],[3,14,240,270,354,724,932,1076,1086,1160],[3,15,239,269,353,723,932,1077,1087,1161],[3,16,239,269,352,723,932,1077,1088,1162],[3,17,237,267,350,723,932,1077,1088,1162],[3,18,237,267,349,723,932,1078,1089,1163],[3,19,236,266,348,722,932,1079,1090,1164],[3,20,234,264,346,722,932,1079,1090,1164],[3,21,233,263,345,721,931,1079,1090,1164],[3,22,231,261,344,720,931,1079,1090,1164]],"4":[[3,23,230,260,344,720,931,1080,1091,1165],[3,24,229,259,343,720,931,1080,1091,1165],[3,25,227,257,341,719,931,1080,1091,1165],[3,26,226,256,341,719,931,1081,1092,1166],[3,27,224,254,340,719,931,1081,1092,1166],[3,28,223,253,338,718,930,1081,1092,1166],[3,29,222,252,337,718,930,1082,1093,1168],[3,30,220,250,336,718,930,1083,1093,1168],[4,1,220,250,336,718,930,1083,1094,1169],[4,2,218,248,334,717,930,1083,1094,1169],[4,3,217,247,333,717,930,1084,1095,1170],[4,4,216,246,332,716,930,1084,1095,1170],[4,5,214,244,331,716,930,1084,1095,1170],[4,6,213,243,330,715,930,1085,1096,1171],[4,7,211,241,329,715,930,1085,1096,1171],[4,8,211,241,328,715,930,1086,1097,1172],[4,9,210,240,328,715,930,1087,1098,1174],[4,10,209,239,326,714,930,1087,1098,1174],[4,11,208,238,325,714,930,1088,1099,1175],[4,12,207,237,325,714,930,1089,1100,1176],[4,13,205,235,323,714,930,1089,1100,1176],[4,14,205,235,322,714,930,1090,1101,1178],[4,15,203,233,322,713,929,1090,1101,1178],[4,16,201,231,320,712,928,1090,1101,1178],[4,17,200,230,320,712,928,1091,1102,1179],[4,18,199,229,319,712,928,1091,1102,1179],[4,19,198,228,318,712,928,1092,1103,1181],[4,20,196,226,317,712,928,1092,1103,1181],[4,21,195,225,316,712,928,1093,1104,1182],[4,22,194,224,315,712,927,1093,1104,1182]],"5":[[4,23,253,283,375,772,987,1154,1165,1243],[4,24,252,282,374,772,987,1154,1165,1243],[4,25,251,281,373,772,987,1155,1166,1245],[4,26,250,280,373,772,986,1155,1166,1245],[4,27,248,278,371,772,985,1155,1166,1245],[4,28,248,278,371,772,985,1155,1167,1246],[4,29,247,277,370,771,985,1155,1167,1246],[4,30,246,276,370,771,985,1156,1168,1248],[5,1,245,275,368,771,985,1156,1168,1248],[5,2,244,274,368,771,985,1157,1169,1250],[5,3,244,274,368,771,985,1158,1170,1251],[5,4,243,273,367,771,985,1158,1170,1252],[5,5,242,272,367,771,985,1159,1171,1253],[5,6,241,271,366,771,985,1159,1171,1254],[5,7,239,269,365,771,984,1159,1171,1254],[5,8,239,269,365,771,984,1160,1172,1255],[5,9,238,268,364,771,984,1160,1172,1255],[5,10,237,267,364,771,983,1160,1172,1256],[5,11,237,267,363,771,983,1161,1173,1257],[5,12,236,266,363,771,982,1161,1173,1257],[5,13,235,265,362,771,982,1161,1173,1257],[5,14,235,265,362,771,982,1162,1174,1258],[5,15,234,264,362,772,981,1162,1174,1259],[5,16,233,263,361,772,981,1162,1174,1259],[5,17,232,262,361,772,981,1163,1175,1260],[5,18,231,261,361,772,981,1163,1175,1260],[5,19,231,261,361,772,981,1164,1176,1261],[5,20,230,260,360,772,981,1164,1176,1262],[5,21,230,260,360,772,981,1165,1177,1263],[5,22,230,260,360,772,981,1166,1178,1264],[5,23,229,259,359,772,981,1166,1178,1265]],"6":[[5,24,229,259,359,772,981,1167,1179,1265],[5,25,228,258,359,772,981,1167,1179,1265],[5,26,228,258,359,772,982,1167,1179,1265],[5,27,228,258,359,772,982,1167,1179,1265],[5,28,228,258,359,772,982,1168,1180,1266],[5,29,228,258,359,772,982,1168,1180,1267],[5,30,228,258,359,773,983,1169,1181,1268],[6,1,228,258,358,773,983,1169,1181,1268],[6,2,228,258,358,773,983,1170,1182,1269],[6,3,228,258,358,773,983,1170,1182,1269],[6,4,228,258,358,773,983,1170,1182,1269],[6,5,228,258,358,774,983,1171,1183,1270],[6,6,228,258,358,774,983,1171,1183,1270],[6,7,229,259,358,774,984,1172,1184,1271],[6,8,229,259,358,774,984,1172,1184,1271],[6,9,229,259,358,774,984,1172,1184,1272],[6,10,230,260,359,775,984,1173,1185,1273],[6,11,230,260,359,775,984,1173,1185,1273],[6,12,230,260,359,775,984,1173,1185,1273],[6,13,230,260,359,775,984,1173,1185,1273],[6,14,230,260,359,775,984,1173,1185,1273],[6,15,231,261,360,776,985,1174,1186,1274],[6,16,231,261,360,776,985,1174,1186,1274],[6,17,231,261,360,776,985,1174,1186,1274],[6,18,231,261,360,776,985,1174,1186,1274],[6,19,231,261,360,776,986,1174,1186,1274],[6,20,233,263,361,777,987,1175,1187,1275],[6,21,233,263,361,777,987,1175,1187,1275],[6,22,233,263,361,777,987,1175,1187,1275],[6,23,233,263,362,777,987,1175,1187,1275]],"7":[[6,24,233,263,362,778,987,1175,1187,1275],[6,25,234,264,363,778,988,1175,1187,1275],[6,26,235,265,363,778,988,1175,1187,1275],[6,27,236,266,364,778,988,1175,1187,1275],[6,28,236,266,364,778,988,1175,1187,1274],[6,29,236,266,364,778,989,1175,1187,1274],[6,30,237,267,364,778,989,1175,1187,1274],[7,1,238,268,364,780,989,1175,1187,1274],[7,2,239,269,365,780,989,1175,1187,1274],[7,3,240,270,365,780,989,1175,1187,1274],[7,4,240,270,365,780,989,1174,1186,1273],[7,5,240,270,366,780,989,1174,1186,1273],[7,6,240,270,366,780,989,1174,1186,1273],[7,7,241,271,367,781,990,1174,1186,1273],[7,8,242,272,368,781,990,1174,1186,1273],[7,9,243,273,368,781,991,1174,1186,1272],[7,10,244,274,369,781,991,1174,1186,1272],[7,11,244,274,369,781,991,1173,1185,1271],[7,12,245,275,370,781,991,1173,1185,1271],[7,13,245,275,370,781,991,1172,1184,1270],[7,14,246,276,371,781,991,1172,1184,1270],[7,15,247,277,371,781,992,1172,1184,1270],[7,16,248,278,372,781,992,1172,1184,1270],[7,17,248,278,372,781,993,1171,1183,1269],[7,18,249,279,373,781,993,1171,1183,1268],[7,19,250,280,374,781,994,1171,1183,1268],[7,20,251,281,374,781,994,1171,1183,1268],[7,21,252,282,375,781,995,1171,1183,1268],[7,22,252,282,375,781,995,1170,1182,1267],[7,23,253,283,376,781,995,1170,1182,1267],[7,24,253,283,377,781,995,1169,1181,1267]],"8":[[7,25,254,284,377,781,996,1169,1181,1265],[7,26,255,285,378,781,996,1169,1181,1265],[7,27,256,286,378,781,996,1168,1180,1263],[7,28,257,287,378,781,996,1167,1179,1262],[7,29,258,288,379,781,996,1167,1179,1262],[7,30,258,288,380,781,996,1166,1178,1261],[8,1,260,290,380,780,996,1166,1178,1260],[8,2,261,291,381,780,996,1165,1177,1259],[8,3,262,292,382,780,996,1165,1177,1259],[8,4,263,293,382,780,996,1165,1176,1258],[8,5,264,294,383,780,996,1164,1175,1257],[8,6,264,294,383,780,996,1163,1174,1256],[8,7,264,295,384,780,996,1162,1173,1254],[8,8,265,296,384,780,995,1161,1171,1253],[8,9,266,296,384,780,995,1160,1171,1252],[8,10,266,298,385,780,995,1159,1170,1251],[8,11,268,298,385,780,995,1159,1170,1251],[8,12,269,299,385,780,995,1158,1169,1249],[8,13,270,300,386,780,995,1158,1169,1249],[8,14,271,301,386,779,995,1157,1168,1248],[8,15,272,302,387,779,994,1156,1167,1247],[8,16,272,302,388,779,994,1155,1166,1246],[8,17,273,303,389,779,994,1154,1165,1244],[8,18,274,304,389,778,993,1153,1164,1243],[8,19,274,304,389,778,993,1152,1163,1242],[8,20,275,305,390,778,993,1151,1162,1241],[8,21,275,305,390,777,992,1150,1161,1240],[8,22,276,306,390,777,992,1149,1160,1238],[8,23,277,307,391,777,992,1148,1159,1237],[8,24,278,308,391,777,992,1147,1158,1236],[8,25,278,308,391,776,991,1145,1156,1234]],"9":[[8,26,278,308,392,776,990,1144,1155,1233],[8,27,278,308,392,776,989,1143,1154,1231],[8,28,279,309,393,776,989,1142,1153,1230],[8,29,280,310,393,776,988,1141,1152,1229],[8,30,281,311,394,776,987,1140,1151,1228],[9,1,282,312,394,775,987,1139,1150,1227],[9,2,283,313,395,775,987,1138,1149,1225],[9,3,284,314,395,775,986,1137,1148,1224],[9,4,284,314,396,775,986,1136,1147,1223],[9,5,285,315,397,774,985,1136,1146,1222],[10,1,286,316,397,774,985,1134,1145,1221],[10,2,287,317,397,774,985,1134,1145,1220],[10,3,289,319,397,774,985,1133,1144,1219],[10,4,289,319,397,773,983,1131,1142,1217],[10,5,289,319,398,773,983,1130,1141,1216],[10,6,290,320,398,773,982,1129,1140,1215],[10,7,290,320,399,772,981,1128,1139,1215],[10,8,290,320,399,772,980,1127,1137,1212],[10,9,290,320,399,772,980,1126,1136,1211],[10,10,291,321,400,772,980,1125,1135,1210],[10,11,291,321,400,771,978,1123,1133,1208],[10,12,291,321,400,771,978,1122,1132,1206],[10,13,291,321,401,771,977,1121,1131,1205],[10,14,291,321,401,770,976,1120,1130,1204],[10,15,292,322,402,770,976,1119,1129,1203],[10,16,292,322,402,770,976,1118,1128,1202],[10,17,292,322,403,770,975,1117,1127,1201],[10,18,293,323,403,769,976,1116,1126,1200],[10,19,293,323,403,769,973,1115,1125,1199],[10,20,293,323,404,769,972,1114,1124,1198]],"10":[[10,21,294,324,404,769,971,1113,1123,1197],[10,22,294,324,404,768,971,1112,1122,1196],[10,23,295,325,405,768,970,1111,1121,1195],[10,24,296,326,405,768,970,1110,1120,1194],[10,25,296,326,406,767,969,1109,1119,1193],[10,26,296,326,407,767,968,1108,1118,1192],[10,27,297,327,408,767,968,1107,1117,1191],[10,28,298,328,408,767,967,1106,1116,1190],[10,29,298,328,408,767,966,1105,1115,1189],[10,30,300,330,409,767,966,1105,1115,1189],[11,1,301,331,409,767,965,1104,1114,1188],[11,2,301,331,409,767,965,1103,1113,1187],[11,3,301,331,410,766,964,1102,1112,1186],[11,4,302,332,411,766,963,1101,1111,1185],[11,5,303,333,412,766,963,1100,1110,1184],[11,6,303,333,412,766,962,1099,1109,1183],[11,7,303,333,414,766,961,1098,1108,1183],[11,8,303,333,414,766,961,1097,1107,1182],[11,9,304,334,415,766,960,1096,1106,1181],[11,10,304,334,415,766,960,1095,1105,1180],[11,11,305,335,416,766,959,1094,1104,1179],[11,12,306,336,416,766,959,1094,1104,1179],[11,13,307,337,417,766,958,1093,1103,1178],[11,14,307,337,417,766,957,1092,1102,1177],[11,15,308,338,418,766,956,1091,1101,1176],[11,16,308,338,418,766,956,1090,1100,1175],[11,17,308,338,419,766,955,1090,1099,1174],[11,18,310,340,420,766,955,1090,1099,1174],[11,19,310,340,420,766,954,1089,1098,1173],[11,20,311,341,421,766,954,1088,1097,1172],[11,21,311,341,422,766,953,1087,1096,1171]],"11":[[11,22,251,281,363,706,892,1026,1035,1110],[11,23,252,282,363,706,892,1026,1035,1110],[11,24,252,282,364,706,892,1025,1034,1109],[11,25,252,282,364,706,891,1024,1033,1108],[11,26,253,283,365,706,890,1023,1032,1107],[11,27,254,284,365,706,890,1023,1032,1107],[11,28,254,284,365,706,889,1022,1031,1106],[11,29,255,285,366,707,889,1022,1031,1106],[11,30,255,285,367,707,889,1021,1030,1105],[12,1,256,286,368,708,889,1021,1030,1105],[12,2,258,288,369,708,889,1021,1030,1105],[12,3,258,288,370,708,888,1020,1029,1104],[12,4,259,289,371,709,888,1020,1029,1104],[12,5,259,289,371,709,887,1019,1028,1103],[12,6,260,290,372,709,887,1019,1028,1103],[12,7,260,290,373,709,887,1018,1027,1102],[12,8,261,291,374,709,887,1018,1027,1102],[12,9,262,292,375,710,887,1018,1027,1102],[12,10,262,292,375,711,887,1018,1027,1102],[12,11,263,292,376,711,887,1018,1027,1102],[12,12,263,293,377,711,886,1017,1026,1102],[12,13,264,294,378,711,886,1017,1026,1102],[12,14,264,294,378,712,886,1017,1026,1102],[12,15,264,294,378,712,886,1016,1025,1101],[12,16,265,295,379,712,886,1016,1025,1101],[12,17,266,296,380,713,886,1016,1025,1101],[12,18,267,297,381,713,886,1016,1025,1101],[12,19,267,297,382,713,886,1016,1025,1101],[12,20,268,298,382,714,886,1016,1025,1101],[12,21,268,298,383,714,886,1016,1025,1102]],"12":[[12,22,269,299,383,714,886,1016,1025,1102],[12,23,269,299,384,715,886,1016,1025,1102],[12,24,270,300,385,715,886,1016,1025,1102],[12,25,270,300,386,716,886,1016,1025,1102],[12,26,271,301,386,716,886,1016,1025,1102],[12,27,272,302,387,717,886,1016,1025,1102],[12,28,272,302,388,717,887,1017,1025,1102],[12,29,272,302,389,717,887,1017,1025,1102],[12,30,273,303,390,718,887,1017,1025,1102],[0,1,274,304,391,719,888,1018,1026,1104],[0,2,274,304,391,719,888,1018,1026,1104],[0,3,274,304,391,719,888,1018,1026,1104],[0,4,275,305,392,720,888,1018,1026,1104],[0,5,276,306,393,721,889,1019,1027,1105],[0,6,276,306,393,721,889,1019,1027,1105],[0,7,277,307,394,721,889,1019,1027,1105],[0,8,278,308,395,722,890,1020,1028,1106],[0,9,278,308,395,723,890,1020,1028,1106],[0,10,278,308,395,723,890,1020,1028,1106],[0,11,278,308,396,723,891,1020,1028,1107],[0,12,279,309,396,724,891,1021,1029,1108],[0,13,279,309,396,724,892,1021,1029,1108],[0,14,280,310,397,725,892,1022,1030,1109],[0,15,280,310,397,725,892,1022,1030,1109],[0,16,281,311,399,725,893,1023,1031,1110],[0,17,281,311,399,725,893,1023,1031,1110],[0,18,282,312,400,726,894,1024,1032,1111],[0,19,282,312,400,726,894,1024,1032,1111],[0,20,282,312,400,727,895,1025,1033,1112],[0,21,283,313,400,728,896,1026,1034,1113],[0,22,283,313,400,728,896,1026,1034,1113]]},"n":["كيهك","طوبة","أمشير","برمهات","برمودة","بشنس","بؤونة","أبيب","مسرى","نسيء","توت","بابة","هاتور"]};
const PN=['الإمساك','الفجر','الشروق','الظهر','العصر','الغروب','المغرب','العشاء'];
const GM=['يناير','فبراير','مارس','أبريل','مايو','يونيو','يوليو','أغسطس','سبتمبر','أكتوبر','نوفمبر','ديسمبر'];
const WD=['الأحد','الاثنين','الثلاثاء','الأربعاء','الخميس','الجمعة','السبت'];
const $=id=>document.getElementById(id);
const DEF={h:'12',dg:'ar',th:'auto',im:true,gh:false,sh:true,co:true,hj:true,fs:'1'};
let S=Object.assign({},DEF);
try{Object.assign(S,JSON.parse(localStorage.getItem('armant_s')||'{}'))}catch(e){}
function save(){try{localStorage.setItem('armant_s',JSON.stringify(S))}catch(e){}}
const AR='٠١٢٣٤٥٦٧٨٩';
const num=s=>{s=String(s).replace(/[٠-٩]/g,c=>AR.indexOf(c));return S.dg==='ar'?s.replace(/\d/g,c=>AR[c]):s};
function fmt(m){let h=Math.floor(m/60)%24,mi=m%60;if(S.h==='12'){h=h%12||12;return num(h+':'+String(mi).padStart(2,'0'))}return num(String(h).padStart(2,'0')+':'+String(mi).padStart(2,'0'))}
function rowAt(mo,d){const rows=DATA.d[mo],k=Math.min(d,rows.length),r=rows[k-1],e=E[mo+'-'+k];return e?[r[0],r[1]].concat(e):r}
function rowOf(d){return rowAt(d.getMonth()+1,d.getDate())}
function sameDay(a,b){return a.getFullYear()==b.getFullYear()&&a.getMonth()==b.getMonth()&&a.getDate()==b.getDate()}
function visible(){const v=[];[0,1,2,3,4,5,6,7].forEach(i=>{if(i==0&&!S.im)return;if(i==5&&!S.gh)return;if(i==2&&!S.sh)return;v.push(i)});return v}
let cur=new Date(),follow=true;
function nowMin(){const n=new Date();return n.getHours()*60+n.getMinutes()+n.getSeconds()/60}
function hijri(d){try{return num(new Intl.DateTimeFormat('ar-SA-u-ca-islamic-umalqura',{day:'numeric',month:'long',year:'numeric'}).format(d))}catch(e){return ''}}
function renderDay(){
 const r=rowOf(cur),t=r.slice(2),today=sameDay(cur,new Date()),nm=nowMin();
 let nxt=-1;
 if(today){for(const i of [1,2,3,4,6,7]){if(t[i]>nm){nxt=i;break}}}
 const ex=[];if(S.co)ex.push(DATA.n[r[0]]+' '+num(r[1])+' قبطي');if(S.hj)ex.push(hijri(cur));
 if(cur.getMonth()>=4&&cur.getMonth()<=9)ex.push('☀ توقيت صيفي');
 if(E[(cur.getMonth()+1)+'-'+Math.min(cur.getDate(),DATA.d[cur.getMonth()+1].length)])ex.push('✎ معدّل');
 $('dayBox').innerHTML='<b>'+WD[cur.getDay()]+' '+num(cur.getDate())+' '+GM[cur.getMonth()]+' '+num(cur.getFullYear())+'</b>'+(ex.length?'<small>'+ex.join(' · ')+'</small>':'');
 $('list').innerHTML=visible().map(i=>{const minor=(i==0||i==5||i==2);
  return '<div class="row'+(minor?' minor':'')+(i==nxt?' next':'')+(today&&t[i]<=nm&&nxt!=i?' past':'')+'"><span>'+PN[i]+'</span><span class="t">'+fmt(t[i])+'</span></div>'}).join('');
 tick();
}
function tick(){
 const today=sameDay(cur,new Date()),hero=$('hero');
 if(!today){hero.className='hero one';hero.innerHTML='<div class="r"><div class="lb">أنت تتصفح يومًا آخر</div></div><button class="ib" id="bT" style="padding:0 16px;height:36px;color:var(--gold)">العودة إلى اليوم</button>';$('bT').onclick=goToday;return}
 hero.className='hero';
 const n=new Date(),nm=nowMin(),t=rowOf(n).slice(2);let idx=-1,tm=0,tom=false;
 for(const i of [1,2,3,4,6,7]){if(t[i]>nm){idx=i;tm=t[i];break}}
 if(idx<0){const tr=new Date(n.getFullYear(),n.getMonth(),n.getDate()+1);idx=1;tm=rowOf(tr).slice(2)[1]+1440;tom=true}
 let s=Math.max(0,Math.round((tm-nm)*60)),h=Math.floor(s/3600),m=Math.floor(s%3600/60),sec=s%60;
 hero.innerHTML='<div class="r"><div class="lb">الصلاة القادمة'+(tom?' (غدًا)':'')+'</div><div class="nx">'+PN[idx]+'</div></div><div class="l"><div class="tm">'+fmt(tm)+'</div><div class="cd">متبقي '+num(String(h).padStart(2,'0')+':'+String(m).padStart(2,'0')+':'+String(sec).padStart(2,'0'))+'</div></div>';
}
function renderMonth(){
 document.documentElement.style.setProperty('--mh',($('mSel').parentNode.offsetHeight||48)+'px');
 const mo=+$('mSel').value,rows=DATA.d[mo],v=visible(),td=new Date();
 $('th').innerHTML='<tr><th>اليوم</th>'+v.map(i=>'<th>'+PN[i]+'</th>').join('')+'</tr>';
 $('tb').innerHTML=rows.map((r,k)=>{const isT=td.getMonth()+1==mo&&td.getDate()==k+1;
  const r2=rowAt(mo,k+1);return '<tr data-d="'+(k+1)+'"'+(isT?' class="tdy"':'')+'><td class="d">'+num(k+1)+(E[mo+'-'+(k+1)]?' ✎':'')+(S.co?' <small>('+num(r[1])+' '+DATA.n[r[0]]+')</small>':'')+'</td>'+v.map(i=>'<td>'+fmt(r2[2+i])+'</td>').join('')+'</tr>'}).join('');
 $('tb').querySelectorAll('tr').forEach(tr=>tr.onclick=()=>{cur=new Date(td.getFullYear(),mo-1,+tr.dataset.d);follow=sameDay(cur,new Date());show('d')});
}
function show(w){$('vDay').classList.toggle('hid',w!=='d');$('vMonth').classList.toggle('hid',w!=='m');$('tDay').classList.toggle('on',w==='d');$('tMonth').classList.toggle('on',w==='m');if(w==='d')renderDay();else renderMonth()}
function goToday(){cur=new Date();follow=true;show('d')}
function shift(n){cur=new Date(cur.getFullYear(),cur.getMonth(),cur.getDate()+n);follow=sameDay(cur,new Date());renderDay()}
function applyS(){document.documentElement.dataset.t=S.th;document.documentElement.style.fontSize=(16*parseFloat(S.fs))+'px';
 $('oH').value=S.h;$('oD').value=S.dg;$('oT').value=S.th;$('oF').value=S.fs;$('oI').checked=S.im;$('oG').checked=S.gh;$('oS').checked=S.sh;$('oC').checked=S.co;$('oHj').checked=S.hj;
 }
function refresh(){applyS();if(!$('vDay').classList.contains('hid'))renderDay();else renderMonth()}
[['oH','h'],['oD','dg'],['oT','th'],['oF','fs']].forEach(([id,k])=>$(id).onchange=e=>{S[k]=e.target.value;save();refresh()});
[['oI','im'],['oG','gh'],['oS','sh'],['oC','co'],['oHj','hj']].forEach(([id,k])=>$(id).onchange=e=>{S[k]=e.target.checked;save();refresh()});
$('bSet').onclick=()=>$('sheet').classList.add('show');$('bClose').onclick=()=>$('sheet').classList.remove('show');
$('sheet').onclick=e=>{if(e.target.id==='sheet')$('sheet').classList.remove('show')};
$('bPrev').onclick=()=>shift(-1);$('bNext').onclick=()=>shift(1);
$('dayBox').onclick=()=>{const p=$('dp');p.classList.remove('hid');p.style.cssText='position:absolute;opacity:0;pointer-events:none';p.value=cur.getFullYear()+'-'+String(cur.getMonth()+1).padStart(2,'0')+'-'+String(cur.getDate()).padStart(2,'0');try{p.showPicker()}catch(e){p.focus();p.click()}};
$('dp').onchange=e=>{const v=e.target.value.split('-');if(v.length==3){cur=new Date(+v[0],+v[1]-1,+v[2]);follow=sameDay(cur,new Date());renderDay()}};
$('tDay').onclick=()=>show('d');$('tMonth').onclick=()=>{$('mSel').value=cur.getMonth()+1;show('m')};
$('mSel').innerHTML=GM.map((g,i)=>'<option value="'+(i+1)+'">'+g+'</option>').join('');
$('mSel').onchange=renderMonth;$('bToday2').onclick=goToday;
let lastDay=new Date().getDate();
setInterval(()=>{const n=new Date();if(n.getDate()!==lastDay){lastDay=n.getDate();if(follow){cur=n;refresh();return}}if(!$('vDay').classList.contains('hid'))tick()},1000);
document.addEventListener('visibilitychange',()=>{if(!document.hidden&&follow){cur=new Date();refresh()}});
let ED={rev:0,e:{}};try{ED=JSON.parse($('edjson').textContent)}catch(x){}
let E=ED.e||{},REV=ED.rev||0;
try{const L=JSON.parse(localStorage.getItem('armant_ed')||'null');if(L&&L.rev>=REV){E=L.e||{};REV=L.rev}}catch(x){}
function saveE(){REV++;try{localStorage.setItem('armant_ed',JSON.stringify({rev:REV,e:E}))}catch(x){}}
const pad=n=>String(n).padStart(2,'0');
function ekey(){const m=cur.getMonth()+1;return m+'-'+Math.min(cur.getDate(),DATA.d[m].length)}
function openEdit(){const t=rowOf(cur).slice(2);$('eDate').textContent=WD[cur.getDay()]+' '+num(cur.getDate())+' '+GM[cur.getMonth()];
 $('eFields').innerHTML=PN.map((n,i)=>'<div class="opt"><span>'+n+'</span><input type="time" id="e'+i+'" value="'+pad(Math.floor(t[i]/60))+':'+pad(t[i]%60)+'"></div>').join('');
 $('eMsg').textContent='';$('sEdit').classList.add('show')}
$('bEdit').onclick=openEdit;
$('eClose').onclick=()=>$('sEdit').classList.remove('show');
$('eSave').onclick=()=>{const v=[];for(let i=0;i<8;i++){const s=$('e'+i).value;if(!/^\d\d:\d\d$/.test(s)){$('eMsg').textContent='أكمل جميع الأوقات';return}v.push(+s.slice(0,2)*60+ +s.slice(3))}
 if(!(v[0]<v[1]&&v[1]<v[2]&&v[2]<v[3]&&v[3]<v[4]&&v[4]<v[5]&&v[5]<=v[6]&&v[6]<v[7])){$('eMsg').textContent='ترتيب الأوقات غير صحيح، راجعها';return}
 const m=cur.getMonth()+1,k=ekey(),o=DATA.d[m][+k.split('-')[1]-1].slice(2);
 if(o.every((x,i)=>x===v[i]))delete E[k];else E[k]=v;
 saveE();$('sEdit').classList.remove('show');refresh()};
$('eReset').onclick=()=>{delete E[ekey()];saveE();$('sEdit').classList.remove('show');refresh()};
$('eExport').onclick=()=>{const c=document.documentElement.cloneNode(true);
 c.removeAttribute('style');c.removeAttribute('data-t');
 c.querySelectorAll('.sheet').forEach(x=>x.classList.remove('show'));
 c.querySelector('#vDay').classList.remove('hid');c.querySelector('#vMonth').classList.add('hid');
 c.querySelector('#tDay').classList.add('on');c.querySelector('#tMonth').classList.remove('on');
 const dp=c.querySelector('#dp');dp.className='hid';dp.removeAttribute('style');
 c.querySelector('#edjson').textContent=JSON.stringify({rev:REV,e:E});
 const b=new Blob(['<!DOCTYPE html>\n'+c.outerHTML],{type:'text/html;charset=utf-8'}),a=document.createElement('a');
 a.href=URL.createObjectURL(b);a.download='index.html';document.body.appendChild(a);a.click();setTimeout(()=>{URL.revokeObjectURL(a.href);a.remove()},1500)};
$('bAbout').onclick=()=>$('sAbout').classList.add('show');$('aClose').onclick=()=>$('sAbout').classList.remove('show');
document.querySelectorAll('.sheet').forEach(s=>s.addEventListener('click',e=>{if(e.target===s)s.classList.remove('show')}));
$('mSel').value=cur.getMonth()+1;
refresh();
if('serviceWorker' in navigator&&/^https?:/.test(location.protocol))navigator.serviceWorker.register('sw.js').catch(()=>{});
</script>
</body>
</html>
​