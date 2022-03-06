```py
from Falcom.ED84.Parser.datatable import *

entries = [
    MapBgmTableData(
        map     = 'a0000', # 0x00000000,
        bgmId   = 0,
    ),
    MapBgmTableData(
        map     = 'a0304', # 0x00000BE0,
        bgmId   = 80,
    ),
    MapBgmTableData(
        map     = 't0000', # 0x00030D40,
        bgmId   = 180,
    ),
    MapBgmTableData(
        map     = 't0010', # 0x00030DA4,
        bgmId   = 180,
    ),
    MapBgmTableData(
        map     = 't0020', # 0x00030E08,
        bgmId   = 180,
    ),
    MapBgmTableData(
        map     = 't0030', # 0x00030E6C,
        bgmId   = 180,
    ),
    MapBgmTableData(
        map     = 't0040', # 0x00030ED0,
        bgmId   = 180,
    ),
    MapBgmTableData(
        map     = 't0050', # 0x00030F34,
        bgmId   = 180,
    ),
    MapBgmTableData(
        map     = 't0060', # 0x00030F98,
        bgmId   = 180,
    ),
    MapBgmTableData(
        map     = 't0070', # 0x00030FFC,
        bgmId   = 180,
    ),
    MapBgmTableData(
        map     = 't0080', # 0x00031060,
        bgmId   = 180,
    ),
    MapBgmTableData(
        map     = 't0090', # 0x000310C4,
        bgmId   = 180,
    ),
    MapBgmTableData(
        map     = 't0100', # 0x00031128,
        bgmId   = 180,
    ),
    MapBgmTableData(
        map     = 't0110', # 0x0003118C,
        bgmId   = 180,
    ),
    MapBgmTableData(
        map     = 't0120', # 0x000311F0,
        bgmId   = 180,
    ),
    MapBgmTableData(
        map     = 't0200', # 0x00031510,
        bgmId   = 150,
    ),
    MapBgmTableData(
        map     = 't0200', # 0x00031511,
        bgmId   = 150,
    ),
    MapBgmTableData(
        map     = 't0210', # 0x00031574,
        bgmId   = 150,
    ),
    MapBgmTableData(
        map     = 't0220', # 0x000315D8,
        bgmId   = 150,
    ),
    MapBgmTableData(
        map     = 't0230', # 0x0003163C,
        bgmId   = 150,
    ),
    MapBgmTableData(
        map     = 't0240', # 0x000316A0,
        bgmId   = 150,
    ),
    MapBgmTableData(
        map     = 't0250', # 0x00031704,
        bgmId   = 150,
    ),
    MapBgmTableData(
        map     = 't0260', # 0x00031768,
        bgmId   = 150,
    ),
    MapBgmTableData(
        map     = 't0270', # 0x000317CC,
        bgmId   = 150,
    ),
    MapBgmTableData(
        map     = 't0280', # 0x00031830,
        bgmId   = 150,
    ),
    MapBgmTableData(
        map     = 't0400', # 0x00031CE0,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 't0410', # 0x00031D44,
        bgmId   = 505,
    ),
    MapBgmTableData(
        map     = 't1000', # 0x00033450,
        bgmId   = 181,
    ),
    MapBgmTableData(
        map     = 't1010', # 0x000334B4,
        bgmId   = 181,
    ),
    MapBgmTableData(
        map     = 't1020', # 0x00033518,
        bgmId   = 181,
    ),
    MapBgmTableData(
        map     = 't1030', # 0x0003357C,
        bgmId   = 181,
    ),
    MapBgmTableData(
        map     = 't1040', # 0x000335E0,
        bgmId   = 181,
    ),
    MapBgmTableData(
        map     = 't1200', # 0x00033C20,
        bgmId   = 181,
    ),
    MapBgmTableData(
        map     = 't1210', # 0x00033C84,
        bgmId   = 181,
    ),
    MapBgmTableData(
        map     = 't1220', # 0x00033CE8,
        bgmId   = 181,
    ),
    MapBgmTableData(
        map     = 't1230', # 0x00033D4C,
        bgmId   = 181,
    ),
    MapBgmTableData(
        map     = 't1240', # 0x00033DB0,
        bgmId   = 181,
    ),
    MapBgmTableData(
        map     = 't1400', # 0x000343F0,
        bgmId   = 181,
    ),
    MapBgmTableData(
        map     = 't1410', # 0x00034454,
        bgmId   = 181,
    ),
    MapBgmTableData(
        map     = 't1420', # 0x000344B8,
        bgmId   = 181,
    ),
    MapBgmTableData(
        map     = 't1430', # 0x0003451C,
        bgmId   = 181,
    ),
    MapBgmTableData(
        map     = 't2000', # 0x00035B60,
        bgmId   = 157,
    ),
    MapBgmTableData(
        map     = 't2010', # 0x00035BC4,
        bgmId   = 157,
    ),
    MapBgmTableData(
        map     = 't2020', # 0x00035C28,
        bgmId   = 157,
    ),
    MapBgmTableData(
        map     = 't2030', # 0x00035C8C,
        bgmId   = 157,
    ),
    MapBgmTableData(
        map     = 't2040', # 0x00035CF0,
        bgmId   = 157,
    ),
    MapBgmTableData(
        map     = 't2050', # 0x00035D54,
        bgmId   = 157,
    ),
    MapBgmTableData(
        map     = 't2060', # 0x00035DB8,
        bgmId   = 157,
    ),
    MapBgmTableData(
        map     = 't2070', # 0x00035E1C,
        bgmId   = 157,
    ),
    MapBgmTableData(
        map     = 't2200', # 0x00036330,
        bgmId   = 515,
    ),
    MapBgmTableData(
        map     = 't3000', # 0x00038270,
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3010', # 0x000382D4,
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3020', # 0x00038338,
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3021', # 0x00038342,
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3030', # 0x0003839C,
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3200', # 0x00038A40,
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3210', # 0x00038AA4,
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3220', # 0x00038B08,
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3230', # 0x00038B6C,
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3240', # 0x00038BD0,
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3400', # 0x00039210,
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3410', # 0x00039274,
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3420', # 0x000392D8,
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3430', # 0x0003933C,
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3510', # 0x0003965C,
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3520', # 0x000396C0,
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3530', # 0x00039724,
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3550', # 0x000397EC,
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3600', # 0x000399E0,
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3610', # 0x00039A44,
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3620', # 0x00039AA8,
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3800', # 0x0003A1B0,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 't4000', # 0x0003A980,
        bgmId   = 182,
    ),
    MapBgmTableData(
        map     = 't4010', # 0x0003A9E4,
        bgmId   = 182,
    ),
    MapBgmTableData(
        map     = 't4020', # 0x0003AA48,
        bgmId   = 182,
    ),
    MapBgmTableData(
        map     = 't4030', # 0x0003AAAC,
        bgmId   = 182,
    ),
    MapBgmTableData(
        map     = 't4040', # 0x0003AB10,
        bgmId   = 182,
    ),
    MapBgmTableData(
        map     = 't4050', # 0x0003AB74,
        bgmId   = 182,
    ),
    MapBgmTableData(
        map     = 't4060', # 0x0003ABD8,
        bgmId   = 160,
    ),
    MapBgmTableData(
        map     = 't4070', # 0x0003AC3C,
        bgmId   = 182,
    ),
    MapBgmTableData(
        map     = 't4080', # 0x0003ACA0,
        bgmId   = 182,
    ),
    MapBgmTableData(
        map     = 't9000', # 0x00046CD0,
        bgmId   = 104,
    ),
    MapBgmTableData(
        map     = 't9200', # 0x000474A0,
        bgmId   = 102,
    ),
    MapBgmTableData(
        map     = 't5000', # 0x0003D090,
        bgmId   = 170,
    ),
    MapBgmTableData(
        map     = 't5010', # 0x0003D0F4,
        bgmId   = 170,
    ),
    MapBgmTableData(
        map     = 't5020', # 0x0003D158,
        bgmId   = 170,
    ),
    MapBgmTableData(
        map     = 't5030', # 0x0003D1BC,
        bgmId   = 170,
    ),
    MapBgmTableData(
        map     = 't5040', # 0x0003D220,
        bgmId   = 170,
    ),
    MapBgmTableData(
        map     = 't5050', # 0x0003D284,
        bgmId   = 170,
    ),
    MapBgmTableData(
        map     = 't5060', # 0x0003D2E8,
        bgmId   = 170,
    ),
    MapBgmTableData(
        map     = 't6000', # 0x0003F7A0,
        bgmId   = 177,
    ),
    MapBgmTableData(
        map     = 't6010', # 0x0003F804,
        bgmId   = 177,
    ),
    MapBgmTableData(
        map     = 't6020', # 0x0003F868,
        bgmId   = 177,
    ),
    MapBgmTableData(
        map     = 't6030', # 0x0003F8CC,
        bgmId   = 177,
    ),
    MapBgmTableData(
        map     = 't6040', # 0x0003F930,
        bgmId   = 177,
    ),
    MapBgmTableData(
        map     = 't7000', # 0x00041EB0,
        bgmId   = 176,
    ),
    MapBgmTableData(
        map     = 't7010', # 0x00041F14,
        bgmId   = 176,
    ),
    MapBgmTableData(
        map     = 't7020', # 0x00041F78,
        bgmId   = 176,
    ),
    MapBgmTableData(
        map     = 't7030', # 0x00041FDC,
        bgmId   = 176,
    ),
    MapBgmTableData(
        map     = 't7040', # 0x00042040,
        bgmId   = 176,
    ),
    MapBgmTableData(
        map     = 't7050', # 0x000420A4,
        bgmId   = 176,
    ),
    MapBgmTableData(
        map     = 't7060', # 0x00042108,
        bgmId   = 176,
    ),
    MapBgmTableData(
        map     = 'c0000', # 0x000186A0,
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0200', # 0x00018E70,
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0210', # 0x00018ED4,
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0220', # 0x00018F38,
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0230', # 0x00018F9C,
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0240', # 0x00019000,
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0250', # 0x00019064,
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0400', # 0x00019640,
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0410', # 0x000196A4,
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0420', # 0x00019708,
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0430', # 0x0001976C,
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0440', # 0x000197D0,
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0450', # 0x00019834,
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0600', # 0x00019E10,
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0610', # 0x00019E74,
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0620', # 0x00019ED8,
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0630', # 0x00019F3C,
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0631', # 0x00019F46,
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0640', # 0x00019FA0,
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0650', # 0x0001A004,
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0800', # 0x0001A5E0,
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0810', # 0x0001A644,
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0820', # 0x0001A6A8,
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0830', # 0x0001A70C,
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c1000', # 0x0001ADB0,
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c1010', # 0x0001AE14,
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c1020', # 0x0001AE78,
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c1030', # 0x0001AEDC,
        bgmId   = 502,
    ),
    MapBgmTableData(
        map     = 'c1080', # 0x0001B0D0,
        bgmId   = 367,
    ),
    MapBgmTableData(
        map     = 'c1200', # 0x0001B580,
        bgmId   = 160,
    ),
    MapBgmTableData(
        map     = 'c1210', # 0x0001B5E4,
        bgmId   = 160,
    ),
    MapBgmTableData(
        map     = 'c1220', # 0x0001B648,
        bgmId   = 160,
    ),
    MapBgmTableData(
        map     = 'c1230', # 0x0001B6AC,
        bgmId   = 160,
    ),
    MapBgmTableData(
        map     = 'c1240', # 0x0001B710,
        bgmId   = 160,
    ),
    MapBgmTableData(
        map     = 'c1250', # 0x0001B774,
        bgmId   = 160,
    ),
    MapBgmTableData(
        map     = 'c2000', # 0x0001D4C0,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'c2200', # 0x0001DC90,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'c2400', # 0x0001E460,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'c2430', # 0x0001E58C,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'c3610', # 0x000213A4,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'f0000', # 0x000927C0,
        bgmId   = 166,
    ),
    MapBgmTableData(
        map     = 'f1000', # 0x00094ED0,
        bgmId   = 166,
    ),
    MapBgmTableData(
        map     = 'f1010', # 0x00094F34,
        bgmId   = 166,
    ),
    MapBgmTableData(
        map     = 'f1020', # 0x00094F98,
        bgmId   = 166,
    ),
    MapBgmTableData(
        map     = 'f3000', # 0x00099CF0,
        bgmId   = 174,
    ),
    MapBgmTableData(
        map     = 'f3010', # 0x00099D54,
        bgmId   = 174,
    ),
    MapBgmTableData(
        map     = 'f3020', # 0x00099DB8,
        bgmId   = 174,
    ),
    MapBgmTableData(
        map     = 'f3030', # 0x00099E1C,
        bgmId   = 174,
    ),
    MapBgmTableData(
        map     = 'f4000', # 0x0009C400,
        bgmId   = 713,
    ),
    MapBgmTableData(
        map     = 'f4010', # 0x0009C464,
        bgmId   = 713,
    ),
    MapBgmTableData(
        map     = 'f4020', # 0x0009C4C8,
        bgmId   = 713,
    ),
    MapBgmTableData(
        map     = 'f4030', # 0x0009C52C,
        bgmId   = 713,
    ),
    MapBgmTableData(
        map     = 'f4040', # 0x0009C590,
        bgmId   = 713,
    ),
    MapBgmTableData(
        map     = 'f4050', # 0x0009C5F4,
        bgmId   = 713,
    ),
    MapBgmTableData(
        map     = 'f4200', # 0x0009CBD0,
        bgmId   = 713,
    ),
    MapBgmTableData(
        map     = 'f4400', # 0x0009D3A0,
        bgmId   = 713,
    ),
    MapBgmTableData(
        map     = 'f4420', # 0x0009D468,
        bgmId   = 713,
    ),
    MapBgmTableData(
        map     = 'f4430', # 0x0009D4CC,
        bgmId   = 353,
    ),
    MapBgmTableData(
        map     = 'f4440', # 0x0009D530,
        bgmId   = 353,
    ),
    MapBgmTableData(
        map     = 'f4450', # 0x0009D594,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'f4460', # 0x0009D5F8,
        bgmId   = 810,
    ),
    MapBgmTableData(
        map     = 'f4600', # 0x0009DB70,
        bgmId   = 713,
    ),
    MapBgmTableData(
        map     = 'f5000', # 0x0009EB10,
        bgmId   = 166,
    ),
    MapBgmTableData(
        map     = 'f5010', # 0x0009EB74,
        bgmId   = 166,
    ),
    MapBgmTableData(
        map     = 'f6000', # 0x000A1220,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'r0000', # 0x000493E0,
        bgmId   = 260,
    ),
    MapBgmTableData(
        map     = 'r0010', # 0x00049444,
        bgmId   = 260,
    ),
    MapBgmTableData(
        map     = 'r0090', # 0x00049764,
        bgmId   = 260,
    ),
    MapBgmTableData(
        map     = 'r0200', # 0x00049BB0,
        bgmId   = 260,
    ),
    MapBgmTableData(
        map     = 'r0210', # 0x00049C14,
        bgmId   = 260,
    ),
    MapBgmTableData(
        map     = 'r0400', # 0x0004A380,
        bgmId   = 263,
    ),
    MapBgmTableData(
        map     = 'r1000', # 0x0004BAF0,
        bgmId   = 263,
    ),
    MapBgmTableData(
        map     = 'r1200', # 0x0004C2C0,
        bgmId   = 263,
    ),
    MapBgmTableData(
        map     = 'r1210', # 0x0004C324,
        bgmId   = 263,
    ),
    MapBgmTableData(
        map     = 'r1400', # 0x0004CA90,
        bgmId   = 253,
    ),
    MapBgmTableData(
        map     = 'r1410', # 0x0004CAF4,
        bgmId   = 253,
    ),
    MapBgmTableData(
        map     = 'r2000', # 0x0004E200,
        bgmId   = 260,
    ),
    MapBgmTableData(
        map     = 'r2200', # 0x0004E9D0,
        bgmId   = 263,
    ),
    MapBgmTableData(
        map     = 'r2210', # 0x0004EA34,
        bgmId   = 263,
    ),
    MapBgmTableData(
        map     = 'r2220', # 0x0004EA98,
        bgmId   = 263,
    ),
    MapBgmTableData(
        map     = 'r2290', # 0x0004ED54,
        bgmId   = 263,
    ),
    MapBgmTableData(
        map     = 'r2400', # 0x0004F1A0,
        bgmId   = 260,
    ),
    MapBgmTableData(
        map     = 'r2410', # 0x0004F204,
        bgmId   = 260,
    ),
    MapBgmTableData(
        map     = 'r2420', # 0x0004F268,
        bgmId   = 260,
    ),
    MapBgmTableData(
        map     = 'r2430', # 0x0004F2CC,
        bgmId   = 155,
    ),
    MapBgmTableData(
        map     = 'r2600', # 0x0004F970,
        bgmId   = 262,
    ),
    MapBgmTableData(
        map     = 'r2610', # 0x0004F9D4,
        bgmId   = 262,
    ),
    MapBgmTableData(
        map     = 'r2800', # 0x00050140,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'r3000', # 0x00050910,
        bgmId   = 260,
    ),
    MapBgmTableData(
        map     = 'r3010', # 0x00050974,
        bgmId   = 260,
    ),
    MapBgmTableData(
        map     = 'r3090', # 0x00050C94,
        bgmId   = 260,
    ),
    MapBgmTableData(
        map     = 'r3200', # 0x000510E0,
        bgmId   = 263,
    ),
    MapBgmTableData(
        map     = 'r3210', # 0x00051144,
        bgmId   = 263,
    ),
    MapBgmTableData(
        map     = 'r3400', # 0x000518B0,
        bgmId   = 252,
    ),
    MapBgmTableData(
        map     = 'r3410', # 0x00051914,
        bgmId   = 253,
    ),
    MapBgmTableData(
        map     = 'r3420', # 0x00051978,
        bgmId   = 252,
    ),
    MapBgmTableData(
        map     = 'r3430', # 0x000519DC,
        bgmId   = 252,
    ),
    MapBgmTableData(
        map     = 'r3450', # 0x00051AA4,
        bgmId   = 252,
    ),
    MapBgmTableData(
        map     = 'r3500', # 0x00051C98,
        bgmId   = 252,
    ),
    MapBgmTableData(
        map     = 'r3600', # 0x00052080,
        bgmId   = 351,
    ),
    MapBgmTableData(
        map     = 'r3690', # 0x00052404,
        bgmId   = 351,
    ),
    MapBgmTableData(
        map     = 'r4600', # 0x00054790,
        bgmId   = 260,
    ),
    MapBgmTableData(
        map     = 'r5000', # 0x00055730,
        bgmId   = 263,
    ),
    MapBgmTableData(
        map     = 'r5200', # 0x00055F00,
        bgmId   = 263,
    ),
    MapBgmTableData(
        map     = 'r6000', # 0x00057E40,
        bgmId   = 260,
    ),
    MapBgmTableData(
        map     = 'r7000', # 0x0005A550,
        bgmId   = 263,
    ),
    MapBgmTableData(
        map     = 'r7010', # 0x0005A5B4,
        bgmId   = 263,
    ),
    MapBgmTableData(
        map     = 'r7020', # 0x0005A618,
        bgmId   = 155,
    ),
    MapBgmTableData(
        map     = 'r8000', # 0x0005CC60,
        bgmId   = 261,
    ),
    MapBgmTableData(
        map     = 'm0500', # 0x00062E08,
        bgmId   = 369,
    ),
    MapBgmTableData(
        map     = 'm0510', # 0x00062E6C,
        bgmId   = 369,
    ),
    MapBgmTableData(
        map     = 'm0590', # 0x0006318C,
        bgmId   = 369,
    ),
    MapBgmTableData(
        map     = 'm0600', # 0x000631F0,
        bgmId   = 351,
    ),
    MapBgmTableData(
        map     = 'm0610', # 0x00063254,
        bgmId   = 366,
    ),
    MapBgmTableData(
        map     = 'm0620', # 0x000632B8,
        bgmId   = 366,
    ),
    MapBgmTableData(
        map     = 'm0630', # 0x0006331C,
        bgmId   = 366,
    ),
    MapBgmTableData(
        map     = 'm1000', # 0x00064190,
        bgmId   = 352,
    ),
    MapBgmTableData(
        map     = 'm1010', # 0x000641F4,
        bgmId   = 352,
    ),
    MapBgmTableData(
        map     = 'm1020', # 0x00064258,
        bgmId   = 352,
    ),
    MapBgmTableData(
        map     = 'm1090', # 0x00064514,
        bgmId   = 352,
    ),
    MapBgmTableData(
        map     = 'm1200', # 0x00064960,
        bgmId   = 352,
    ),
    MapBgmTableData(
        map     = 'm1210', # 0x000649C4,
        bgmId   = 352,
    ),
    MapBgmTableData(
        map     = 'm1300', # 0x00064D48,
        bgmId   = 369,
    ),
    MapBgmTableData(
        map     = 'm1310', # 0x00064DAC,
        bgmId   = 369,
    ),
    MapBgmTableData(
        map     = 'm1320', # 0x00064E10,
        bgmId   = 369,
    ),
    MapBgmTableData(
        map     = 'm1400', # 0x00065130,
        bgmId   = 353,
    ),
    MapBgmTableData(
        map     = 'm1410', # 0x00065194,
        bgmId   = 353,
    ),
    MapBgmTableData(
        map     = 'm1420', # 0x000651F8,
        bgmId   = 353,
    ),
    MapBgmTableData(
        map     = 'm1430', # 0x0006525C,
        bgmId   = 353,
    ),
    MapBgmTableData(
        map     = 'm1490', # 0x000654B4,
        bgmId   = 351,
    ),
    MapBgmTableData(
        map     = 'm2000', # 0x000668A0,
        bgmId   = 354,
    ),
    MapBgmTableData(
        map     = 'm2010', # 0x00066904,
        bgmId   = 354,
    ),
    MapBgmTableData(
        map     = 'm2200', # 0x00067070,
        bgmId   = 354,
    ),
    MapBgmTableData(
        map     = 'm2210', # 0x000670D4,
        bgmId   = 354,
    ),
    MapBgmTableData(
        map     = 'm2250', # 0x00067264,
        bgmId   = 368,
    ),
    MapBgmTableData(
        map     = 'm2260', # 0x000672C8,
        bgmId   = 368,
    ),
    MapBgmTableData(
        map     = 'm2410', # 0x000678A4,
        bgmId   = 354,
    ),
    MapBgmTableData(
        map     = 'm2450', # 0x00067A34,
        bgmId   = 368,
    ),
    MapBgmTableData(
        map     = 'm2460', # 0x00067A98,
        bgmId   = 368,
    ),
    MapBgmTableData(
        map     = 'm2600', # 0x00068010,
        bgmId   = 354,
    ),
    MapBgmTableData(
        map     = 'm2610', # 0x00068074,
        bgmId   = 354,
    ),
    MapBgmTableData(
        map     = 'm2650', # 0x00068204,
        bgmId   = 368,
    ),
    MapBgmTableData(
        map     = 'm2660', # 0x00068268,
        bgmId   = 368,
    ),
    MapBgmTableData(
        map     = 'm2810', # 0x00068844,
        bgmId   = 354,
    ),
    MapBgmTableData(
        map     = 'm3000', # 0x00068FB0,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'm3040', # 0x00069140,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'm4004', # 0x0006B6E8,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'm5000', # 0x0006DDD0,
        bgmId   = 363,
    ),
    MapBgmTableData(
        map     = 'm5011', # 0x0006DE3E,
        bgmId   = 363,
    ),
    MapBgmTableData(
        map     = 'm5051', # 0x0006DFCE,
        bgmId   = 363,
    ),
    MapBgmTableData(
        map     = 'm5071', # 0x0006E096,
        bgmId   = 363,
    ),
    MapBgmTableData(
        map     = 'm5010', # 0x0006DE34,
        bgmId   = 367,
    ),
    MapBgmTableData(
        map     = 'm5050', # 0x0006DFC4,
        bgmId   = 367,
    ),
    MapBgmTableData(
        map     = 'm5020', # 0x0006DE98,
        bgmId   = 367,
    ),
    MapBgmTableData(
        map     = 'm5060', # 0x0006E028,
        bgmId   = 367,
    ),
    MapBgmTableData(
        map     = 'm5030', # 0x0006DEFC,
        bgmId   = 367,
    ),
    MapBgmTableData(
        map     = 'm5070', # 0x0006E08C,
        bgmId   = 367,
    ),
    MapBgmTableData(
        map     = 'm5500', # 0x0006F158,
        bgmId   = 366,
    ),
    MapBgmTableData(
        map     = 'm5510', # 0x0006F1BC,
        bgmId   = 365,
    ),
    MapBgmTableData(
        map     = 'm5520', # 0x0006F220,
        bgmId   = 365,
    ),
    MapBgmTableData(
        map     = 'm5540', # 0x0006F2E8,
        bgmId   = 365,
    ),
    MapBgmTableData(
        map     = 'm5550', # 0x0006F34C,
        bgmId   = 365,
    ),
    MapBgmTableData(
        map     = 'm5560', # 0x0006F3B0,
        bgmId   = 365,
    ),
    MapBgmTableData(
        map     = 'm5570', # 0x0006F414,
        bgmId   = 365,
    ),
    MapBgmTableData(
        map     = 'm5580', # 0x0006F478,
        bgmId   = 365,
    ),
    MapBgmTableData(
        map     = 'm5590', # 0x0006F4DC,
        bgmId   = 365,
    ),
    MapBgmTableData(
        map     = 'm6000', # 0x000704E0,
        bgmId   = 467,
    ),
    MapBgmTableData(
        map     = 'm6010', # 0x00070544,
        bgmId   = 467,
    ),
    MapBgmTableData(
        map     = 'm6020', # 0x000705A8,
        bgmId   = 467,
    ),
    MapBgmTableData(
        map     = 'm6030', # 0x0007060C,
        bgmId   = 467,
    ),
    MapBgmTableData(
        map     = 'm6040', # 0x00070670,
        bgmId   = 467,
    ),
    MapBgmTableData(
        map     = 'm6050', # 0x000706D4,
        bgmId   = 467,
    ),
    MapBgmTableData(
        map     = 'm6090', # 0x00070864,
        bgmId   = 467,
    ),
    MapBgmTableData(
        map     = 'm6500', # 0x00071868,
        bgmId   = 356,
    ),
    MapBgmTableData(
        map     = 'm6510', # 0x000718CC,
        bgmId   = 356,
    ),
    MapBgmTableData(
        map     = 'm7000', # 0x00072BF0,
        bgmId   = 714,
    ),
    MapBgmTableData(
        map     = 'm7010', # 0x00072C54,
        bgmId   = 714,
    ),
    MapBgmTableData(
        map     = 'm7020', # 0x00072CB8,
        bgmId   = 714,
    ),
    MapBgmTableData(
        map     = 'm7400', # 0x00073B90,
        bgmId   = 913,
    ),
    MapBgmTableData(
        map     = 'm7410', # 0x00073BF4,
        bgmId   = 913,
    ),
    MapBgmTableData(
        map     = 'm7420', # 0x00073C58,
        bgmId   = 913,
    ),
    MapBgmTableData(
        map     = 'm7430', # 0x00073CBC,
        bgmId   = 913,
    ),
    MapBgmTableData(
        map     = 'm7600', # 0x00074360,
        bgmId   = 360,
    ),
    MapBgmTableData(
        map     = 'm7610', # 0x000743C4,
        bgmId   = 360,
    ),
    MapBgmTableData(
        map     = 'm7620', # 0x00074428,
        bgmId   = 360,
    ),
    MapBgmTableData(
        map     = 'm8000', # 0x00075300,
        bgmId   = 371,
    ),
    MapBgmTableData(
        map     = 'm8010', # 0x00075364,
        bgmId   = 371,
    ),
    MapBgmTableData(
        map     = 'm8100', # 0x000756E8,
        bgmId   = 371,
    ),
    MapBgmTableData(
        map     = 'm8110', # 0x0007574C,
        bgmId   = 371,
    ),
    MapBgmTableData(
        map     = 'm8200', # 0x00075AD0,
        bgmId   = 371,
    ),
    MapBgmTableData(
        map     = 'm8210', # 0x00075B34,
        bgmId   = 371,
    ),
    MapBgmTableData(
        map     = 'm8300', # 0x00075EB8,
        bgmId   = 371,
    ),
    MapBgmTableData(
        map     = 'm8310', # 0x00075F1C,
        bgmId   = 371,
    ),
    MapBgmTableData(
        map     = 'm8400', # 0x000762A0,
        bgmId   = 371,
    ),
    MapBgmTableData(
        map     = 'm8410', # 0x00076304,
        bgmId   = 371,
    ),
    MapBgmTableData(
        map     = 'm9000', # 0x00077A10,
        bgmId   = 372,
    ),
    MapBgmTableData(
        map     = 'm9001', # 0x00077A1A,
        bgmId   = 372,
    ),
    MapBgmTableData(
        map     = 'm9002', # 0x00077A24,
        bgmId   = 912,
    ),
    MapBgmTableData(
        map     = 'm9010', # 0x00077A74,
        bgmId   = 372,
    ),
    MapBgmTableData(
        map     = 'm9011', # 0x00077A7E,
        bgmId   = 372,
    ),
    MapBgmTableData(
        map     = 'm9020', # 0x00077AD8,
        bgmId   = 372,
    ),
    MapBgmTableData(
        map     = 'm9021', # 0x00077AE2,
        bgmId   = 372,
    ),
    MapBgmTableData(
        map     = 'm9030', # 0x00077B3C,
        bgmId   = 372,
    ),
    MapBgmTableData(
        map     = 'm9031', # 0x00077B46,
        bgmId   = 372,
    ),
    MapBgmTableData(
        map     = 'm9040', # 0x00077BA0,
        bgmId   = 372,
    ),
    MapBgmTableData(
        map     = 'm9041', # 0x00077BAA,
        bgmId   = 372,
    ),
    MapBgmTableData(
        map     = 'm9050', # 0x00077C04,
        bgmId   = 715,
    ),
    MapBgmTableData(
        map     = 'm9051', # 0x00077C0E,
        bgmId   = 715,
    ),
    MapBgmTableData(
        map     = 'm9060', # 0x00077C68,
        bgmId   = 715,
    ),
    MapBgmTableData(
        map     = 'm9061', # 0x00077C72,
        bgmId   = 715,
    ),
    MapBgmTableData(
        map     = 'm9100', # 0x00077DF8,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'm9101', # 0x00077E02,
        bgmId   = 715,
    ),
    MapBgmTableData(
        map     = 'e0000', # 0x0007A120,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'e0010', # 0x0007A184,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'e0110', # 0x0007A56C,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'e0200', # 0x0007A8F0,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'e0300', # 0x0007ACD8,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'e0400', # 0x0007B0C0,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'e0500', # 0x0007B4A8,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'e0600', # 0x0007B890,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'e0610', # 0x0007B8F4,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'e0700', # 0x0007BC78,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'e0800', # 0x0007C060,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'e0900', # 0x0007C448,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'v0000', # 0x000AAE60,
        bgmId   = 165,
    ),
    MapBgmTableData(
        map     = 'v0010', # 0x000AAEC4,
        bgmId   = 165,
    ),
    MapBgmTableData(
        map     = 'v0020', # 0x000AAF28,
        bgmId   = 165,
    ),
    MapBgmTableData(
        map     = 'v0030', # 0x000AAF8C,
        bgmId   = 165,
    ),
    MapBgmTableData(
        map     = 'v0040', # 0x000AAFF0,
        bgmId   = 165,
    ),
    MapBgmTableData(
        map     = 'v0050', # 0x000AB054,
        bgmId   = 165,
    ),
    MapBgmTableData(
        map     = 'v0400', # 0x000ABE00,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'v2000', # 0x000AFC80,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'v2010', # 0x000AFCE4,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'v3000', # 0x000B2390,
        bgmId   = 173,
    ),
    MapBgmTableData(
        map     = 'v3010', # 0x000B23F4,
        bgmId   = 173,
    ),
    MapBgmTableData(
        map     = 'v3020', # 0x000B2458,
        bgmId   = 173,
    ),
    MapBgmTableData(
        map     = 'v3030', # 0x000B24BC,
        bgmId   = 173,
    ),
    MapBgmTableData(
        map     = 'v3090', # 0x000B2714,
        bgmId   = 173,
    ),
    MapBgmTableData(
        map     = 'v5000', # 0x000B71B0,
        bgmId   = 911,
    ),
    MapBgmTableData(
        map     = 'v5090', # 0x000B7534,
        bgmId   = 911,
    ),
    MapBgmTableData(
        map     = 'v6000', # 0x000B98C0,
        bgmId   = 165,
    ),
    MapBgmTableData(
        map     = 'v6090', # 0x000B9C44,
        bgmId   = 536,
    ),
    MapBgmTableData(
        map     = 'v7000', # 0x000BBFD0,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'v7090', # 0x000BC354,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'v8000', # 0x000BE6E0,
        bgmId   = 502,
    ),
    MapBgmTableData(
        map     = 'v8010', # 0x000BE744,
        bgmId   = 502,
    ),
    MapBgmTableData(
        map     = 'v8020', # 0x000BE7A8,
        bgmId   = 502,
    ),
    MapBgmTableData(
        map     = 'v8090', # 0x000BEA64,
        bgmId   = 502,
    ),
    MapBgmTableData(
        map     = 'v4000', # 0x000B4AA0,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'v4010', # 0x000B4B04,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'v4020', # 0x000B4B68,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'v4030', # 0x000B4BCC,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'v4040', # 0x000B4C30,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'v4200', # 0x000B5270,
        bgmId   = 2,
    ),
]

if __name__ == '__main__':
    DataTable.create('t_mapbgm.tbl', *entries)
```