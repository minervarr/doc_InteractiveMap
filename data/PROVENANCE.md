# Data provenance

Pinned snapshot for the Equal Earth Atlas. Raw files under `data/raw/` are
sources of truth: never edit, never regenerate in place. Refresh is an
explicit step; the app never touches the network.

Snapshot date: **2026-11-20**  
World Bank API `lastupdated`: **2026-11-11**

## 1. Geometry — Natural Earth

| | |
|---|---|
| Dataset | `ne_110m_admin_0_countries` |
| Publisher | Natural Earth (naturalearthdata.com) |
| Version | v5.1.2 |
| Tag commit | `f1890d9f152c896d250a77557a5751a93d494776` |
| URL | `https://raw.githubusercontent.com/nvkelso/natural-earth-vector/f1890d9f152c896d250a77557a5751a93d494776/geojson/ne_110m_admin_0_countries.geojson` |
| Licence | Public domain |
| Size | 838,726 bytes |
| SHA-256 | `6866c877d39cba9c357620878839b336d569f8c662d3cfab4cb1dbe2d39c977f` |
| Contents | 177 features, 289 rings, 10,654 vertices |
| CRS | OGC:CRS84 (lon/lat, WGS84) |

## 2. Indicators — World Bank

| | |
|---|---|
| Publisher | World Bank Open Data |
| Endpoint | `https://api.worldbank.org/v2/country/all/indicator/<CODE>?format=json&per_page=400&mrnev=1` |
| Query semantics | `mrnev=1` = most recent non-null value per economy |
| Licence | CC BY 4.0 |
| Files | 29 |
| Total size | 1,605,924 bytes |

Coverage below is NE countries with a non-null value, after the
`KOS` → `XKX` override (i.e. what the app will actually show).

| Indicator | Description | Values | NE coverage | Latest year | SHA-256 |
|---|---|---:|---:|---:|---|
| `AG.LND.TOTL.K2` | Land area (sq. km) | 261 | 169/177 | 2024 | `7df1b39aa49abb51…` |
| `AG.SRF.TOTL.K2` | Surface area (sq. km) | 261 | 169/177 | 2024 | `d5f28e028000f60e…` |
| `BX.KLT.DINV.WD.GD.ZS` | Foreign direct investment, net inflows (% of GDP) | 248 | 167/177 | 2025 | `16e1955039b71b38…` |
| `EG.ELC.ACCS.ZS` | Access to electricity (% of population) | 261 | 170/177 | 2024 | `ffec90dd8f511556…` |
| `EN.ATM.PM25.MC.M3` | PM2.5 air pollution, mean annual exposure (micrograms per cubic meter) | 245 | 168/177 | 2023 | `4020f13c664eadf8…` |
| `EN.GHG.CO2.PC.CE.AR5` | Carbon dioxide (CO2) emissions excluding LULUCF per capita (t CO2e/capita) | 248 | 165/177 | 2024 | `b5049e7c20ebbc42…` |
| `GC.DOD.TOTL.GD.ZS` | Central government debt, total (% of GDP) | 120 | 93/177 | 2024 | `dfa5b9daf8558eea…` |
| `IT.NET.USER.ZS` | Individuals using the Internet (% of population) | 242 | 170/177 | 2024 | `faf2cdbe2d1a9cd6…` |
| `MS.MIL.XPND.GD.ZS` | Military expenditure (% of GDP) | 210 | 160/177 | 2025 | `a2d9e077a60dcc59…` |
| `NY.GDP.MKTP.CD` | GDP (current US$) | 259 | 169/177 | 2025 | `16fd0193be54af91…` |
| `NY.GDP.MKTP.PP.CD` | GDP, PPP (current international $) | 248 | 167/177 | 2025 | `742acb7fea695f4a…` |
| `NY.GDP.PCAP.CD` | GDP per capita (current US$) | 259 | 169/177 | 2025 | `3361cac9ac8c0f13…` |
| `NY.GDP.PCAP.PP.CD` | GDP per capita, PPP (current international $) | 248 | 167/177 | 2025 | `e926971fe079444c…` |
| `SE.XPD.TOTL.GD.ZS` | Government expenditure on education, total (% of GDP) | 247 | 165/177 | 2023 | `5085c90f7a1c0f9b…` |
| `SH.XPD.CHEX.GD.ZS` | Current health expenditure (% of GDP) | 238 | 165/177 | 2023 | `69450185ad97e610…` |
| `SI.POV.GINI` | Gini index | 171 | 154/177 | 2023 | `b13180436976ef4f…` |
| `SL.TLF.CACT.ZS` | Labor force participation rate, total (% of total population ages 15+) (modeled ILO estimate) | 232 | 168/177 | 2025 | `e93f2ba58716143b…` |
| `SL.UEM.TOTL.ZS` | Unemployment, total (% of total labor force) (modeled ILO estimate) | 232 | 168/177 | 2025 | `f4893c7f71ca792c…` |
| `SP.DYN.CBRT.IN` | Birth rate, crude (per 1,000 people) | 262 | 170/177 | 2024 | `8bb542ecf67639d4…` |
| `SP.DYN.CDRT.IN` | Death rate, crude (per 1,000 people) | 262 | 170/177 | 2024 | `238b5df397b0d430…` |
| `SP.DYN.IMRT.IN` | Mortality rate, infant (per 1,000 live births) | 241 | 167/177 | 2024 | `26e746941826e136…` |
| `SP.DYN.LE00.IN` | Life expectancy at birth, total (years) | 262 | 170/177 | 2024 | `919b3ad4ef4e547d…` |
| `SP.DYN.TFRT.IN` | Fertility rate, total (births per woman) | 262 | 170/177 | 2024 | `7fedb84b3508065c…` |
| `SP.POP.0014.TO.ZS` | Population ages 0-14 (% of total population) | 262 | 170/177 | 2025 | `5e18a947cf03c9f8…` |
| `SP.POP.65UP.TO.ZS` | Population ages 65 and above (% of total population) | 262 | 170/177 | 2025 | `e32e487e84c59ec9…` |
| `SP.POP.GROW` | Population growth (annual %) | 262 | 170/177 | 2025 | `d0e762f482d7eb4c…` |
| `SP.POP.TOTL.FE.ZS` | Population, female (% of total population) | 262 | 170/177 | 2025 | `a740434ea32cbccf…` |
| `SP.POP.TOTL` | Population, total | 262 | 170/177 | 2025 | `0ec9b9de4d08d163…` |
| `SP.URB.TOTL.IN.ZS` | Urban population (% of total population) | 262 | 170/177 | 2025 | `997e7dd2c71626d4…` |

Full SHA-256 values:

```
7df1b39aa49abb5172fea3d3e752a5b48adf5a49545654df82cd1e8d4741edc5  data/raw/wb_AG.LND.TOTL.K2.json
d5f28e028000f60e0f742b61bc0742ea7437736f8e7ab0009d7e0f563ed1d11d  data/raw/wb_AG.SRF.TOTL.K2.json
16e1955039b71b38fa4434570ba505d3dd6403b990c4186f24b61ca1499d0104  data/raw/wb_BX.KLT.DINV.WD.GD.ZS.json
ffec90dd8f51155608d3a83d1ea054566a630942871fb48e811b69f85ec83ff0  data/raw/wb_EG.ELC.ACCS.ZS.json
4020f13c664eadf8510041567dd0e41ffa74f440d66b68e15004174525c21313  data/raw/wb_EN.ATM.PM25.MC.M3.json
b5049e7c20ebbc421695b4d7d58504ba6f0ecf31131749a09137edc109bbe3e4  data/raw/wb_EN.GHG.CO2.PC.CE.AR5.json
dfa5b9daf8558eea139a381eec041421733517a7f40ff59ddd05e3272a94687d  data/raw/wb_GC.DOD.TOTL.GD.ZS.json
faf2cdbe2d1a9cd666fa50fbd957be6c2df6e7926896f5efdc756ac0f3c56826  data/raw/wb_IT.NET.USER.ZS.json
a2d9e077a60dcc5986b3c9e8b6cb54bd043ba8f6de963503cacedd78bede4a76  data/raw/wb_MS.MIL.XPND.GD.ZS.json
16fd0193be54af9194d6a74db3a5bac8fd996bdb3721c2b314dda968a122ac5a  data/raw/wb_NY.GDP.MKTP.CD.json
742acb7fea695f4a6d8175070d92c322d29b408f145dcc96203927df30fa4737  data/raw/wb_NY.GDP.MKTP.PP.CD.json
3361cac9ac8c0f13822ce28a0c90c2fbe56158b34e24d49035b1108cdc16764c  data/raw/wb_NY.GDP.PCAP.CD.json
e926971fe079444c341153c6a9cf997264dffe1a16f7acc0577874ecad6499a0  data/raw/wb_NY.GDP.PCAP.PP.CD.json
5085c90f7a1c0f9bbdf49c77896896ab4516b71363b1726b40c939617f367775  data/raw/wb_SE.XPD.TOTL.GD.ZS.json
69450185ad97e610f990f58d92b06950dd48e8aa396416835a637aacfe35443d  data/raw/wb_SH.XPD.CHEX.GD.ZS.json
b13180436976ef4f2cbcc286716946e75f344059f5ee98638160a8bd34fc703b  data/raw/wb_SI.POV.GINI.json
e93f2ba58716143b130f411d609cf3225244ab34f67e232a48b3f4695d4666d6  data/raw/wb_SL.TLF.CACT.ZS.json
f4893c7f71ca792c88a8f5bf6c810d6d80d1af53062419070b08eb26aad82244  data/raw/wb_SL.UEM.TOTL.ZS.json
8bb542ecf67639d49b1fad5aefc36dad66b1fab2569a803ab4c60c0756edf0d7  data/raw/wb_SP.DYN.CBRT.IN.json
238b5df397b0d430d875575a1f77741e10706d0579a13b86521386ea01afce49  data/raw/wb_SP.DYN.CDRT.IN.json
26e746941826e136c5973b518683e342377de89b869e7a9000adab182122e472  data/raw/wb_SP.DYN.IMRT.IN.json
919b3ad4ef4e547dbd57a7a44a3dbd45d807de381d0a409338d058a977fd9840  data/raw/wb_SP.DYN.LE00.IN.json
7fedb84b3508065c3785d45aa15098512cc6e0b38bb42ad16e247c44832a87ec  data/raw/wb_SP.DYN.TFRT.IN.json
5e18a947cf03c9f807c2e33ec125cd102b37ced83b17149be3c96b91660a206d  data/raw/wb_SP.POP.0014.TO.ZS.json
e32e487e84c59ec9cf908aa93ba5ccda15d4bffd65132f9e39e81d8274684d55  data/raw/wb_SP.POP.65UP.TO.ZS.json
d0e762f482d7eb4cebdcf54e46fff653153c059c52ec3dffe1dbd5ea7e249fc7  data/raw/wb_SP.POP.GROW.json
a740434ea32cbccfb03bf7f92274c03dd1a38c7f959cd35a8f564f4dd4e3bebe  data/raw/wb_SP.POP.TOTL.FE.ZS.json
0ec9b9de4d08d163abd37dd353565a8c5a87c1abb47270b8889841e073018ab6  data/raw/wb_SP.POP.TOTL.json
997e7dd2c71626d4c8c9d62c059a0ea940e088798a842ab0e506f53138415c7a  data/raw/wb_SP.URB.TOTL.IN.ZS.json
6866c877d39cba9c357620878839b336d569f8c662d3cfab4cb1dbe2d39c977f  data/raw/ne_110m_admin_0_countries.geojson
```

## 3. Join rules

```
key = ISO_A3      if not in {"-99", ""}
      ISO_A3_EH   else if valid
      ADM0_A3     otherwise
      KOS -> XKX  (World Bank code for Kosovo)
```

- `ISO_A3 == -99` in this release: Norway, France, Northern Cyprus,
  Somaliland, Kosovo. All resolved by the fallback.
- Kosovo: `KOS` → World Bank `XKX` (present: population 1,576,876, 2025).
- No World Bank series — use NE `POP_EST`/`GDP_MD`, labelled as estimates:
  `ATA` Antarctica, `ATF` French Southern and Antarctic Lands, `CYN` Northern
  Cyprus, `ESH` Western Sahara, `FLK` Falkland Islands, `SOL` Somaliland,
  `TWN` Taiwan. That is 7 of 177; the rest have at least one series.
- Drop World Bank rows whose ISO3 is not a NE country (aggregates such as
  `AFE`, `ARB`, `EAP`, and small economies absent from 110m).
- Drop rows with `countryiso3code == ""`.
- Every value carries its observation year; the UI shows the year, never "now".

## 4. Area caveat

Natural Earth `admin_0_countries` attaches overseas territories to the
sovereign (France includes French Guiana). World Bank `AG.LND.TOTL.K2` for
France is metropolitan. The polygon area and the WB land area are therefore
different quantities; label the former "polygon area".

## 5. Refresh commands

```bash
curl -L "https://raw.githubusercontent.com/nvkelso/natural-earth-vector/\
f1890d9f152c896d250a77557a5751a93d494776/geojson/ne_110m_admin_0_countries.geojson" \
     -o data/raw/ne_110m_admin_0_countries.geojson

for CODE in SP.POP.TOTL NY.GDP.MKTP.CD; do
  curl -L "https://api.worldbank.org/v2/country/all/indicator/${CODE}?format=json&per_page=400&mrnev=1" \
       -o "data/raw/wb_${CODE}.json"
done
```

Then update this file: sizes, SHA-256, `lastupdated`, and the tag commit.
Re-run the CMake configure step afterwards: the build copies `data/raw/` and
`assets/fonts/` into `<build>/assets/` at configure time, which is where
`FileAssetReader` reads them from.

## 6. Font — Inter

| | |
|---|---|
| Family | Inter (variable) |
| Publisher | The Inter Project Authors (rsms/inter) |
| Version | v4.0 |
| Tag commit | `2ce9119398be143fa289c3e180824db1b7ed803e` |
| URL | `https://raw.githubusercontent.com/rsms/inter/2ce9119398be143fa289c3e180824db1b7ed803e/docs/font-files/InterVariable.ttf` |
| Licence | SIL Open Font License 1.1 (`assets/fonts/Inter-LICENSE.txt`) |
| Size | 862,936 bytes |
| SHA-256 | `746431e950fd28d29b0189d708d4a5852a8458edb3184387eadcee9e5e34676c` |

The app rasterizes glyph coverage at each UI size at startup with FreeType
(`RasterFont`); no font atlas is stored on disk. The MSDF path was tried first
and rejected: `MsdfFont::generate` produces channel-conflict wedges in the
`t`/`i`/`r`/`G` cells of this variable font, which render as black blobs.

