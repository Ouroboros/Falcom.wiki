```py
from Falcom.ED83.Parser.datatable import *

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
        bgmId   = 151,
    ),
    MapBgmTableData(
        map     = 't0010', # 0x00030DA4,
        bgmId   = 151,
    ),
    MapBgmTableData(
        map     = 't0020', # 0x00030E08,
        bgmId   = 151,
    ),
    MapBgmTableData(
        map     = 't0030', # 0x00030E6C,
        bgmId   = 151,
    ),
    MapBgmTableData(
        map     = 't0040', # 0x00030ED0,
        bgmId   = 151,
    ),
    MapBgmTableData(
        map     = 't0050', # 0x00030F34,
        bgmId   = 151,
    ),
    MapBgmTableData(
        map     = 't0060', # 0x00030F98,
        bgmId   = 151,
    ),
    MapBgmTableData(
        map     = 't0070', # 0x00030FFC,
        bgmId   = 151,
    ),
    MapBgmTableData(
        map     = 't0080', # 0x00031060,
        bgmId   = 151,
    ),
    MapBgmTableData(
        map     = 't0090', # 0x000310C4,
        bgmId   = 151,
    ),
    MapBgmTableData(
        map     = 't0100', # 0x00031128,
        bgmId   = 151,
    ),
    MapBgmTableData(
        map     = 't0110', # 0x0003118C,
        bgmId   = 151,
    ),
    MapBgmTableData(
        map     = 't0120', # 0x000311F0,
        bgmId   = 151,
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
        map     = 't0400', # 0x00031CE0,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 't0410', # 0x00031D44,
        bgmId   = 505,
    ),
    MapBgmTableData(
        map     = 't1000', # 0x00033450,
        bgmId   = 156,
    ),
    MapBgmTableData(
        map     = 't1010', # 0x000334B4,
        bgmId   = 156,
    ),
    MapBgmTableData(
        map     = 't1020', # 0x00033518,
        bgmId   = 156,
    ),
    MapBgmTableData(
        map     = 't1030', # 0x0003357C,
        bgmId   = 156,
    ),
    MapBgmTableData(
        map     = 't1040', # 0x000335E0,
        bgmId   = 156,
    ),
    MapBgmTableData(
        map     = 't1200', # 0x00033C20,
        bgmId   = 156,
    ),
    MapBgmTableData(
        map     = 't1210', # 0x00033C84,
        bgmId   = 156,
    ),
    MapBgmTableData(
        map     = 't1220', # 0x00033CE8,
        bgmId   = 156,
    ),
    MapBgmTableData(
        map     = 't1230', # 0x00033D4C,
        bgmId   = 156,
    ),
    MapBgmTableData(
        map     = 't1240', # 0x00033DB0,
        bgmId   = 156,
    ),
    MapBgmTableData(
        map     = 't1400', # 0x000343F0,
        bgmId   = 156,
    ),
    MapBgmTableData(
        map     = 't1410', # 0x00034454,
        bgmId   = 156,
    ),
    MapBgmTableData(
        map     = 't1420', # 0x000344B8,
        bgmId   = 156,
    ),
    MapBgmTableData(
        map     = 't1430', # 0x0003451C,
        bgmId   = 156,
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
        bgmId   = 163,
    ),
    MapBgmTableData(
        map     = 't3010', # 0x000382D4,
        bgmId   = 163,
    ),
    MapBgmTableData(
        map     = 't3020', # 0x00038338,
        bgmId   = 163,
    ),
    MapBgmTableData(
        map     = 't3030', # 0x0003839C,
        bgmId   = 163,
    ),
    MapBgmTableData(
        map     = 't3200', # 0x00038A40,
        bgmId   = 163,
    ),
    MapBgmTableData(
        map     = 't3210', # 0x00038AA4,
        bgmId   = 163,
    ),
    MapBgmTableData(
        map     = 't3220', # 0x00038B08,
        bgmId   = 163,
    ),
    MapBgmTableData(
        map     = 't3230', # 0x00038B6C,
        bgmId   = 163,
    ),
    MapBgmTableData(
        map     = 't3240', # 0x00038BD0,
        bgmId   = 163,
    ),
    MapBgmTableData(
        map     = 't3400', # 0x00039210,
        bgmId   = 163,
    ),
    MapBgmTableData(
        map     = 't3410', # 0x00039274,
        bgmId   = 163,
    ),
    MapBgmTableData(
        map     = 't3420', # 0x000392D8,
        bgmId   = 163,
    ),
    MapBgmTableData(
        map     = 't3430', # 0x0003933C,
        bgmId   = 163,
    ),
    MapBgmTableData(
        map     = 't3510', # 0x0003965C,
        bgmId   = 163,
    ),
    MapBgmTableData(
        map     = 't3520', # 0x000396C0,
        bgmId   = 163,
    ),
    MapBgmTableData(
        map     = 't3530', # 0x00039724,
        bgmId   = 163,
    ),
    MapBgmTableData(
        map     = 't3600', # 0x000399E0,
        bgmId   = 163,
    ),
    MapBgmTableData(
        map     = 't3610', # 0x00039A44,
        bgmId   = 163,
    ),
    MapBgmTableData(
        map     = 't3800', # 0x0003A1B0,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 't4000', # 0x0003A980,
        bgmId   = 164,
    ),
    MapBgmTableData(
        map     = 't4010', # 0x0003A9E4,
        bgmId   = 164,
    ),
    MapBgmTableData(
        map     = 't4020', # 0x0003AA48,
        bgmId   = 164,
    ),
    MapBgmTableData(
        map     = 't4030', # 0x0003AAAC,
        bgmId   = 164,
    ),
    MapBgmTableData(
        map     = 't4040', # 0x0003AB10,
        bgmId   = 164,
    ),
    MapBgmTableData(
        map     = 't4050', # 0x0003AB74,
        bgmId   = 164,
    ),
    MapBgmTableData(
        map     = 't4060', # 0x0003ABD8,
        bgmId   = 161,
    ),
    MapBgmTableData(
        map     = 't4070', # 0x0003AC3C,
        bgmId   = 164,
    ),
    MapBgmTableData(
        map     = 't4080', # 0x0003ACA0,
        bgmId   = 164,
    ),
    MapBgmTableData(
        map     = 't9000', # 0x00046CD0,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 't9200', # 0x000474A0,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'c0000', # 0x000186A0,
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0010', # 0x00018704,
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
        map     = 'c1040', # 0x0001AF40,
        bgmId   = 152,
    ),
    MapBgmTableData(
        map     = 'c1050', # 0x0001AFA4,
        bgmId   = 152,
    ),
    MapBgmTableData(
        map     = 'c1060', # 0x0001B008,
        bgmId   = 152,
    ),
    MapBgmTableData(
        map     = 'c1070', # 0x0001B06C,
        bgmId   = 152,
    ),
    MapBgmTableData(
        map     = 'c1080', # 0x0001B0D0,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'c2000', # 0x0001D4C0,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c2010', # 0x0001D524,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c2020', # 0x0001D588,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c2200', # 0x0001DC90,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c2210', # 0x0001DCF4,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c2220', # 0x0001DD58,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c2230', # 0x0001DDBC,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c2240', # 0x0001DE20,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c2250', # 0x0001DE84,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c2400', # 0x0001E460,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c2410', # 0x0001E4C4,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c2420', # 0x0001E528,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c2430', # 0x0001E58C,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c2440', # 0x0001E5F0,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c2600', # 0x0001EC30,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c2610', # 0x0001EC94,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c2620', # 0x0001ECF8,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c2630', # 0x0001ED5C,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c2640', # 0x0001EDC0,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c2650', # 0x0001EE24,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c2660', # 0x0001EE88,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c2800', # 0x0001F400,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c2810', # 0x0001F464,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c2820', # 0x0001F4C8,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c2830', # 0x0001F52C,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c2840', # 0x0001F590,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c2850', # 0x0001F5F4,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c2860', # 0x0001F658,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c3000', # 0x0001FBD0,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c3010', # 0x0001FC34,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c3020', # 0x0001FC98,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c3030', # 0x0001FCFC,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c3200', # 0x000203A0,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c3210', # 0x00020404,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c3220', # 0x00020468,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c3230', # 0x000204CC,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c3410', # 0x00020BD4,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c3420', # 0x00020C38,
        bgmId   = 162,
    ),
    MapBgmTableData(
        map     = 'c3600', # 0x00021340,
        bgmId   = 156,
    ),
    MapBgmTableData(
        map     = 'c3610', # 0x000213A4,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'c3620', # 0x00021408,
        bgmId   = 156,
    ),
    MapBgmTableData(
        map     = 'f0000', # 0x000927C0,
        bgmId   = 166,
    ),
    MapBgmTableData(
        map     = 'f0010', # 0x00092824,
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
        map     = 'f1030', # 0x00094FFC,
        bgmId   = 166,
    ),
    MapBgmTableData(
        map     = 'f2000', # 0x000975E0,
        bgmId   = 155,
    ),
    MapBgmTableData(
        map     = 'r0000', # 0x000493E0,
        bgmId   = 250,
    ),
    MapBgmTableData(
        map     = 'r0010', # 0x00049444,
        bgmId   = 250,
    ),
    MapBgmTableData(
        map     = 'r0090', # 0x00049764,
        bgmId   = 165,
    ),
    MapBgmTableData(
        map     = 'r0200', # 0x00049BB0,
        bgmId   = 250,
    ),
    MapBgmTableData(
        map     = 'r0210', # 0x00049C14,
        bgmId   = 250,
    ),
    MapBgmTableData(
        map     = 'r0400', # 0x0004A380,
        bgmId   = 251,
    ),
    MapBgmTableData(
        map     = 'r1000', # 0x0004BAF0,
        bgmId   = 251,
    ),
    MapBgmTableData(
        map     = 'r1200', # 0x0004C2C0,
        bgmId   = 251,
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
        bgmId   = 250,
    ),
    MapBgmTableData(
        map     = 'r2200', # 0x0004E9D0,
        bgmId   = 251,
    ),
    MapBgmTableData(
        map     = 'r2210', # 0x0004EA34,
        bgmId   = 251,
    ),
    MapBgmTableData(
        map     = 'r2290', # 0x0004ED54,
        bgmId   = 165,
    ),
    MapBgmTableData(
        map     = 'r2300', # 0x0004EDB8,
        bgmId   = 253,
    ),
    MapBgmTableData(
        map     = 'r2400', # 0x0004F1A0,
        bgmId   = 250,
    ),
    MapBgmTableData(
        map     = 'r2410', # 0x0004F204,
        bgmId   = 250,
    ),
    MapBgmTableData(
        map     = 'r2420', # 0x0004F268,
        bgmId   = 250,
    ),
    MapBgmTableData(
        map     = 'r2430', # 0x0004F2CC,
        bgmId   = 155,
    ),
    MapBgmTableData(
        map     = 'r2500', # 0x0004F588,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'r3000', # 0x00050910,
        bgmId   = 250,
    ),
    MapBgmTableData(
        map     = 'r3010', # 0x00050974,
        bgmId   = 250,
    ),
    MapBgmTableData(
        map     = 'r3090', # 0x00050C94,
        bgmId   = 165,
    ),
    MapBgmTableData(
        map     = 'r3200', # 0x000510E0,
        bgmId   = 251,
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
        map     = 'r3600', # 0x00052080,
        bgmId   = 351,
    ),
    MapBgmTableData(
        map     = 'r3690', # 0x00052404,
        bgmId   = 351,
    ),
    MapBgmTableData(
        map     = 'r4000', # 0x00053020,
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'r4200', # 0x000537F0,
        bgmId   = 250,
    ),
    MapBgmTableData(
        map     = 'r4290', # 0x00053B74,
        bgmId   = 165,
    ),
    MapBgmTableData(
        map     = 'r4400', # 0x00053FC0,
        bgmId   = 250,
    ),
    MapBgmTableData(
        map     = 'm0000', # 0x00061A80,
        bgmId   = 350,
    ),
    MapBgmTableData(
        map     = 'm0001', # 0x00061A8A,
        bgmId   = 350,
    ),
    MapBgmTableData(
        map     = 'm0090', # 0x00061E04,
        bgmId   = 350,
    ),
    MapBgmTableData(
        map     = 'm0091', # 0x00061E0E,
        bgmId   = 350,
    ),
    MapBgmTableData(
        map     = 'm0100', # 0x00061E68,
        bgmId   = 350,
    ),
    MapBgmTableData(
        map     = 'm0190', # 0x000621EC,
        bgmId   = 350,
    ),
    MapBgmTableData(
        map     = 'm0200', # 0x00062250,
        bgmId   = 350,
    ),
    MapBgmTableData(
        map     = 'm0290', # 0x000625D4,
        bgmId   = 350,
    ),
    MapBgmTableData(
        map     = 'm0300', # 0x00062638,
        bgmId   = 350,
    ),
    MapBgmTableData(
        map     = 'm0310', # 0x0006269C,
        bgmId   = 350,
    ),
    MapBgmTableData(
        map     = 'm0390', # 0x000629BC,
        bgmId   = 350,
    ),
    MapBgmTableData(
        map     = 'm0400', # 0x00062A20,
        bgmId   = 350,
    ),
    MapBgmTableData(
        map     = 'm0410', # 0x00062A84,
        bgmId   = 350,
    ),
    MapBgmTableData(
        map     = 'm0490', # 0x00062DA4,
        bgmId   = 350,
    ),
    MapBgmTableData(
        map     = 'm0180', # 0x00062188,
        bgmId   = 350,
    ),
    MapBgmTableData(
        map     = 'm0191', # 0x000621F6,
        bgmId   = 350,
    ),
    MapBgmTableData(
        map     = 'm0280', # 0x00062570,
        bgmId   = 350,
    ),
    MapBgmTableData(
        map     = 'm0291', # 0x000625DE,
        bgmId   = 350,
    ),
    MapBgmTableData(
        map     = 'm0380', # 0x00062958,
        bgmId   = 350,
    ),
    MapBgmTableData(
        map     = 'm0391', # 0x000629C6,
        bgmId   = 350,
    ),
    MapBgmTableData(
        map     = 'm0480', # 0x00062D40,
        bgmId   = 350,
    ),
    MapBgmTableData(
        map     = 'm0491', # 0x00062DAE,
        bgmId   = 350,
    ),
    MapBgmTableData(
        map     = 'm0600', # 0x000631F0,
        bgmId   = 351,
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
        map     = 'm3000', # 0x00068FB0,
        bgmId   = 355,
    ),
    MapBgmTableData(
        map     = 'm3010', # 0x00069014,
        bgmId   = 355,
    ),
    MapBgmTableData(
        map     = 'm3020', # 0x00069078,
        bgmId   = 355,
    ),
    MapBgmTableData(
        map     = 'm3030', # 0x000690DC,
        bgmId   = 355,
    ),
    MapBgmTableData(
        map     = 'm3040', # 0x00069140,
        bgmId   = 355,
    ),
    MapBgmTableData(
        map     = 'm3050', # 0x000691A4,
        bgmId   = 355,
    ),
    MapBgmTableData(
        map     = 'm3200', # 0x00069780,
        bgmId   = 356,
    ),
    MapBgmTableData(
        map     = 'm3210', # 0x000697E4,
        bgmId   = 356,
    ),
    MapBgmTableData(
        map     = 'm3220', # 0x00069848,
        bgmId   = 356,
    ),
    MapBgmTableData(
        map     = 'm3400', # 0x00069F50,
        bgmId   = 512,
    ),
    MapBgmTableData(
        map     = 'm3410', # 0x00069FB4,
        bgmId   = 356,
    ),
    MapBgmTableData(
        map     = 'm3420', # 0x0006A018,
        bgmId   = 464,
    ),
    MapBgmTableData(
        map     = 'm3430', # 0x0006A07C,
        bgmId   = 464,
    ),
    MapBgmTableData(
        map     = 'm3440', # 0x0006A0E0,
        bgmId   = 464,
    ),
    MapBgmTableData(
        map     = 'm3450', # 0x0006A144,
        bgmId   = 464,
    ),
    MapBgmTableData(
        map     = 'm3460', # 0x0006A1A8,
        bgmId   = 464,
    ),
    MapBgmTableData(
        map     = 'm3470', # 0x0006A20C,
        bgmId   = 464,
    ),
    MapBgmTableData(
        map     = 'm3480', # 0x0006A270,
        bgmId   = 464,
    ),
    MapBgmTableData(
        map     = 'm3490', # 0x0006A2D4,
        bgmId   = 464,
    ),
    MapBgmTableData(
        map     = 'm4000', # 0x0006B6C0,
        bgmId   = 359,
    ),
    MapBgmTableData(
        map     = 'm4001', # 0x0006B6CA,
        bgmId   = 359,
    ),
    MapBgmTableData(
        map     = 'm4002', # 0x0006B6D4,
        bgmId   = 359,
    ),
    MapBgmTableData(
        map     = 'm4003', # 0x0006B6DE,
        bgmId   = 359,
    ),
    MapBgmTableData(
        map     = 'm4004', # 0x0006B6E8,
        bgmId   = 359,
    ),
    MapBgmTableData(
        map     = 'm4010', # 0x0006B724,
        bgmId   = 359,
    ),
    MapBgmTableData(
        map     = 'm4011', # 0x0006B72E,
        bgmId   = 359,
    ),
    MapBgmTableData(
        map     = 'm4020', # 0x0006B788,
        bgmId   = 359,
    ),
    MapBgmTableData(
        map     = 'm4021', # 0x0006B792,
        bgmId   = 359,
    ),
    MapBgmTableData(
        map     = 'm4022', # 0x0006B79C,
        bgmId   = 359,
    ),
    MapBgmTableData(
        map     = 'm4030', # 0x0006B7EC,
        bgmId   = 359,
    ),
    MapBgmTableData(
        map     = 'm4031', # 0x0006B7F6,
        bgmId   = 359,
    ),
    MapBgmTableData(
        map     = 'm4032', # 0x0006B800,
        bgmId   = 359,
    ),
    MapBgmTableData(
        map     = 'm4040', # 0x0006B850,
        bgmId   = 359,
    ),
    MapBgmTableData(
        map     = 'm4041', # 0x0006B85A,
        bgmId   = 359,
    ),
    MapBgmTableData(
        map     = 'm4050', # 0x0006B8B4,
        bgmId   = 359,
    ),
    MapBgmTableData(
        map     = 'm4060', # 0x0006B918,
        bgmId   = 359,
    ),
    MapBgmTableData(
        map     = 'm4070', # 0x0006B97C,
        bgmId   = 359,
    ),
    MapBgmTableData(
        map     = 'm4080', # 0x0006B9E0,
        bgmId   = 359,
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
        map     = 'v0200', # 0x000AB630,
        bgmId   = 162,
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