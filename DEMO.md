# Llogaritë e demonstrimit (të dhëna fiktive)

Të gjitha llogaritë demo përdorin fjalëkalimin: `TrendyDemo2026`

Këto llogari ekzistojnë vetëm në databazën e demonstrimit (`data\trendy.db`). Mos i përdor në mjedisin real.

| Përdoruesi | Emri | Roli | Çka të provosh |
|---|---|---|---|
| `pronari` | Pronari (demo) | Pronari | Të gjitha pamjet, terminali, tri listat |
| `admin` | Admin Demo | Admini | Llogaritë, kartelat, çaktivizimi, terminali, data e demonstrimit |
| `menaxheri` | Fatmir Hoxha | Menaxheri i fabrikës | Tri listat, TH-024 → "Konfirmo paketimin", Planifikimi 18.12 → "Publiko planin", Daljet për verifikim |
| `menaxheripro` | Valbona Berisha | Menaxheri Pro | Kërkesat për pushim, kalendari i stafit, ndërrimet, e drejta vjetore, Pagat e muajit (llogarit, sqaro, përfundo, mbyll, korrigjo) |
| `arkatarja` | Shqipe Morina | Arkatarja | Pagat e muajit: Nëntor → Genti 200 € cash në pritje, Lirija 180 €; Kush mungon sot? (me kategori) |
| `showroom1`, `showroom2` | Showroom | Showroom | Porositë, Porosi e re, "Kush shkon?" |
| `arben` | Arben Krasniqi | Punëtor (monter përgjegjës, drejtues i Ekipit A) | Pushimi i verës 2027: 7 të rezervuara, 3 të lira; Montimet e 18.12 |
| `bleri` | Bleri Gashi | Punëtor (monter) | Kërkesë në pritje + plan paraprak; pas TH-024 shkon direkt në shtëpi; Biseda me Fatmirin |
| `dreni` | Dren Shala | Punëtor (fillon 4 dhjetor) | Dhjetor · 50%, 6 orë shtesë, 30 min për verifikim |
| `gent` | Gent Rexhepi | Punëtor + operator i sharrës | Hyrja 07:58 – orari nga 08:00; Radha e repartit: TH-025 në sharrë |
| `besa` | Besa Kelmendi | Punëtore (depo) | Me pushim vjetor 15–18 dhjetor; kërkesat për material |
| `teuta` | Teuta Berisha | Specifikimi | Fazat e produktit, ndryshimi i specifikimit |
| `kreshnik` | Kreshnik Gashi | Operator i kantimit | Radha e kantimit |
| `driton` | Driton Ahmeti | Operator CNC | Radha CNC, pengesa "Freza 8 mm" |
| `valon` | Valon Mustafa | Punëtor (Showroom 1) | Hyrje në Showroom 1 |
| `lirie` | Lirie Bytyqi | Punëtore (Showroom 2, 11:00–19:00) | Ndërrimi i mesit |

Kartelat demo: `CARD-1001` (Arben) … `CARD-1007` (Lirie), `CARD-1008` (Teuta), `CARD-1009` (Kreshnik), `CARD-1010` (Driton). `CARD-9999` është kartelë e panjohur.

Çelësat demo të terminaleve për pikën `/api/terminal/events`: `demo-key-FAB-T1`, `demo-key-SH1-T1`, `demo-key-SH2-T1`.

## Historia e porosive (fiktive)

| Porosia | Klienti | Gjendja më 17.12.2026 |
|---|---|---|
| TH-019 | Mimoza Rama, Prizren | Gati për dërgesë (6/6); vizita e parë të premten 08:30 |
| TH-024 | Arta Hoti, Suharekë, kati 6 pa ashensor, "I vështirë" | Sharra filloi 14.12 në 08:20 me 22/24, mungonin 2 pllaka dekor (P-0001, dorëzuar nga depoja), pastaj 2 të tjerat; kantimi dhe CNC të kryera; paketimi 10/10 pret konfirmimin; vizita e dytë të premten 13:00 |
| TH-025 | Blerim Kastrati, Ferizaj (prioritet i lartë) | Sot në sharrë (Gent, që nga 08:10) |
| TH-026 | Liridona Zeqiri, Prishtinë | E re, afati pa konfirmim |

Plani i së premtes 18.12 është **paraprak** (Ekipi A: Arben drejtues, Bleri, Dren shofer, "Kombi"). Për të parë ditën e monterit, admini e vendos datën e demonstrimit në 18.12 te Administrata.

## Pagat (fiktive)

Kushtet e pagës janë fiktive (neto, p.sh. Genti 850 € me 650 € në bankë). Nëntori 2026 është i llogaritur dhe i mbyllur; transferet bankare janë konfirmuar më 5.12, cash-i për të gjithë përveç Gentit (200 €) dhe Lirijes (180 €). Nga 1 dhjetori Genti ka tarifë 10 €/orë për punë shtesë (më parë 5 €/orë) dhe Teuta kalon në pagë bruto – dhjetori i saj pret rregullat e tatimit nga kontabilisti.
