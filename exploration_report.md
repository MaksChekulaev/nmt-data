## 1. Files, rows, columns
- 2022: Odata2022File.csv | rows=234,104 | raw columns=29 | unique outid=234,104
- 2023: Odata2023File.csv | rows=288,935 | raw columns=59 | unique outid=288,935
- 2024: Odata2024File.csv | rows=312,508 | raw columns=73 | unique outid=312,508
- 2025: Odata2025File.csv | rows=317,091 | raw columns=75 | unique outid=317,091
- 2026: Odata2026File.csv | rows=359,981 | raw columns=75 | unique outid=359,981

Columns vs 2026 -> 2022: only in 2022: ['AREANAME', 'Block1', 'Block1Ball', 'Block1Ball100', 'Block2', 'Block2Ball', 'Block2Ball100', 'Block3', 'Block3Ball', 'Block3Ball100', 'EONAME', 'OUTID', 'TERNAME', 'TestStatus'] ; missing from 2022: ['AreaName', 'BioBlock', 'BioBlockBall', 'BioBlockBall100', 'BioBlockLang', 'BioBlockStatus', 'ChemBlock', 'ChemBlockBall', 'ChemBlockBall100', 'ChemBlockLang', 'ChemBlockStatus', 'DeuBlock', 'DeuBlockBall', 'DeuBlockBall100', 'DeuBlockStatus', 'EOEdrpou', 'EOName', 'EOedeboid', 'EngBlock', 'EngBlockBall', 'EngBlockBall100', 'EngBlockStatus', 'FraBlock', 'FraBlockBall', 'FraBlockBall100', 'FraBlockStatus', 'GeoBlock', 'GeoBlockBall', 'GeoBlockBall100', 'GeoBlockLang', 'GeoBlockStatus', 'HistBlock', 'HistBlockBall', 'HistBlockBall100', 'HistBlockLang', 'HistBlockStatus', 'MathBlock', 'MathBlockBall', 'MathBlockBall100', 'MathBlockLang', 'MathBlockStatus', 'PhysBlock', 'PhysBlockBall', 'PhysBlockBall100', 'PhysBlockLang', 'PhysBlockStatus', 'SpaBlock', 'SpaBlockBall', 'SpaBlockBall100', 'SpaBlockStatus', 'TerName', 'UkrBlock', 'UkrBlockBall', 'UkrBlockBall100', 'UkrBlockStatus', 'UkrLitBlock', 'UkrLitBlockBall', 'UkrLitBlockBall100', 'UkrLitBlockStatus', 'outid']

Columns vs 2026 -> 2023: only in 2023: [] ; missing from 2023: ['BioBlockLang', 'ChemBlockLang', 'EOEdrpou', 'EOedeboid', 'GeoBlock', 'GeoBlockBall', 'GeoBlockBall100', 'GeoBlockLang', 'GeoBlockStatus', 'HistBlockLang', 'MathBlockLang', 'PhysBlockLang', 'UkrLitBlock', 'UkrLitBlockBall', 'UkrLitBlockBall100', 'UkrLitBlockStatus']

Columns vs 2026 -> 2024: only in 2024: [] ; missing from 2024: ['EOEdrpou', 'EOedeboid']

Columns vs 2026 -> 2025: only in 2025: [] ; missing from 2025: []

2026 raw columns: ['outid', 'Birth', 'SexTypeName', 'RegName', 'AreaName', 'TerName', 'RegTypeName', 'TerTypeName', 'EOName', 'EOTypeName', 'EORegName', 'EOAreaName', 'EOTerName', 'EOParent', 'EOEdrpou', 'EOedeboid', 'Test', 'TestDate', 'UkrBlock', 'UkrBlockStatus', 'UkrBlockBall100', 'UkrBlockBall', 'HistBlock', 'HistBlockLang', 'HistBlockStatus', 'HistBlockBall100', 'HistBlockBall', 'MathBlock', 'MathBlockLang', 'MathBlockStatus', 'MathBlockBall100', 'MathBlockBall', 'PhysBlock', 'PhysBlockLang', 'PhysBlockStatus', 'PhysBlockBall100', 'PhysBlockBall', 'ChemBlock', 'ChemBlockLang', 'ChemBlockStatus', 'ChemBlockBall100', 'ChemBlockBall', 'BioBlock', 'BioBlockLang', 'BioBlockStatus', 'BioBlockBall100', 'BioBlockBall', 'GeoBlock', 'GeoBlockLang', 'GeoBlockStatus', 'GeoBlockBall100', 'GeoBlockBall', 'EngBlock', 'EngBlockStatus', 'EngBlockBall100', 'EngBlockBall', 'FraBlock', 'FraBlockStatus', 'FraBlockBall100', 'FraBlockBall', 'DeuBlock', 'DeuBlockStatus', 'DeuBlockBall100', 'DeuBlockBall', 'SpaBlock', 'SpaBlockStatus', 'SpaBlockBall100', 'SpaBlockBall', 'UkrLitBlock', 'UkrLitBlockStatus', 'UkrLitBlockBall100', 'UkrLitBlockBall', 'PTRegName', 'PTAreaName', 'PTTerName']

## 2. Data quality
Unique Test values: {2022: ['НМТ'], 2023: ['НМТ'], 2024: ['НМТ'], 2025: ['НМТ'], 2026: ['НМТ']}
Unique RegTypeName / TerTypeName (2026): ['Випускник загальноосвітнього навчального закладу 2026 року', 'Випускник минулих років', 'Установа виконання покарань'] ['місто', 'селище, село', 'інша країна']
Birth range: {2022: (np.int64(1952), np.int64(2009)), 2023: (np.int64(1953), np.int64(2010)), 2024: (np.int64(1954), np.int64(2010)), 2025: (np.int64(1952), np.int64(2011)), 2026: (np.int64(1953), np.int64(2012))}

### 2022 status values
exact unique values: ['Анульовано', 'Зараховано', 'Не з’явився']
status/score inconsistencies (pass w/o score, fail with nonzero score): 0
missing in key demographic cols: {'outid': 0, 'Birth': 0, 'SexTypeName': 0, 'RegTypeName': 0, 'TerTypeName': 0}
duplicate outid rows: 0

### 2023 status values
exact unique values: ['nan', 'Анульовано', 'Зараховано', 'Не з’явився', 'Не подолав поріг']
                  UkrBlockStatus  HistBlockStatus  MathBlockStatus  PhysBlockStatus  ChemBlockStatus  BioBlockStatus  EngBlockStatus  FraBlockStatus  DeuBlockStatus  SpaBlockStatus
Анульовано                    91               41               91                3                2               7              38               0               0               0
Зараховано                267871           140844           256741             5036             3206           35944           79814             272            1889             146
Не з’явився                20716            10730            20716              573              228            3485            5267              38             365              30
Не подолав поріг             257              224            11387              218               12              65             433               1              24               0
NaN                            0           137096                0           283105           285487          249434          203383          288624          286657          288759
status/score inconsistencies (pass w/o score, fail with nonzero score): 0
missing in key demographic cols: {'outid': 0, 'Birth': 0, 'SexTypeName': 0, 'RegTypeName': 0, 'TerTypeName': 0}
duplicate outid rows: 0

### 2024 status values
exact unique values: ['nan', 'Анульовано', 'Зараховано', 'Не з’явився', 'Не подолав поріг']
                  UkrBlockStatus  HistBlockStatus  MathBlockStatus  PhysBlockStatus  ChemBlockStatus  BioBlockStatus  GeoBlockStatus  EngBlockStatus  FraBlockStatus  DeuBlockStatus  SpaBlockStatus  UkrLitBlockStatus
Анульовано                    42               42               42                0                1               6               8              22               0               1               0                  4
Зараховано                282152           282866           247156             6962             3009           53769           59816          110352             270            2832             136              41245
Не з’явився                29096            29275            29096             1159              262            6037            8986            7765              53             560              34               4419
Не подолав поріг            1218              325            36214              791              261             196             101            2240               5              49               7               1150
NaN                            0                0                0           303596           308975          252500          243597          192129          312180          309066          312331             265690
status/score inconsistencies (pass w/o score, fail with nonzero score): 0
missing in key demographic cols: {'outid': 0, 'Birth': 0, 'SexTypeName': 0, 'RegTypeName': 0, 'TerTypeName': 0}
duplicate outid rows: 0

### 2025 status values
exact unique values: ['nan', 'Анульовано', 'Зараховано', 'Не з’явився(лася)', 'Не подолав поріг']
                   UkrBlockStatus  HistBlockStatus  MathBlockStatus  PhysBlockStatus  ChemBlockStatus  BioBlockStatus  GeoBlockStatus  EngBlockStatus  FraBlockStatus  DeuBlockStatus  SpaBlockStatus  UkrLitBlockStatus
Анульовано                     34               34               34                0                1               5               3              16               0               3               0                  6
Зараховано                 288514           289129           255232             7202             2455           57328           65915          106323             258            3087             129              42024
Не з’явився(лася)           27395            27465            27395             1001              301            6139            8579            6872              53             508              44               3968
Не подолав поріг             1148              463            34430              841              161              55              45            2570              12              44               5               1138
NaN                             0                0                0           308047           314173          253564          242549          201310          316768          313449          316913             269955
status/score inconsistencies (pass w/o score, fail with nonzero score): 0
missing in key demographic cols: {'outid': 0, 'Birth': 0, 'SexTypeName': 0, 'RegTypeName': 0, 'TerTypeName': 0}
duplicate outid rows: 0

### 2026 status values
exact unique values: ['nan', 'Анульовано', 'Зараховано', 'Не з’явився(лася)', 'Не подолав поріг']
                   UkrBlockStatus  HistBlockStatus  MathBlockStatus  PhysBlockStatus  ChemBlockStatus  BioBlockStatus  GeoBlockStatus  EngBlockStatus  FraBlockStatus  DeuBlockStatus  SpaBlockStatus  UkrLitBlockStatus
Анульовано                     28               28               28                1                0               4               8               9               0               1               0                  5
Зараховано                 323202           328071           289531             9023             2536           69240          101842          103936             257            3338             139              34006
Не з’явився(лася)           30534            30599            30534             1127              271            6866           10612            7207              79             647              72               3718
Не подолав поріг             6217             1283            39888             1229              235             121              52            1958               6              31              11               1394
NaN                             0                0                0           348601           356939          283750          247467          246871          359639          355964          359759             320858
status/score inconsistencies (pass w/o score, fail with nonzero score): 0
missing in key demographic cols: {'outid': 0, 'Birth': 0, 'SexTypeName': 0, 'RegTypeName': 0, 'TerTypeName': 0}
duplicate outid rows: 0

2022 block names: {1: ['Українська мова'], 2: ['Історія України'], 3: ['Математика']}
2023 Hist status: {'Зараховано': 140844, nan: 137096, 'Не з’явився': 10730, 'Не подолав поріг': 224, 'Анульовано': 41}

## 3. Elective summary (2024-2026)

### 2024
Subject    Sat  Passed  Failed  NoShow  PassPct  FailPct  Med_incl0  P25_incl0  P75_incl0  Med_pass  P25_pass  P75_pass  Pct160_pass
    Eng 112592  110352    2240    7765     98.0      2.0      149.0      137.0      159.0     149.0     137.0     159.0         23.8
    Geo  59917   59816     101    8986     99.8      0.2      144.0      138.0      148.0     144.0     138.0     148.0          5.0
    Bio  53965   53769     196    6037     99.6      0.4      144.0      136.0      150.0     144.0     136.0     150.0         13.8
 UkrLit  42395   41245    1150    4419     97.3      2.7      136.0      120.0      145.0     136.0     125.0     145.0         10.7
   Phys   7753    6962     791    1159     89.8     10.2      131.0      109.0      145.0     134.0     118.0     146.5         12.7
   Chem   3270    3009     261     262     92.0      8.0      135.0      116.0      148.0     138.0     124.0     149.0         16.2
    Deu   2881    2832      49     560     98.3      1.7      151.0      143.0      162.0     152.0     143.0     162.0         27.3
    Fra    275     270       5      53     98.2      1.8      149.0      140.0      156.0     149.0     140.0     157.0         20.4
    Spa    143     136       7      34     95.1      4.9      149.0      131.0      157.0     150.0     134.0     159.0         22.8

### 2025
Subject    Sat  Passed  Failed  NoShow  PassPct  FailPct  Med_incl0  P25_incl0  P75_incl0  Med_pass  P25_pass  P75_pass  Pct160_pass
    Eng 108893  106323    2570    6872     97.6      2.4      148.0      134.0      157.0     148.0     134.0     157.0         21.0
    Geo  65960   65915      45    8579     99.9      0.1      142.0      136.0      147.0     142.0     136.0     147.0          5.5
    Bio  57383   57328      55    6139     99.9      0.1      146.0      140.0      152.0     146.0     140.0     152.0         14.5
 UkrLit  43162   42024    1138    3968     97.4      2.6      136.0      120.0      148.0     136.0     125.0     148.0         13.8
   Phys   8043    7202     841    1001     89.5     10.5      131.0      109.0      147.0     134.0     118.0     147.0         12.2
    Deu   3131    3087      44     508     98.6      1.4      153.0      147.0      166.0     153.0     147.0     166.0         33.8
   Chem   2616    2455     161     301     93.8      6.2      138.0      124.0      149.0     138.0     124.0     150.0         16.0
    Fra    270     258      12      53     95.6      4.4      150.0      137.0      159.0     151.0     140.0     159.0         22.5
    Spa    134     129       5      44     96.3      3.7      150.5      137.0      162.0     151.0     140.0     162.0         31.8

### 2026
Subject    Sat  Passed  Failed  NoShow  PassPct  FailPct  Med_incl0  P25_incl0  P75_incl0  Med_pass  P25_pass  P75_pass  Pct160_pass
    Eng 105894  103936    1958    7207     98.2      1.8      150.0      137.0      162.0     150.0     140.0     162.0         28.4
    Geo 101894  101842      52   10612     99.9      0.1      144.0      138.0      149.0     144.0     138.0     149.0          6.8
    Bio  69361   69240     121    6866     99.8      0.2      144.0      136.0      149.0     144.0     136.0     149.0         10.8
 UkrLit  35400   34006    1394    3718     96.1      3.9      136.0      120.0      148.0     136.0     120.0     148.0         15.1
   Phys  10252    9023    1229    1127     88.0     12.0      131.0      109.0      148.0     134.0     118.0     149.0         14.6
    Deu   3369    3338      31     647     99.1      0.9      155.0      148.0      166.0     155.0     148.0     166.0         33.7
   Chem   2771    2536     235     271     91.5      8.5      137.0      118.0      150.0     140.0     118.0     151.0         19.0
    Fra    263     257       6      79     97.7      2.3      151.0      143.0      162.0     151.0     143.0     162.0         28.8
    Spa    150     139      11      72     92.7      7.3      149.0      125.0      162.0     150.0     132.5     162.0         28.1

### All
Subject    Sat  Passed  Failed  NoShow  PassPct  FailPct  Med_incl0  P25_incl0  P75_incl0  Med_pass  P25_pass  P75_pass  Pct160_pass
    Eng 327379  320611    6768   21844     97.9      2.1      149.0      137.0      159.0     149.0     137.0     159.0         24.3
    Geo 227771  227573     198   28177     99.9      0.1      144.0      136.0      148.0     144.0     138.0     148.0          6.0
    Bio 180709  180337     372   19042     99.8      0.2      145.0      138.0      150.0     145.0     138.0     150.0         12.9
 UkrLit 120957  117275    3682   12105     97.0      3.0      136.0      120.0      146.0     136.0     125.0     148.0         13.1
   Phys  26048   23187    2861    3287     89.0     11.0      131.0      109.0      147.0     134.0     118.0     148.0         13.3
    Deu   9381    9257     124    1715     98.7      1.3      153.0      147.0      166.0     153.0     147.0     166.0         31.8
   Chem   8657    8000     657     834     92.4      7.6      135.0      116.0      149.0     138.0     124.0     150.0         17.0
    Fra    808     785      23     185     97.2      2.8      150.0      140.0      159.0     151.0     140.0     159.0         23.8
    Spa    427     404      23     150     94.6      5.4      150.0      131.0      162.0     150.0     134.0     162.0         27.5

## 4. Mandatory-subject score distributions (2024-2026, Зараховано only)

### 2024
Subject    Sat  FailPct  mean   p10   p25   med   p75   p90  lt130  b130_159  ge160
    Ukr 283370      0.4 146.8 125.0 138.0 145.0 156.0 170.0   10.1      70.2   19.7
   Hist 283191      0.1 143.2 127.0 134.0 141.0 148.0 166.0   10.8      77.0   12.2
   Math 283370     12.8 132.5 108.0 115.0 134.0 147.0 155.0   39.8      51.9    8.3
All three mandatory passed: 246158 of 312,508
Correlation Ukr/Hist/Math:
                   UkrBlockBall100  HistBlockBall100  MathBlockBall100
UkrBlockBall100              1.00              0.63              0.62
HistBlockBall100             0.63              1.00              0.56
MathBlockBall100             0.62              0.56              1.00
Humanities avg (Ukr+Hist)/2 quantiles: {0.1: 131.5, 0.25: 138.0, 0.5: 144.0, 0.75: 153.0, 0.9: 166.5}
Candidate bucket sizes:
 Mid-range (130-159)               100813
Other mixed                        85310
Strong humanities / mid Math       22718
Struggling (<130)                  15287
All-rounder 160+                   14794
Strong Math / lower humanities      5702
Strong humanities / weak Math       1534

### 2025
Subject    Sat  FailPct  mean   p10   p25   med   p75   p90  lt130  b130_159  ge160
    Ukr 289662      0.4 146.3 131.0 138.0 144.0 154.0 167.0    9.2      73.2   17.6
   Hist 289592      0.2 141.6 127.0 134.0 141.0 147.0 160.0   13.4      76.3   10.3
   Math 289662     11.9 132.3 108.0 115.0 134.0 147.0 155.0   40.1      51.9    8.0
All three mandatory passed: 254146 of 317,091
Correlation Ukr/Hist/Math:
                   UkrBlockBall100  HistBlockBall100  MathBlockBall100
UkrBlockBall100              1.00              0.64              0.61
HistBlockBall100             0.64              1.00              0.55
MathBlockBall100             0.61              0.55              1.00
Humanities avg (Ukr+Hist)/2 quantiles: {0.1: 130.5, 0.25: 137.0, 0.5: 143.0, 0.75: 151.5, 0.9: 164.0}
Candidate bucket sizes:
 Mid-range (130-159)               107719
Other mixed                        88077
Strong humanities / mid Math       19446
Struggling (<130)                  17317
All-rounder 160+                   13665
Strong Math / lower humanities      6717
Strong humanities / weak Math       1205

### 2026
Subject    Sat  FailPct  mean   p10   p25   med   p75   p90  lt130  b130_159  ge160
    Ukr 329419      1.9 142.0 120.0 134.0 142.0 150.0 163.0   16.8      68.7   14.5
   Hist 329354      0.4 141.1 125.0 132.0 141.0 147.0 160.0   14.0      75.2   10.8
   Math 329419     12.1 131.9 108.0 115.0 134.0 145.0 155.0   40.2      52.5    7.3
All three mandatory passed: 284572 of 359,981
Correlation Ukr/Hist/Math:
                   UkrBlockBall100  HistBlockBall100  MathBlockBall100
UkrBlockBall100              1.00              0.61              0.60
HistBlockBall100             0.61              1.00              0.55
MathBlockBall100             0.60              0.55              1.00
Humanities avg (Ukr+Hist)/2 quantiles: {0.1: 126.0, 0.25: 134.0, 0.5: 141.5, 0.75: 150.0, 0.9: 163.0}
Candidate bucket sizes:
 Mid-range (130-159)               118427
Other mixed                        91866
Struggling (<130)                  31274
Strong humanities / mid Math       20870
All-rounder 160+                   13932
Strong Math / lower humanities      7144
Strong humanities / weak Math       1059

## 5. No-show rates (Укр блок, усі зареєстровані)

| Year | Registered | No-Show | All % | Current-year % | Past-year % |
|------|-----------|---------|-------|----------------|-------------|
| 2022 | 234,104   | 20,030  |  8.6% |  6.6%          | 14.7%       |
| 2023 | 288,935   | 20,716  |  7.2% |  4.3%          | 19.4%       |
| 2024 | 312,508   | 29,096  |  9.3% |  4.1%          | 24.8%       |
| 2025 | 317,091   | 27,395  |  8.6% |  3.3%          | 24.3%       |
| 2026 | 359,981   | 30,534  |  8.5% |  2.7%          | 22.2%       |

Неявка серед випускників минулих років у 5–8 разів вища, ніж серед випускників поточного року.

У 2026 році в 24 із 27 країн показник неявки перевищував рівень в Україні (8,0%).

## 6. Electives taken per student (2024-2026)
2024 electives sat per student: {0: 29317, 1: 283191}
2025 electives sat per student: {0: 27499, 1: 289592}
2026 electives sat per student: {0: 30627, 1: 329354}