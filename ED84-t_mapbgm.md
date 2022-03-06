```py
from Falcom.ED84.Parser.datatable import *

entries = [
    MapBgmTableData(
        map     = 'a0000',
        bgmId   = 0,
    ),
    MapBgmTableData(
        map     = 'a0304',
        bgmId   = 80,
    ),
    MapBgmTableData(
        map     = 't0000',
        bgmId   = 180,
    ),
    MapBgmTableData(
        map     = 't0010',
        bgmId   = 180,
    ),
    MapBgmTableData(
        map     = 't0020',
        bgmId   = 180,
    ),
    MapBgmTableData(
        map     = 't0030',
        bgmId   = 180,
    ),
    MapBgmTableData(
        map     = 't0040',
        bgmId   = 180,
    ),
    MapBgmTableData(
        map     = 't0050',
        bgmId   = 180,
    ),
    MapBgmTableData(
        map     = 't0060',
        bgmId   = 180,
    ),
    MapBgmTableData(
        map     = 't0070',
        bgmId   = 180,
    ),
    MapBgmTableData(
        map     = 't0080',
        bgmId   = 180,
    ),
    MapBgmTableData(
        map     = 't0090',
        bgmId   = 180,
    ),
    MapBgmTableData(
        map     = 't0100',
        bgmId   = 180,
    ),
    MapBgmTableData(
        map     = 't0110',
        bgmId   = 180,
    ),
    MapBgmTableData(
        map     = 't0120',
        bgmId   = 180,
    ),
    MapBgmTableData(
        map     = 't0200',
        bgmId   = 150,
    ),
    MapBgmTableData(
        map     = 't0200',
        bgmId   = 150,
    ),
    MapBgmTableData(
        map     = 't0210',
        bgmId   = 150,
    ),
    MapBgmTableData(
        map     = 't0220',
        bgmId   = 150,
    ),
    MapBgmTableData(
        map     = 't0230',
        bgmId   = 150,
    ),
    MapBgmTableData(
        map     = 't0240',
        bgmId   = 150,
    ),
    MapBgmTableData(
        map     = 't0250',
        bgmId   = 150,
    ),
    MapBgmTableData(
        map     = 't0260',
        bgmId   = 150,
    ),
    MapBgmTableData(
        map     = 't0270',
        bgmId   = 150,
    ),
    MapBgmTableData(
        map     = 't0280',
        bgmId   = 150,
    ),
    MapBgmTableData(
        map     = 't0400',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 't0410',
        bgmId   = 505,
    ),
    MapBgmTableData(
        map     = 't1000',
        bgmId   = 181,
    ),
    MapBgmTableData(
        map     = 't1010',
        bgmId   = 181,
    ),
    MapBgmTableData(
        map     = 't1020',
        bgmId   = 181,
    ),
    MapBgmTableData(
        map     = 't1030',
        bgmId   = 181,
    ),
    MapBgmTableData(
        map     = 't1040',
        bgmId   = 181,
    ),
    MapBgmTableData(
        map     = 't1200',
        bgmId   = 181,
    ),
    MapBgmTableData(
        map     = 't1210',
        bgmId   = 181,
    ),
    MapBgmTableData(
        map     = 't1220',
        bgmId   = 181,
    ),
    MapBgmTableData(
        map     = 't1230',
        bgmId   = 181,
    ),
    MapBgmTableData(
        map     = 't1240',
        bgmId   = 181,
    ),
    MapBgmTableData(
        map     = 't1400',
        bgmId   = 181,
    ),
    MapBgmTableData(
        map     = 't1410',
        bgmId   = 181,
    ),
    MapBgmTableData(
        map     = 't1420',
        bgmId   = 181,
    ),
    MapBgmTableData(
        map     = 't1430',
        bgmId   = 181,
    ),
    MapBgmTableData(
        map     = 't2000',
        bgmId   = 157,
    ),
    MapBgmTableData(
        map     = 't2010',
        bgmId   = 157,
    ),
    MapBgmTableData(
        map     = 't2020',
        bgmId   = 157,
    ),
    MapBgmTableData(
        map     = 't2030',
        bgmId   = 157,
    ),
    MapBgmTableData(
        map     = 't2040',
        bgmId   = 157,
    ),
    MapBgmTableData(
        map     = 't2050',
        bgmId   = 157,
    ),
    MapBgmTableData(
        map     = 't2060',
        bgmId   = 157,
    ),
    MapBgmTableData(
        map     = 't2070',
        bgmId   = 157,
    ),
    MapBgmTableData(
        map     = 't2200',
        bgmId   = 515,
    ),
    MapBgmTableData(
        map     = 't3000',
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3010',
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3020',
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3021',
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3030',
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3200',
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3210',
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3220',
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3230',
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3240',
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3400',
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3410',
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3420',
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3430',
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3510',
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3520',
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3530',
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3550',
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3600',
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3610',
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3620',
        bgmId   = 184,
    ),
    MapBgmTableData(
        map     = 't3800',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 't4000',
        bgmId   = 182,
    ),
    MapBgmTableData(
        map     = 't4010',
        bgmId   = 182,
    ),
    MapBgmTableData(
        map     = 't4020',
        bgmId   = 182,
    ),
    MapBgmTableData(
        map     = 't4030',
        bgmId   = 182,
    ),
    MapBgmTableData(
        map     = 't4040',
        bgmId   = 182,
    ),
    MapBgmTableData(
        map     = 't4050',
        bgmId   = 182,
    ),
    MapBgmTableData(
        map     = 't4060',
        bgmId   = 160,
    ),
    MapBgmTableData(
        map     = 't4070',
        bgmId   = 182,
    ),
    MapBgmTableData(
        map     = 't4080',
        bgmId   = 182,
    ),
    MapBgmTableData(
        map     = 't9000',
        bgmId   = 104,
    ),
    MapBgmTableData(
        map     = 't9200',
        bgmId   = 102,
    ),
    MapBgmTableData(
        map     = 't5000',
        bgmId   = 170,
    ),
    MapBgmTableData(
        map     = 't5010',
        bgmId   = 170,
    ),
    MapBgmTableData(
        map     = 't5020',
        bgmId   = 170,
    ),
    MapBgmTableData(
        map     = 't5030',
        bgmId   = 170,
    ),
    MapBgmTableData(
        map     = 't5040',
        bgmId   = 170,
    ),
    MapBgmTableData(
        map     = 't5050',
        bgmId   = 170,
    ),
    MapBgmTableData(
        map     = 't5060',
        bgmId   = 170,
    ),
    MapBgmTableData(
        map     = 't6000',
        bgmId   = 177,
    ),
    MapBgmTableData(
        map     = 't6010',
        bgmId   = 177,
    ),
    MapBgmTableData(
        map     = 't6020',
        bgmId   = 177,
    ),
    MapBgmTableData(
        map     = 't6030',
        bgmId   = 177,
    ),
    MapBgmTableData(
        map     = 't6040',
        bgmId   = 177,
    ),
    MapBgmTableData(
        map     = 't7000',
        bgmId   = 176,
    ),
    MapBgmTableData(
        map     = 't7010',
        bgmId   = 176,
    ),
    MapBgmTableData(
        map     = 't7020',
        bgmId   = 176,
    ),
    MapBgmTableData(
        map     = 't7030',
        bgmId   = 176,
    ),
    MapBgmTableData(
        map     = 't7040',
        bgmId   = 176,
    ),
    MapBgmTableData(
        map     = 't7050',
        bgmId   = 176,
    ),
    MapBgmTableData(
        map     = 't7060',
        bgmId   = 176,
    ),
    MapBgmTableData(
        map     = 'c0000',
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0200',
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0210',
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0220',
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0230',
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0240',
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0250',
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0400',
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0410',
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0420',
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0430',
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0440',
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0450',
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0600',
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0610',
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0620',
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0630',
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0631',
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0640',
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0650',
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0800',
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0810',
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0820',
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c0830',
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c1000',
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c1010',
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c1020',
        bgmId   = 158,
    ),
    MapBgmTableData(
        map     = 'c1030',
        bgmId   = 502,
    ),
    MapBgmTableData(
        map     = 'c1080',
        bgmId   = 367,
    ),
    MapBgmTableData(
        map     = 'c1200',
        bgmId   = 160,
    ),
    MapBgmTableData(
        map     = 'c1210',
        bgmId   = 160,
    ),
    MapBgmTableData(
        map     = 'c1220',
        bgmId   = 160,
    ),
    MapBgmTableData(
        map     = 'c1230',
        bgmId   = 160,
    ),
    MapBgmTableData(
        map     = 'c1240',
        bgmId   = 160,
    ),
    MapBgmTableData(
        map     = 'c1250',
        bgmId   = 160,
    ),
    MapBgmTableData(
        map     = 'c2000',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'c2200',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'c2400',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'c2430',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'c3610',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'f0000',
        bgmId   = 166,
    ),
    MapBgmTableData(
        map     = 'f1000',
        bgmId   = 166,
    ),
    MapBgmTableData(
        map     = 'f1010',
        bgmId   = 166,
    ),
    MapBgmTableData(
        map     = 'f1020',
        bgmId   = 166,
    ),
    MapBgmTableData(
        map     = 'f3000',
        bgmId   = 174,
    ),
    MapBgmTableData(
        map     = 'f3010',
        bgmId   = 174,
    ),
    MapBgmTableData(
        map     = 'f3020',
        bgmId   = 174,
    ),
    MapBgmTableData(
        map     = 'f3030',
        bgmId   = 174,
    ),
    MapBgmTableData(
        map     = 'f4000',
        bgmId   = 713,
    ),
    MapBgmTableData(
        map     = 'f4010',
        bgmId   = 713,
    ),
    MapBgmTableData(
        map     = 'f4020',
        bgmId   = 713,
    ),
    MapBgmTableData(
        map     = 'f4030',
        bgmId   = 713,
    ),
    MapBgmTableData(
        map     = 'f4040',
        bgmId   = 713,
    ),
    MapBgmTableData(
        map     = 'f4050',
        bgmId   = 713,
    ),
    MapBgmTableData(
        map     = 'f4200',
        bgmId   = 713,
    ),
    MapBgmTableData(
        map     = 'f4400',
        bgmId   = 713,
    ),
    MapBgmTableData(
        map     = 'f4420',
        bgmId   = 713,
    ),
    MapBgmTableData(
        map     = 'f4430',
        bgmId   = 353,
    ),
    MapBgmTableData(
        map     = 'f4440',
        bgmId   = 353,
    ),
    MapBgmTableData(
        map     = 'f4450',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'f4460',
        bgmId   = 810,
    ),
    MapBgmTableData(
        map     = 'f4600',
        bgmId   = 713,
    ),
    MapBgmTableData(
        map     = 'f5000',
        bgmId   = 166,
    ),
    MapBgmTableData(
        map     = 'f5010',
        bgmId   = 166,
    ),
    MapBgmTableData(
        map     = 'f6000',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'r0000',
        bgmId   = 260,
    ),
    MapBgmTableData(
        map     = 'r0010',
        bgmId   = 260,
    ),
    MapBgmTableData(
        map     = 'r0090',
        bgmId   = 260,
    ),
    MapBgmTableData(
        map     = 'r0200',
        bgmId   = 260,
    ),
    MapBgmTableData(
        map     = 'r0210',
        bgmId   = 260,
    ),
    MapBgmTableData(
        map     = 'r0400',
        bgmId   = 263,
    ),
    MapBgmTableData(
        map     = 'r1000',
        bgmId   = 263,
    ),
    MapBgmTableData(
        map     = 'r1200',
        bgmId   = 263,
    ),
    MapBgmTableData(
        map     = 'r1210',
        bgmId   = 263,
    ),
    MapBgmTableData(
        map     = 'r1400',
        bgmId   = 253,
    ),
    MapBgmTableData(
        map     = 'r1410',
        bgmId   = 253,
    ),
    MapBgmTableData(
        map     = 'r2000',
        bgmId   = 260,
    ),
    MapBgmTableData(
        map     = 'r2200',
        bgmId   = 263,
    ),
    MapBgmTableData(
        map     = 'r2210',
        bgmId   = 263,
    ),
    MapBgmTableData(
        map     = 'r2220',
        bgmId   = 263,
    ),
    MapBgmTableData(
        map     = 'r2290',
        bgmId   = 263,
    ),
    MapBgmTableData(
        map     = 'r2400',
        bgmId   = 260,
    ),
    MapBgmTableData(
        map     = 'r2410',
        bgmId   = 260,
    ),
    MapBgmTableData(
        map     = 'r2420',
        bgmId   = 260,
    ),
    MapBgmTableData(
        map     = 'r2430',
        bgmId   = 155,
    ),
    MapBgmTableData(
        map     = 'r2600',
        bgmId   = 262,
    ),
    MapBgmTableData(
        map     = 'r2610',
        bgmId   = 262,
    ),
    MapBgmTableData(
        map     = 'r2800',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'r3000',
        bgmId   = 260,
    ),
    MapBgmTableData(
        map     = 'r3010',
        bgmId   = 260,
    ),
    MapBgmTableData(
        map     = 'r3090',
        bgmId   = 260,
    ),
    MapBgmTableData(
        map     = 'r3200',
        bgmId   = 263,
    ),
    MapBgmTableData(
        map     = 'r3210',
        bgmId   = 263,
    ),
    MapBgmTableData(
        map     = 'r3400',
        bgmId   = 252,
    ),
    MapBgmTableData(
        map     = 'r3410',
        bgmId   = 253,
    ),
    MapBgmTableData(
        map     = 'r3420',
        bgmId   = 252,
    ),
    MapBgmTableData(
        map     = 'r3430',
        bgmId   = 252,
    ),
    MapBgmTableData(
        map     = 'r3450',
        bgmId   = 252,
    ),
    MapBgmTableData(
        map     = 'r3500',
        bgmId   = 252,
    ),
    MapBgmTableData(
        map     = 'r3600',
        bgmId   = 351,
    ),
    MapBgmTableData(
        map     = 'r3690',
        bgmId   = 351,
    ),
    MapBgmTableData(
        map     = 'r4600',
        bgmId   = 260,
    ),
    MapBgmTableData(
        map     = 'r5000',
        bgmId   = 263,
    ),
    MapBgmTableData(
        map     = 'r5200',
        bgmId   = 263,
    ),
    MapBgmTableData(
        map     = 'r6000',
        bgmId   = 260,
    ),
    MapBgmTableData(
        map     = 'r7000',
        bgmId   = 263,
    ),
    MapBgmTableData(
        map     = 'r7010',
        bgmId   = 263,
    ),
    MapBgmTableData(
        map     = 'r7020',
        bgmId   = 155,
    ),
    MapBgmTableData(
        map     = 'r8000',
        bgmId   = 261,
    ),
    MapBgmTableData(
        map     = 'm0500',
        bgmId   = 369,
    ),
    MapBgmTableData(
        map     = 'm0510',
        bgmId   = 369,
    ),
    MapBgmTableData(
        map     = 'm0590',
        bgmId   = 369,
    ),
    MapBgmTableData(
        map     = 'm0600',
        bgmId   = 351,
    ),
    MapBgmTableData(
        map     = 'm0610',
        bgmId   = 366,
    ),
    MapBgmTableData(
        map     = 'm0620',
        bgmId   = 366,
    ),
    MapBgmTableData(
        map     = 'm0630',
        bgmId   = 366,
    ),
    MapBgmTableData(
        map     = 'm1000',
        bgmId   = 352,
    ),
    MapBgmTableData(
        map     = 'm1010',
        bgmId   = 352,
    ),
    MapBgmTableData(
        map     = 'm1020',
        bgmId   = 352,
    ),
    MapBgmTableData(
        map     = 'm1090',
        bgmId   = 352,
    ),
    MapBgmTableData(
        map     = 'm1200',
        bgmId   = 352,
    ),
    MapBgmTableData(
        map     = 'm1210',
        bgmId   = 352,
    ),
    MapBgmTableData(
        map     = 'm1300',
        bgmId   = 369,
    ),
    MapBgmTableData(
        map     = 'm1310',
        bgmId   = 369,
    ),
    MapBgmTableData(
        map     = 'm1320',
        bgmId   = 369,
    ),
    MapBgmTableData(
        map     = 'm1400',
        bgmId   = 353,
    ),
    MapBgmTableData(
        map     = 'm1410',
        bgmId   = 353,
    ),
    MapBgmTableData(
        map     = 'm1420',
        bgmId   = 353,
    ),
    MapBgmTableData(
        map     = 'm1430',
        bgmId   = 353,
    ),
    MapBgmTableData(
        map     = 'm1490',
        bgmId   = 351,
    ),
    MapBgmTableData(
        map     = 'm2000',
        bgmId   = 354,
    ),
    MapBgmTableData(
        map     = 'm2010',
        bgmId   = 354,
    ),
    MapBgmTableData(
        map     = 'm2200',
        bgmId   = 354,
    ),
    MapBgmTableData(
        map     = 'm2210',
        bgmId   = 354,
    ),
    MapBgmTableData(
        map     = 'm2250',
        bgmId   = 368,
    ),
    MapBgmTableData(
        map     = 'm2260',
        bgmId   = 368,
    ),
    MapBgmTableData(
        map     = 'm2410',
        bgmId   = 354,
    ),
    MapBgmTableData(
        map     = 'm2450',
        bgmId   = 368,
    ),
    MapBgmTableData(
        map     = 'm2460',
        bgmId   = 368,
    ),
    MapBgmTableData(
        map     = 'm2600',
        bgmId   = 354,
    ),
    MapBgmTableData(
        map     = 'm2610',
        bgmId   = 354,
    ),
    MapBgmTableData(
        map     = 'm2650',
        bgmId   = 368,
    ),
    MapBgmTableData(
        map     = 'm2660',
        bgmId   = 368,
    ),
    MapBgmTableData(
        map     = 'm2810',
        bgmId   = 354,
    ),
    MapBgmTableData(
        map     = 'm3000',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'm3040',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'm4004',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'm5000',
        bgmId   = 363,
    ),
    MapBgmTableData(
        map     = 'm5011',
        bgmId   = 363,
    ),
    MapBgmTableData(
        map     = 'm5051',
        bgmId   = 363,
    ),
    MapBgmTableData(
        map     = 'm5071',
        bgmId   = 363,
    ),
    MapBgmTableData(
        map     = 'm5010',
        bgmId   = 367,
    ),
    MapBgmTableData(
        map     = 'm5050',
        bgmId   = 367,
    ),
    MapBgmTableData(
        map     = 'm5020',
        bgmId   = 367,
    ),
    MapBgmTableData(
        map     = 'm5060',
        bgmId   = 367,
    ),
    MapBgmTableData(
        map     = 'm5030',
        bgmId   = 367,
    ),
    MapBgmTableData(
        map     = 'm5070',
        bgmId   = 367,
    ),
    MapBgmTableData(
        map     = 'm5500',
        bgmId   = 366,
    ),
    MapBgmTableData(
        map     = 'm5510',
        bgmId   = 365,
    ),
    MapBgmTableData(
        map     = 'm5520',
        bgmId   = 365,
    ),
    MapBgmTableData(
        map     = 'm5540',
        bgmId   = 365,
    ),
    MapBgmTableData(
        map     = 'm5550',
        bgmId   = 365,
    ),
    MapBgmTableData(
        map     = 'm5560',
        bgmId   = 365,
    ),
    MapBgmTableData(
        map     = 'm5570',
        bgmId   = 365,
    ),
    MapBgmTableData(
        map     = 'm5580',
        bgmId   = 365,
    ),
    MapBgmTableData(
        map     = 'm5590',
        bgmId   = 365,
    ),
    MapBgmTableData(
        map     = 'm6000',
        bgmId   = 467,
    ),
    MapBgmTableData(
        map     = 'm6010',
        bgmId   = 467,
    ),
    MapBgmTableData(
        map     = 'm6020',
        bgmId   = 467,
    ),
    MapBgmTableData(
        map     = 'm6030',
        bgmId   = 467,
    ),
    MapBgmTableData(
        map     = 'm6040',
        bgmId   = 467,
    ),
    MapBgmTableData(
        map     = 'm6050',
        bgmId   = 467,
    ),
    MapBgmTableData(
        map     = 'm6090',
        bgmId   = 467,
    ),
    MapBgmTableData(
        map     = 'm6500',
        bgmId   = 356,
    ),
    MapBgmTableData(
        map     = 'm6510',
        bgmId   = 356,
    ),
    MapBgmTableData(
        map     = 'm7000',
        bgmId   = 714,
    ),
    MapBgmTableData(
        map     = 'm7010',
        bgmId   = 714,
    ),
    MapBgmTableData(
        map     = 'm7020',
        bgmId   = 714,
    ),
    MapBgmTableData(
        map     = 'm7400',
        bgmId   = 913,
    ),
    MapBgmTableData(
        map     = 'm7410',
        bgmId   = 913,
    ),
    MapBgmTableData(
        map     = 'm7420',
        bgmId   = 913,
    ),
    MapBgmTableData(
        map     = 'm7430',
        bgmId   = 913,
    ),
    MapBgmTableData(
        map     = 'm7600',
        bgmId   = 360,
    ),
    MapBgmTableData(
        map     = 'm7610',
        bgmId   = 360,
    ),
    MapBgmTableData(
        map     = 'm7620',
        bgmId   = 360,
    ),
    MapBgmTableData(
        map     = 'm8000',
        bgmId   = 371,
    ),
    MapBgmTableData(
        map     = 'm8010',
        bgmId   = 371,
    ),
    MapBgmTableData(
        map     = 'm8100',
        bgmId   = 371,
    ),
    MapBgmTableData(
        map     = 'm8110',
        bgmId   = 371,
    ),
    MapBgmTableData(
        map     = 'm8200',
        bgmId   = 371,
    ),
    MapBgmTableData(
        map     = 'm8210',
        bgmId   = 371,
    ),
    MapBgmTableData(
        map     = 'm8300',
        bgmId   = 371,
    ),
    MapBgmTableData(
        map     = 'm8310',
        bgmId   = 371,
    ),
    MapBgmTableData(
        map     = 'm8400',
        bgmId   = 371,
    ),
    MapBgmTableData(
        map     = 'm8410',
        bgmId   = 371,
    ),
    MapBgmTableData(
        map     = 'm9000',
        bgmId   = 372,
    ),
    MapBgmTableData(
        map     = 'm9001',
        bgmId   = 372,
    ),
    MapBgmTableData(
        map     = 'm9002',
        bgmId   = 912,
    ),
    MapBgmTableData(
        map     = 'm9010',
        bgmId   = 372,
    ),
    MapBgmTableData(
        map     = 'm9011',
        bgmId   = 372,
    ),
    MapBgmTableData(
        map     = 'm9020',
        bgmId   = 372,
    ),
    MapBgmTableData(
        map     = 'm9021',
        bgmId   = 372,
    ),
    MapBgmTableData(
        map     = 'm9030',
        bgmId   = 372,
    ),
    MapBgmTableData(
        map     = 'm9031',
        bgmId   = 372,
    ),
    MapBgmTableData(
        map     = 'm9040',
        bgmId   = 372,
    ),
    MapBgmTableData(
        map     = 'm9041',
        bgmId   = 372,
    ),
    MapBgmTableData(
        map     = 'm9050',
        bgmId   = 715,
    ),
    MapBgmTableData(
        map     = 'm9051',
        bgmId   = 715,
    ),
    MapBgmTableData(
        map     = 'm9060',
        bgmId   = 715,
    ),
    MapBgmTableData(
        map     = 'm9061',
        bgmId   = 715,
    ),
    MapBgmTableData(
        map     = 'm9100',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'm9101',
        bgmId   = 715,
    ),
    MapBgmTableData(
        map     = 'e0000',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'e0010',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'e0110',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'e0200',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'e0300',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'e0400',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'e0500',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'e0600',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'e0610',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'e0700',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'e0800',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'e0900',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'v0000',
        bgmId   = 165,
    ),
    MapBgmTableData(
        map     = 'v0010',
        bgmId   = 165,
    ),
    MapBgmTableData(
        map     = 'v0020',
        bgmId   = 165,
    ),
    MapBgmTableData(
        map     = 'v0030',
        bgmId   = 165,
    ),
    MapBgmTableData(
        map     = 'v0040',
        bgmId   = 165,
    ),
    MapBgmTableData(
        map     = 'v0050',
        bgmId   = 165,
    ),
    MapBgmTableData(
        map     = 'v0400',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'v2000',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'v2010',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'v3000',
        bgmId   = 173,
    ),
    MapBgmTableData(
        map     = 'v3010',
        bgmId   = 173,
    ),
    MapBgmTableData(
        map     = 'v3020',
        bgmId   = 173,
    ),
    MapBgmTableData(
        map     = 'v3030',
        bgmId   = 173,
    ),
    MapBgmTableData(
        map     = 'v3090',
        bgmId   = 173,
    ),
    MapBgmTableData(
        map     = 'v5000',
        bgmId   = 911,
    ),
    MapBgmTableData(
        map     = 'v5090',
        bgmId   = 911,
    ),
    MapBgmTableData(
        map     = 'v6000',
        bgmId   = 165,
    ),
    MapBgmTableData(
        map     = 'v6090',
        bgmId   = 536,
    ),
    MapBgmTableData(
        map     = 'v7000',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'v7090',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'v8000',
        bgmId   = 502,
    ),
    MapBgmTableData(
        map     = 'v8010',
        bgmId   = 502,
    ),
    MapBgmTableData(
        map     = 'v8020',
        bgmId   = 502,
    ),
    MapBgmTableData(
        map     = 'v8090',
        bgmId   = 502,
    ),
    MapBgmTableData(
        map     = 'v4000',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'v4010',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'v4020',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'v4030',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'v4040',
        bgmId   = 2,
    ),
    MapBgmTableData(
        map     = 'v4200',
        bgmId   = 2,
    ),
]

if __name__ == '__main__':
    DataTable.create('t_mapbgm.tbl', *entries)
```