# PROGRESI · Trendy Home

**Versioni:** 0.5.0 · V3 është versioni kryesor (`/`), pamja e vjetër mbetet rezervë te `/v2/` · 16 dhjetor 2026
**Gjendja:** Fazat 1, 2, 3 dhe ridizajnimi V3 funksionalë në mjedisin e demonstrimit (web / PWA). 85 prova automatike, të gjitha kalojnë (`npm test`, 16.12.2026).
**Projekti NUK është i përfunduar.** Mbeten: prova në telefon real (kamerat, push, T67), terminali fizik (T64 me pajisje), domain + server + HTTPS i kompanisë, llogaritë Apple/Google, rregullat e tatimit nga kontabilisti, çelësi AI (opsional).

## Si të rifillosh nëse biseda ndërpritet

1. Lexo `SPEC.md` (specifikimi) dhe këtë skedar.
2. `npm test` duhet të japë `pass 85, fail 0`. `npm run load-test` → `Rezultati: KALOI`. `npm run restore-test` → `KALOI`. `npm run reset` krijon të dhënat demo nga e para; `npm start` → http://localhost:3000.
3. **Hapi i radhës (kërkon pronarin):** (a) serveri i testit me domain + HTTPS sipas `docs/PUBLIKIMI.md` pika 2 (`npm run setup`, `npm run check`, `npm run start:real`); (b) aty prova në iPhone dhe Android: hyrja, kamerat (Ballina → PËRFUNDO PUNËN → "Montimi përfundoi" → "Përfundoj orarin këtu"), radha pa rrjet, menyja e profilit → aktivizo njoftimet, "Instalo aplikacionin" (T17, T18, T20, T61, T67); (c) një terminal prove (`docs/KRAHASIMI_TERMINALEVE.md`) → përshtatësi ISAPI në `server/terminal.js` + T64 me pajisje. **Pa pajisje, hapi i radhës i programit:** përditëso `docs/PUBLIKIMI.md` pika 3 për ekranin "Terminalet" dhe `tools/isapi-sim.js`; README; përkthimet EN/BS. (Përshtatësi ISAPI dhe ekrani "Terminalet" janë gati – v0.4.1.)
4. Rregulli i statusit: "E provuar" vetëm kur prova është ekzekutuar dhe ka kaluar. "Pjesërisht" = një pjesë e provuar, pjesa tjetër e hapur.

## Vendimet teknike (të kthyeshme)

| Vendimi | Arsyeja | Kur rishikohet |
|---|---|---|
| Node.js 24 pa pako të jashtme; **SQLite (WAL) mbetet databaza edhe në mjedisin real** (Faza 4, në vend të PostgreSQL) | 60 përdorues: prova T65 dha 0 gabime, p95 ≈ 40 ms, ~43 kërkesa/s; një skedar = backup/rikthim i thjeshtë dhe i provuar (T66); asnjë shërbim shtesë për t'u mirëmbajtur në Windows | Nëse ngarkesa rritet shumë mbi 60 përdorues ose duhen disa servera: kalim në PostgreSQL (SQL e bartshme, transaksione `BEGIN IMMEDIATE`) |
| HTTPS: Caddy para Node-it (rekomanduar) ose TLS direkt në Node; serveri real nuk niset pa HTTPS | Certifikatë automatike; cookie `Secure` + HSTS | – |
| Mjedisi real i ndarë: `APP_ENV=production`, databazë `trendy-real.db`, setup pa të dhëna fiktive; seed/reset refuzohen; nisja refuzohet me llogari demo, fjalëkalim demo ose terminale "Simulim" | Kap. 15: ndaj demonstrimin nga realja | – |
| Fjalëkalim i përkohshëm + ndryshim i detyrueshëm (llogari e re, rikthim aksesi); komanda në server për pronarin | Rikthimi i aksesit pa ndihmë të jashtme | 2FA për rolet financiare – propozim për më vonë |
| Kontrolli i fjalëkalimit në hyrje me `scrypt` asinkron | Prova e ngarkesës: 60 hyrje njëkohësisht bllokonin serverin deri 3 s; pas ndryshimit p95 i veprimeve të tjera ≈ 40 ms | – |
| Aplikacioni për stafin mbetet PWA; App Store / Google Play vetëm nëse vendoset (mbështjellës Capacitor/TWA) | Pa tarifa dhe shqyrtim; përditësim i menjëhershëm | Pas provës në telefona realë (T67) |
| Panel web i përbashkët (kompjuter/tablet/telefon, i instalueshëm si PWA) | Një sistem qendror; punëtori mund ta përdorë menjëherë | Kamerat dhe radha pa rrjet janë ndërtuar në web (getUserMedia, IndexedDB + AES-GCM). Nëse telefoni real nuk i mban dy kamerat njëkohësisht ose ruajtjen në sfond → aplikacion vendas (propozim: Flutter) |
| Rrugët e Fazës 2 në module të veçanta (`orders.js`, `planning.js`, `field.js`, `routes2.js`) | `app.js` mbetet i lexueshëm | – |
| Fotot ruhen në `data/photos`, hapen vetëm me lidhje HMAC 5-minutëshe të lidhur me përdoruesin | Kap. 10, T26 | Faza 4: ruajtje e koduar / objekt-storage |
| Hyrja pa dalje nga dita e kaluar (pas ndërrimit + afatit) nuk e bllokon hyrjen e ditës së re | U gjet gjatë provave të Fazës 2 | – |
| Kohët në UTC, kalendari sipas `Europe/Belgrade` (ora e Kosovës me ndryshimin sezonal) | Kap. 15 | – |
| Ngjarjet origjinale nuk ndryshohen; korrigjimi shton ngjarje të re me `source = correction` | Kap. 08, gjurmueshmëri | – |
| Minutat e rregullta = bashkimi i intervaleve të prerë brenda dritares së ndërrimit | Hyrja 07:58 → 08:00, dalja deri 17:06 → 17:00 vijnë natyrshëm; asnjë minutë pas ndërrimit pa deklarim | – |
| Data e demonstrimit (17.12.2026) me orë reale, e shënuar "Simulim" | Demonstrimi i 50% dhe i ditës TH-024 në çdo kohë | Hiqet në mjedisin real (`app_env != demo`) |
| Shumat në cent (INTEGER) | Kap. 15 | – |
| Pagat: dy kontrolle të ndara – "Përfundo llogaritjen" (Pro) dhe "Konfirmo transferin / dorëzimin cash" (arkatarja); personi që përfundon nuk konfirmon pagesën | Kap. 13, ndarja e detyrave | – |
| Një konfirmim aktiv për person, muaj dhe kanal (indeks unik) + identifikues kërkese | T58: dy klikime të njëkohshme s'regjistrohen dy herë | – |
| Paga bazë pjesëtohet me ditët e punës vetëm kur punësimi fillon/mbaron brenda muajit; mungesat pa arsyetim s'zbriten automatikisht | Asnjë shumëzim i përqindjes me pagën (kap. 13) | Me kontabilistin |
| Biseda live me "long-polling" (pritje deri 25 s) në vend të WebSocket | Pa varësi të jashtme; mjafton për 60 përdorues | Faza 4 nëse ngarkesa e kërkon |
| Push me Web Push standard (VAPID + RFC 8291) i shkruar me `node:crypto`; çelësat vetëm në server | Pa çelësa në telefon; pa shërbim të tretë të detyrueshëm | Nëse aplikacion vendas: APNs/FCM |
| Asistenti: përgjigjja bazë llogaritet në server sipas lejeve; Claude (`claude-opus-5-5`, thirrje HTTP pa SDK) vetëm e riformulon nëse ka `ANTHROPIC_API_KEY` në server | Funksionon pa AI; modeli s'merr foto, dokumente mjekësore apo lista pagash | Modeli dhe kohëpritja në `settings.ai_model`, `ai_timeout_ms` |

## Parametra në pritje të vendimit (propozime, jo vendime të konfirmuara)

| Parametri | Vlera e propozuar | Ku konfigurohet |
|---|---|---|
| Toleranca pas përfundimit | 6 minuta | `settings.tolerance_minutes` |
| Kategoritë që kreditohen në përqindje kur kalon dita | pushim vjetor, mjekësor, lëndim në punë | `settings.leave_credit_categories` |
| Ora e njoftimit një ditë para festës | 16:00 | `settings.notice_time` |
| Afati pas të cilit seanca e hapur bëhet "Mungon dalja" | 180 min pas ndërrimit | `settings.missing_out_grace_minutes` |
| E drejta vjetore e pushimit | Demo: 20 ditë (Arben 2027: 10 për shembullin) | Për punëtor/vit te Punëtorët – **verifiko me kontabilistin** |
| Kalendari i festave 2026–2027 | Data fillestare demo | Kalendari i stafit – **verifiko me kalendarin zyrtar**; shto Pashkët/Bajramet |
| Java 45 orë (5 × 9) kundrejt kufirit 40 orë | Prezenca ruhet e plotë; klasifikimi financiar mbetet | Faza 3 + kontabilisti (kap. 16) |
| Afati i ruajtjes së fotove të daljes | 60 ditë pas vendimit | `settings.photo_retention_days` |
| Afatet e problemeve sipas prioritetit | Urgjent 2 orë, I lartë 8 orë, Normal 24 orë; kujtesa në 75%, menaxheri në afat, pronari pas dyfishit | `DUE_HOURS` në `orders.js` (do të kalojë në cilësime) |
| Numri minimal i personave sipas vështirësisë | I lehtë 2, Mesatar 2, I vështirë 3 (paralajmërim, jo bllokim) | `visitWarnings` në `planning.js` |
| Koha minimale e udhëtimit mes dy vizitave | 30 minuta (paralajmërim) | `visitWarnings` |
| Dalja e dërguar me vonesë quhet "Me vonesë" | mbi 10 minuta | `checkoutQueue` |
| Tatimi dhe kontributet për pagat bruto | **Nuk llogariten** – rreshti mbetet "Për verifikim" pa neto | `settings.payroll_tax_rules` – **kontabilisti** |
| Zbritja për pushim pa pagesë | Paga bazë / ditët e punës të muajit × ditët | `computeLine` – **verifiko me kontabilistin** |
| Shtesat ligjore për punën shtesë, natën, festat | Tani: vetëm tarifa personale e plotë | **Kontabilisti** (kap. 16) |
| Muaji që sheh arkatarja | Data 1–10: muaji i kaluar; pas datës 10: muaji aktual (parashikim) | `defaultMonth` |
| Me kë mund të nisë bisedë punëtori | Menaxheri, Menaxheri Pro, pronari | `contacts` në `chat.js` |

## Regjistri i kërkesave

| Kërkesa | Roli | Ekrani | Rregulli në server | Testi | Rezultati | Çka mbetet |
|---|---|---|---|---|---|---|
| Kap. 03 – Llogari personale, regjistrim publik i mbyllur | Admin | Administrata | `POST /api/admin/users`; vetëm pronari jep pronar/admin | api: hyrja reale | E provuar | Ftesat individuale, rikthimi i aksesit me email/SMS |
| Kap. 03 – Lejet në server për çdo veprim | Të gjitha | – | `perms.js` + kontroll në çdo rrugë | api: punëtori s’sheh menaxhimin; T59/T60 | E provuar | Lejet për porositë, fotot, eksportet, AI (Fazat 2–3) |
| Kap. 03 – Çaktivizimi: seancat, kartela, historia ruhet | Admin | Administrata | `deactivate` fshin seancat, çaktivizon kartelat | T63 | E provuar (web) | Telefoni vendas (Faza 2) |
| Kap. 03 – Ndërrim/zëvendësim kartele, mbyllje seancash | Admin | Administrata | `POST /api/admin/cards`, `logout-all` | – (manual në shfletues) | Pa provë automatike | Provë automatike |
| Kap. 03 – Menaxheri sheh "I padisponueshëm deri më…", Pro/arkatarja kategorinë | Menaxher, Pro, Arkatare | Disponueshmëria / Kush mungon sot? | `availability(showCategory)` | T37 | E provuar | Dokumenti mjekësor me leje të veçantë (s’ka ende dokumente) |
| Kap. 03 – Vetë-verifikimi ndalohet | Pro, Menaxher | Për verifikim | Kontroll `worker.user_id === actor` | pushimet: "punëtori nuk e aprovon kërkesën e vet" | E provuar | – |
| Kap. 02 – Menyja e punëtorit "Sot · Orari im · Pushimet · Mesazhet", "Si bëhet?" në çdo ekran | Punëtor | Sot | – | Kontroll në shfletues | Kontrolluar në shfletues | Prova me një person me pak përvojë me telefonin |
| Kap. 02 – Shqip, përkthime EN/BS | Të gjitha | Zgjedhja e gjuhës | `test/i18n.test.js` | 13.12.2026 | Pjesërisht | **E provuar** për ekranet e punëtorit dhe hyrjen (EN dhe BS, kontrolluar në shfletues). Mbeten në shqip: ekranet e administratës/pagave/planifikimit, mesazhet e gabimeve nga serveri, PDF-të. Përkthimet duhen lexuar nga një folës amtare para publikimit. |
| Kap. 02 – Butona të mëdhenj, kontrast, pa prekje të dyfishtë | Të gjitha | Të gjitha | `actionBtn` bllokon gjatë kërkesës | Kontroll në shfletues | Kontrolluar | Prova me tablet real |
| Kap. 04 – "Sot në Trendy Home": objektet, në pushim, hyrje e munguar, ende pa filluar, në terren; një herë për person | Pronar, Menaxher | Sot në Trendy Home | `todayOverview` (në terren = nisja e konfirmuar pa kthim në terminal) | api: Dashboard; faza2: "Në terren" | E provuar | Vendndodhja live (GPS) nuk përdoret – vetëm adresa e porosisë |
| Kap. 04 – Tri listat e menaxherit: Kërkon vendim sot, Plani për nesër, Punë të pambyllura | Menaxher, Pronar | Sot në Trendy Home | `/api/manager/lists` | faza2: Paneli; kontrolluar në shfletues | E provuar | – |
| Kap. 04 – Problemet: përgjegjës, afat, gjendje, në pritje me shkak, dorëzim i pjesshëm, eskalim pa dyfishim | Të gjitha | Problemet | `createIssue`, `issueAction`, `escalateIssues` | T53 | E provuar | Push (Faza 3) |
| Kap. 05 – Porosi e re nga showroom-i, një njoftim dhe një punë specifikimi, urgjenca me arsye | Showroom | Porositë → Porosi e re | `createOrder`, `sendToFactory` | T44 | E provuar | Ngarkimi i skicës si skedar (tani lidhje teksti) |
| Kap. 05 – Kartela e vetme e porosisë: afati, ku janë pjesët, paketimi, vizitat, detyrat, historia | Menaxher, Showroom | Porosia | `GET /api/orders/:id`, `orderSummary` | T44, T46; kontrolluar në shfletues (TH-024) | E provuar | – |
| Kap. 05 – Konfirmo afatin / propozo datë tjetër me arsye; historia e datave; showroom-i njoftohet | Menaxher | Porosia | `decideDate` | T44 | E provuar | – |
| Kap. 05 – Kërkimi dhe pamjet e gatshme; "Kush shkon nesër?" | Showroom, Menaxher | Porositë | `/api/orders?view=`, `/api/visits-by-date` | T51 (pamja "Ka vazhdim"); kontrolluar në shfletues | E provuar | – |
| Kap. 06 – Repartet: Fillo / Pezullo me arsye / Vazhdo / Përfundo me sasi; vetëm procesi i autorizuar | Operatorët | Radha e repartit | `startWork`…`finishWork`, `assertPhaseAllowed` | T45, T46 | E provuar | Tablet në makinë (prova me operator) |
| Kap. 06 – Dorëzim i pjesshëm: procesi pasues pranon vetëm sa ka mbërritur | Operatorët | Radha e repartit | `qty_received` + CHECK në databazë | T46 | E provuar | – |
| Kap. 06 – Pezullim automatik në fund të ndërrimit; vazhdimi del në krye; koha aktive dhe e pritjes veçmas | Operatorët | Radha e repartit | `autoPauseAtShiftEnd`, `phaseTimes` | T47 | E provuar | – |
| Kap. 06 – Ndryshim specifikimi pas nisjes: versioni ruhet, repartet sinjalizohen, vendim për pjesët | Specifikimi | Porosia | `changeProduct` | T54 | E provuar | – |
| Kap. 06 – Paketimi: 8/10 i pjesshëm; 10/10 + fazat e kryera = Gati për dërgesë | Menaxher | Porosia | `confirmPacking`, `packingBlockers` | T48, T49; kontrolluar në shfletues | E provuar | – |
| Kap. 07 – Planifikimi: ekipi, drejtuesi, shoferi, automjeti, ora, kthimi; kopjo ekipin e djeshëm | Menaxher | Planifikimi | `saveVisit`, `copyYesterday` | T50; kontrolluar në shfletues | E provuar | Zvarritje (drag & drop) – tani me formular |
| Kap. 07 – Konflikte: pushim, ndarje e dyfishtë, versioni i vjetër i planit; paralajmërime | Menaxher | Planifikimi | `memberConflicts` (409), `visitWarnings` | T50 | E provuar | Kohët reale të udhëtimit (harta) |
| Kap. 07 – Publikimi njofton secilin; ndryshimi pas publikimit vetëm të prekurit | Menaxher, Punëtor | Planifikimi, Mesazhet | `publishDay`, njoftime me version | T50 | E provuar (në aplikacion) | Push (Faza 3) |
| Kap. 07 – Montim disaditor / disa vizita për një porosi | Menaxher | Planifikimi | `visits` lidhen me `order_id` | T51 (dy vizita) | Pjesërisht | T15 jashtë shtetit pa provë të veçantë |
| Kap. 08 – Orari 08:00–17:00 = 9 orë me pauzat e përfshira | Punëtor | Orari im | `dayPlan`, `dayRecognition` | T10 | E provuar | – |
| Kap. 08 – Hyrja 07:58 → 08:00; dalja deri 17:06 → 17:00; pas tolerancës verifikim | Punëtor, Menaxher | Sot, Terminali | `clip` në dritaren e ndërrimit; rasti `after_tolerance` | T10, T11, api: 07:58 | E provuar | – |
| Kap. 08 – Disa intervale në ditë pa mbivendosje; prekja e përsëritur s'shton | Punëtor | Terminali | `union`, `duplicate` | T13 | E provuar | – |
| Kap. 08 – Mungon dalja → rast; pa shpikur orë; pa orë shtesë | Menaxher | Për verifikim | `detectMissingOuts` | T14 | E provuar | – |
| Kap. 08 – Ndërrimi personal me datë vlefshmërie | Pro | Punëtorët → detaji | `worker_shifts.valid_from` | "Ndërrimi nga data 15" | E provuar | – |
| Kap. 08 – Terminalet: veprim i qartë Hyrje/Dalje/Lëvizje, pa alternim automatik, objekti në çdo ngjarje | Terminal | Terminali (Simulim) | `ingestTerminalEvent` | T02/T03, api: Terminali | E provuar (simulim) | Terminali fizik |
| Kap. 08 – Simulator i dallueshëm + përshtatës i zëvendësueshëm | Admin | Terminali (Simulim) | `/api/sim/...` vetëm në demo; `/api/terminal/events` me çelës | api: Terminali real | E provuar (simulim) | Hikvision DS-K1T342MWX: ISAPI, MIFARE, firmueri, ora, rikuperimi – kërkon pajisje |
| Kap. 08 – Mungon regjistrimi: kërkesë korrigjimi me arsye, origjinali ruhet | Punëtor, Menaxher | Sot, Për verifikim | `corrections` + ngjarje `correction` | api: Korrigjimi | E provuar | Kundërshtimi për rishikim nga person tjetër |
| Kap. 08 – Drejtuesi/shoferi s'vendos orë për kolegun | Punëtor | – | 403 në server | T09 | E provuar | – |
| Kap. 08 – Orët shtesë: deklarim me arsye, menaxheri verifikon | Punëtor, Menaxher | Sot, Për verifikim | `overtime_claims` | api (demo 6 orë / 30 min) | E provuar | Pjesa financiare e Pro (Faza 3); alarmi për punë shtesë pa dalje |
| Kap. 08 – Hyrja me telefon për nisje direkte (07:40) | Punëtor | Montimet | `phoneIn` vetëm me `direct_start` | T04 | E provuar | Telefon real |
| Kap. 08 – Hyrja pa dalje nga dita e kaluar nuk bllokon ditën e re | Punëtor | Terminali, Montimet | `openSessionAt`, `buildIntervals` | T04, T19, T24 (rrjedhin nga e enjtja pa dalje) | E provuar | – |
| Kap. 08 – Krahasimi i terminaleve para blerjes | Pronar | – | – | – | Pa filluar | Kërkim me çmime me datë e burim |
| Kap. 09 – Dita e monterit: vizitat sipas rendit, adresa dhe telefoni vetëm për vizitat e caktuara | Monter | Montimet | `myDay`; `/api/visits/:id` 403 për të tjerët | T44 (punëtori s'sheh porosinë); kontrolluar në shfletues | E provuar | – |
| Kap. 09 – Drejtuesi: nisja dhe prania; "U kry" / "Ka vazhdim" një herë për ekipin; nuk ndryshon orët e kolegëve | Drejtues | Montimet | `depart`, `finishVisit` | T51, T01, T07 | E provuar | – |
| Kap. 09 – "Ka vazhdim": arsye, çka mbeti, ribërje në fabrikë, rikthim edhe pa datë; porosia mbyllet vetëm kur s'ka detyra | Drejtues, Menaxher | Montimet, Porosia | `order_tasks`, `refreshCompletion`, `closeFactoryTasks` | T51, T52 | E provuar | – |
| Kap. 10 – Pas punës: "Orari vazhdon deri në terminal" ose "Përfundo orarin tim"; "Ndryshoi kthimi" me arsye; largim gjatë punës | Monter | Montimet | `checkout` (409 pa arsye), `returnChanged` | T24, T08, T07, T01 | E provuar | – |
| Kap. 10 – Dy pamje live pa galeri; alternativa njëra pas tjetrës; pa kamerë me arsye | Monter | Montimet → Përfundo orarin tim | `getUserMedia` (web), serveri pranon vetëm JPEG | T21 (formati); kamera reale – pa provë | Pjesërisht | T17/T18 në iPhone dhe Android real, me leje të refuzuar |
| Kap. 10 – Pa rrjet: ruajtje e koduar, riprovim me të njëjtin identifikues, ora e shtypjes mbyll intervalin | Monter | Montimet | IndexedDB + AES-GCM; `event_uid UNIQUE` | T19, T20 (serveri); radha në shfletues – pa provë automatike | Pjesërisht | T20 në telefon real (mbyllja e aplikacionit) |
| Kap. 10 – Daljet për verifikim: filtra, grupim, krahasimi i orëve, verifiko / për shqyrtim / korrigjo; bisedë private | Menaxher | Daljet për verifikim | `checkoutQueue`, `decideCheckout`, `checkoutMessage` | T21, T23 | E provuar | – |
| Kap. 10 – Dalje në telefon + terminal = konflikt; asnjë vendim automatik | Menaxher | Për verifikim | rasti `double_out`, intervali në shqyrtim | T25 | E provuar | – |
| Kap. 10 – Fotot vetëm për verifikuesin, lidhje me afat, regjistrim i qasjes, fshirje sipas afatit | Menaxher | Daljet për verifikim | `photoUrls`, `readPhoto`, `purgePhotos` | T26 | E provuar | Fshirja pas afatit pa provë automatike |
| Kap. 11 – Kërko pushim: kalendari personal, parashikimi (ditët, kthimi, bilanci) | Punëtor | Pushimet | `preview`, `countLeave` | T32, api: rrjedha | E provuar | – |
| Kap. 11 – Plan paraprak pa rezervim; planifikim në janar për gusht | Punëtor | Pushimet | status `plan` | T31 | E provuar | – |
| Kap. 11 – Aprovimi + bilanci në një transaksion; pa mbivendosje; pa bilanc negativ | Pro | Kërkesat për pushim | `decide` në `tx`, indeks unik `leave_days` | T34 | E provuar | Provë me dy procese serveri (pas kalimit në PostgreSQL) |
| Kap. 11 – Bilanci s'mjafton → vendim i posaçëm për ditët e pambuluara | Pro | Kërkesat për pushim | 409 + `uncovered_as` | T35 | E provuar | – |
| Kap. 11 – Anulimi liron rezervimin | Punëtor, Pro | Pushimet | `cancel` | T36 | E provuar | – |
| Kap. 11 – Propozim datë tjetër → marrëveshje | Pro, Punëtor | Kërkesat / Pushimet | `propose`, `acceptProposal` | "Propozimi…" | E provuar | – |
| Kap. 11 – E shtuna e parë punë, të tjerat pushim; festat | Të gjitha | Orari im, kalendari | `dayPlan` | T27 | E provuar | – |
| Kap. 11 – Festë gjatë pushimit të aprovuar rikthen ditën një herë | Pro | Kalendari i stafit | `releaseForHoliday` | T33 | E provuar | – |
| Kap. 11 – Njoftimi një ditë para / menjëherë; ndryshimi rinjofton; festa e hënë → e diel | Pro, stafi | Kalendari, Mesazhet | `runScheduler`, versionet | T29, T30 | E provuar (në aplikacion) | Push në telefon (Faza 3) |
| Kap. 11 – Ditë e lirë: fillimi i zakonshëm bllokohet, autorizim person+datë, evidenca ruhet | Pro, Menaxher | Punëtorët → detaji | `offday_work`, `work_authorizations` | T28 | E provuar (terminal) | Kanali i telefonit (Faza 2) |
| Kap. 11 – Bartjet me afat | Pro | Punëtorët → detaji | `carry_days`, `carry_expires` | – | Pa provë automatike | Rendi i konsumimit të bartjes; provë |
| Kap. 12 – Përqindja live: minutat, kufiri 100%, provizore/e verifikuar, pa euro | Punëtor | Sot, Orari im | `monthProgress` | T38, T40, api: 50% | E provuar | – |
| Kap. 12 – Pushimi vjetor kreditohet kur kalon dita; pa pagesë s'shton | Punëtor | Sot | `leave_credit_categories` | T39, T43 | E provuar | – |
| Kap. 12 – Pa orar → pa pjesëtim me zero; fillim në mes të muajit | Punëtor | Sot | `no_plan` | T41 | E provuar | – |
| Kap. 12 – Historia e muajve | Punëtor | Orari | `/api/me/history` | – | Kontrolluar në shfletues | – |
| Kap. 13 – Llogaritja nga evidenca + kushtet (bazë, neto/bruto, bankë/cash, tarifa personale me datë vlefshmërie), rresht pas rreshti me lidhje te evidenca | Pro | Pagat e muajit → Hap | `computeLine`, `termsOn` | T55 | E provuar | Tatimi/kontributet (kontabilisti) |
| Kap. 13 – Personi që pret sqarim nuk i bllokon të tjerët; konfliktet ligjore (45/40 orë) sinjalizohen | Pro | Pagat e muajit | `review_json`, `markReviewed`, `approveLine` | T56 | E provuar | Rregulli i kompensimit (kap. 16) |
| Kap. 13 – "Pagat e muajit": parashikim gjatë muajit, muaji i kaluar më 1 (edhe janar → dhjetor), kolonat, totalet sipas filtrit | Arkatare, Pro | Pagat e muajit | `monthView`, `defaultMonth` | T56, T57; kontrolluar në shfletues | E provuar | – |
| Kap. 13 – Konfirmo transferin / dorëzimin cash veç e veç; data, shuma, personi, referenca; 0 € pa konfirmim; pa dyfishim; asnjë dërgim parash | Arkatare | Pagat e muajit → Hap | `confirmPayment`, indeks unik | T57, T58; kontrolluar në shfletues (Gent 200 € cash) | E provuar | – |
| Kap. 13 – Korrigjimi i konfirmimit me arsye dhe leje; të dy veprimet ruhen | Pro | Pagat e muajit → Hap → Korrigjo | `reversePayment` | T58 | E provuar | – |
| Kap. 13 – Mbyllja e muajit ruan versionin; ndryshimet pas mbylljes janë korrigjime të gjurmueshme | Pro | Pagat e muajit | `closeMonth`, `payroll_line_history` | T55, T60 | E provuar | – |
| Kap. 13 – Deklarata individuale dhe regjistri i pagesave (CSV) | Arkatare, Pro | Pagat | `statement`, `paymentRegisterCsv` | T59 (CSV) | E provuar | Shabllon PDF me logon e kompanisë |
| Kap. 13 – Menaxheri i thjeshtë s'sheh pagat (ekran, API, eksport, AI); çdo qasje regjistrohet | Menaxher | – | `guard` + `sensitive_access_log` | T59 | E provuar | – |
| Kap. 13 – Arkatarja konfirmon, por s'ndryshon tarifat/llogaritjen | Arkatare | – | lejet `pay.confirm` vs `payroll.manage`/`pay.edit` | T60 | E provuar | – |
| Kap. 14 – Bisedë private me menaxherin, edhe nga porosia; Në pritje të dërgimit / Dërguar / Dorëzuar / Lexuar; të palexuarat; historia pas rilidhjes | Të gjitha | Biseda; Porosia → "Bisedo për këtë porosi" | `chat.js`, `client_uid UNIQUE`, `message_receipts` | T61; kontrolluar në shfletues (live) | E provuar | Bashkëngjitje (foto) – s'janë kërkuar ende |
| Kap. 14 – Mesazhi i punëtorit s'shihet nga ekipi | Punëtor | Biseda | anëtarësia e bisedës | T61 | E provuar | – |
| Kap. 14 – Push me përmbajtje të kufizuar në ekranin e kyçur | Të gjitha | Biseda → Aktivizo njoftimet | `push.js`, `web/sw.js` | Enkriptimi RFC 8291 (provë automatike); dërgimi real – pa provë | Pjesërisht | Provë në iPhone (PWA e instaluar) dhe Android real |
| Kap. 14 – "Pyet asistentin" sipas rolit dhe ekranit, shqip i Kosovës, hapa të shkurtër, "Hape këtu", pa vendime | Të gjitha | Butoni "Pyet asistentin" | `assistant.js` | T62; kontrolluar në shfletues | E provuar (udhëzimi bazë) | Riformulimi me Claude kërkon `ANTHROPIC_API_KEY` – pa provë reale |
| Kap. 14 – Modeli AI s'merr foto, dokumente mjekësore apo lista pagash; udhëzim bazë kur AI s'është i disponueshëm | – | – | vetëm titulli, hapat dhe faktet e lejuara | T59, T62 | E provuar | – |
| Kap. 15 – Transaksione, kufizime në databazë, UTC, cent, historik ndryshimesh | – | – | `tx`, CHECK, indeks unik, `audit_log`, `sensitive_access_log` | T34, T64 | E provuar | PostgreSQL, backup + provë rikthimi (T66) |
| Kap. 15 – Identifikues unik për shkrime të rëndësishme (riprovim i sigurt) | Terminal, Arkatare, Të gjitha | – | `event_uid`, `payroll_payments.uid`, `messages.client_uid` UNIQUE | T64, T58, T61 | E provuar | – |
| Kap. 15 – Mjedisi real i ndarë nga demonstrimi, HTTPS | Pronar, Admin | – | `productionProblems` refuzon nisjen; seed refuzohet mbi DB reale; cookie `Secure` + HSTS pas HTTPS | faza4: "Mjedisi real", "HTTPS pas proxy" + nisje reale me certifikatë prove | E provuar (lokal, certifikatë prove) | Domain dhe certifikatë e kompanisë |
| Kap. 15 – Kopja rezervë e përditshme dhe prova e rikthimit | Admin, Pronar | Kopjet rezervë | `runBackup` (API backup e SQLite + integrity_check), `restoreBackup`, `npm run restore-test` | T66, "Kopja: e planifikuar…", "Kopja manuale…" | E provuar | Kopje jashtë serverit (disk/cloud i kompanisë) |
| Kap. 15 – Autentikim i fortë, rikthimi i aksesit | Të gjitha, Admin, Pronar | Fjalëkalimi im, Administrata | fjalëkalim i përkohshëm, ndryshim i detyrueshëm, seancat e tjera mbyllen, auditim | "Rikthimi i aksesit" + shfletues | E provuar | 2FA për rolet financiare (propozim) |
| Kap. 15 – 60 përdorues njëkohësisht | – | – | – | T65 (`npm run load-test`) | E provuar (simulim lokal) | Përsërite në serverin real |
| Kap. 08 – Krahasimi i terminaleve para blerjes | Pronar | – | – | – | Draft (`docs/KRAHASIMI_TERMINALEVE.md`) | Oferta me shkrim, terminali i provës |
| Kap. 17 – Udhëzuesi i publikimit (Apple/Google, server, domain) | Pronar | – | – | T67 | Draft (`docs/PUBLIKIMI.md`) | Ndërtimi iOS/Android dhe llogaritë e kompanisë |

## Provat e pranimit (kap. 18)

| Prova | Statusi | Ku / shënim |
|---|---|---|
| T01 | E provuar | `faza2.test.js` |
| T02 | E provuar | `test/orari.test.js` (Showroom 1 → fabrikë, një orar) |
| T03 | E provuar (simulim) | Lëvizja për punë nuk mbyll orarin – `orari.test.js` |
| T04 | E provuar | `faza2.test.js` (serveri); telefon real – i hapur |
| T05 | Pjesërisht | Nisja direkte + dalja pa kamerë e provuar; dalja me kamerë në telefon real – e hapur |
| T06 | Pjesërisht | Dalja deklarohet në momentin e shtypjes (logjika e T19); provë e veçantë 16:00/16:30 – e hapur |
| T07 | E provuar | `faza2.test.js` |
| T08 | E provuar | `faza2.test.js` |
| T09 | E provuar | `api.test.js` |
| T10–T14 | E provuar | `orari.test.js` |
| T15 | E hapur | Disa vizita për porosi funksionojnë (T51); montim disaditor jashtë shtetit pa provë të veçantë |
| T16 | E provuar | `orari.test.js` |
| T17–T18 | E hapur | Kamera në web e ndërtuar; kërkojnë iPhone dhe Android real |
| T19 | E provuar | `faza2.test.js`: deklaruar 15:30, pranuar 16:10, intervali mbyllet 15:30 |
| T20 | Pjesërisht | Serveri nuk dyfishon (i provuar); rifillimi pas mbylljes së aplikacionit – telefon real |
| T21 | E provuar | `faza2.test.js` (serveri) |
| T22 | E provuar | `orari.test.js` |
| T23–T26 | E provuar | `faza2.test.js` |
| T27–T41 | E provuar | `pushimet.test.js`, `api.test.js` (T37) |
| T42 | Pjesërisht | Prezenca e plotë e provuar; paga e sinjalizon kufirin 40 orë; rregulli i kompensimit pret kontabilistin |
| T43 | E provuar | `pushimet.test.js` |
| T44–T54 | E provuar | `faza2.test.js` |
| T55–T62 | E provuar | `faza3.test.js` (T60 edhe `api.test.js`) |
| T63 | E provuar (web) | Seanca, kartela; telefoni vendas – Faza 2 |
| T64 | E provuar (simulim) | `orari.test.js`, `api.test.js`; terminali fizik – i hapur |
| T65 | E provuar (simulim) | `npm run load-test`: 60 përdorues, 60 s, 2.714 kërkesa, 0 gabime, p95 42 ms, 623 ngjarje terminali (109 ridërgime) pa dyfishim – `docs/PROVA_NGARKESES.md`. Përsërite në serverin real |
| T66 | E provuar | `faza4.test.js`: numrat e porosive, regjistrimeve, bilanceve dhe pagesave përputhen pas rikthimit; kopja e dëmtuar refuzohet. `npm run restore-test` KALOI në DB demo dhe reale (lokale) |
| T67 | E hapur | Kërkon iPhone/Android, server me HTTPS dhe (për dyqan) llogari Apple/Google të kompanisë. Udhëzuesi: `docs/PUBLIKIMI.md` |

## Lista e punës

**Faza 2 (e kryer në web, 13.12.2026):** porositë dhe kartela TH-024, repartet, paketimi, planifikimi, vizitat, "U kry / Ka vazhdim", "Përfundo orarin tim" me dy pamje, hyrja me telefon për nisje direkte, radha pa rrjet, "Daljet për verifikim", tri listat, problemet me eskalim. **Mbetet nga Faza 2:** prova e kamerave dhe e radhës pa rrjet në iPhone/Android real (T17, T18, T20), vendimi për aplikacion vendas, montimi disaditor jashtë shtetit (T15), zvarritja në planifikim, ngarkimi i skicës si skedar.

**Faza 3 (e kryer në web, 13.12.2026):** pagat e muajit me versione, sqarimi pa bllokuar të tjerët, konfirmimet bankë/cash, korrigjimi, mbyllja e muajit, deklarata dhe regjistri CSV, biseda live, push (Web Push), "Pyet asistentin" sipas rolit. **Mbetet nga Faza 3:** rregullat e tatimit/kontributeve dhe shtesave ligjore (kontabilisti), prova e push në telefon real, çelësi AI në server (opsional), përkthimet e plota EN/BS.

**Faza 4 (pjesa pa pajisje, e kryer 13.12.2026):** mjedisi real i ndarë, HTTPS, kopjet rezervë dhe prova e rikthimit, rikthimi i aksesit, prova e ngarkesës me 60 përdorues, krahasimi i terminaleve, udhëzuesi i publikimit. **Mbetet nga Faza 4:** terminali fizik dhe përshtatësi ISAPI, provat në telefona realë (T67), ndërtimi për App Store/Google Play nëse vendoset, prova në serverin real.

**Kërkon pajisje ose kredenciale:** terminali Hikvision (ose alternativë), telefonat për provën e kamerave, llogaritë Apple Developer / Google Play të kompanisë, domain dhe server.

## Ndryshimet në versionin 0.2.0

- Migrimi `002_porosite_montimet.sql`; modulet `orders.js`, `planning.js`, `field.js`, `routes2.js`, `seed2.js`; paneli `web/phase2.js`.
- U rregullua: hyrja pa dalje e një dite të mëparshme bllokonte hyrjen e ditës së re (terminali e shënonte "e dyfishtë").
- U rregullua: pa kyçje, paneli dërgonte pafundësisht kërkesa `/api/me` (cikël 401 → render).
- `npm start` me portë të zënë tani tregon mesazh të qartë në shqip në vend të gabimit `EADDRINUSE`.

## Ndryshimet në versionin 0.3.0

- Migrimi `003_pagat_biseda.sql`; modulet `payroll.js`, `chat.js`, `push.js`, `assistant.js`, `routes3.js`, `seed3.js`; paneli `web/phase3.js`, `web/sw.js`; provat `test/faza3.test.js` (9 prova).
- Të dhëna demo: kushtet e pagës për 10 punëtorë (fiktive), nëntori i llogaritur dhe i mbyllur, Genti me 650 € bankë të konfirmuar dhe 200 € cash në pritje, një bisedë Bleri ↔ Fatmir.
- Menyja: "Mesazhet" u bë "Njoftimet"; shtohen "Biseda", "Pagat e muajit" (arkatarja, Pro, pronari, admini) dhe "Paga ime" (punëtori).
- U rregullua: kur seanca skadonte gjatë ngarkimit, faqja jepte gabim `display_name` (render pa përdorues).

## Ndryshimet në versionin 0.4.0

- Migrimi `004_mjedisi_real.sql`; modulet `config.js`, `backup.js`, `setup.js`, `cli.js`, `routes4.js`; paneli `web/phase4.js` ("Fjalëkalimi im", "Kopjet rezervë", ekrani i detyrueshëm i fjalëkalimit); `tools/load-test.js`; provat `test/faza4.test.js` (6 prova); `.env.example`.
- Komandat e reja: `setup`, `start:real`, `check`, `backup`, `restore`, `restore-test`, `reset-password`, `add-terminal`, `load-test`.
- Dokumentet: `docs/PUBLIKIMI.md`, `docs/KRAHASIMI_TERMINALEVE.md`, `docs/PROVA_NGARKESES.md`.
- U rregullua (gjetje nga T65): kontrolli sinkron i fjalëkalimit bllokonte serverin kur hynin shumë persona njëkohësisht.
- U rregullua: provat herë pas here dështonin kur sistemi jepte një portë që `fetch` e bllokon (p.sh. 6000).

## Ndryshimet në versionin 0.4.1 (terminalet reale)

- Migrimi `005_terminalet_reale.sql`; `server/isapi.js` (push multipart/JSON, tërheqje AcsEvent me Digest, ora me zonë, ngjarjet origjinale një herë), `server/secrets.js` (fjalëkalimi i pajisjes AES-GCM, çelësi `secret.key` / `TRENDY_SECRET_KEY`), `server/routes5.js`, ekrani `web/phase5.js` "Terminalet", `tools/isapi-sim.js` (terminal i simuluar), provat `test/terminal-isapi.test.js` (5 prova, gjithsej 82).
- T64 me përshtatësin: push + rrjet i rënë + tërheqje + ridërgim → çdo prekje vetëm një herë – **E provuar (Simulim)**; me pajisje fizike mbetet e hapur.
- Prekja pa drejtim shkon te "Pa drejtim"; administrata zgjedh veprimin me arsye (auditim). Njohja e fytyrës (minor 75/76) bllokohet në server.
- Kontrolluar në shfletues: shtimi i terminalit, "Provo lidhjen" (model, firmuer, diferenca e orës), "Merr ngjarjet tani", zgjidhja e prekjes pa drejtim.
- Kodet ISAPI (major 5 / minor 1, attendanceStatus) janë sipas dokumentacionit publik – **verifikoji me terminalin e provës**.

## Ndryshimet në versionin 0.4.2 (dokumentet dhe gjuhët)

- `docs/PUBLIKIMI.md` pika 3 rishkruar për ekranin "Terminalet": push/tërheqje, "Provo lidhjen", drejtimet në pajisje, fytyra e fikur, prekjet pa drejtim, prova me `tools/isapi-sim.js`, çelësi `secret.key`. README me terminalet dhe modulet e reja.
- `web/i18n.js`: fjalor me ~250 tekste + ~30 modele (data, orë, shuma, "Simulim" → "Simulation/Simulacija"). Përkthimi bëhet në ekran (MutationObserver), pa ndryshuar ekranet. Mesazhet e bisedës dhe emrat nuk përkthehen. Gjuha ruhet në telefon dhe zbatohet edhe te hyrja.
- Datat e njoftimeve tani shfaqen `dd.mm.yyyy HH:MM` (më parë dilnin në formatin amerikan).
- Provat: 84/84 (`test/i18n.test.js` i ri). Kontrolluar në shfletues: hyrja në BS, "Sot" në BS, "Pushimet" + dritarja e kërkesës në EN, kthimi në shqip.

## Versioni 0.5.0 · V3 versioni kryesor (16.12.2026) – MIRATUAR NGA PRONARI

- `web/index.html` ngarkon V3; pamja e vjetër u kopjua te `/v2/` (rezervë, e njëjta databazë). Lidhjet e vjetra dhe ato të njoftimeve përkthehen nga `web/v3/links.js`.
- Modulet e reja: `offline.js`, `field.js`, `floor.js`, `people.js`, `plan.js`, `pay.js`, `admin.js`, `links.js`. Asnjë ekran nuk hapet më "në versionin aktual".
- Serveri: `GET /api/station-done`; llogaria e re e repartit/showroom-it e merr fushën e vet (më parë mbetej pa repart).
- `web/sw.js` ruan skedarët e aplikacionit (jo të dhënat): hapet edhe pa rrjet. Dita e fundit ruhet e koduar (AES-GCM) deri 16 orë; fshihet me "Dil".
- Përkthimet EN/BS: 257 tekste dhe 21 modele të reja për punëtorin, operatorin dhe kornizën. Ekranet e zyrës mbeten në shqip.

**U provua në shfletues (databazë në memorie, Simulim):**

| Prova | Rezultati |
|---|---|
| 10 role/llogari, 64 ekrane × 6 madhësi (360×800 … 1920×1080) = 384 hapje; 60 punëtorë, 200 porosi | Pa scroll horizontal, pa gabime JavaScript |
| Teksti 130% në 390 px, 64 ekrane | Pa dalje jashtë ekranit |
| Planifikimi me 3 hapa, publikimi, nisja, mbyllja te klienti, dalja me dy foto, verifikimi, "Për shqyrtim" dhe sqarimi | Kaluan – **fotot me imazh të simuluar** |
| Dalja pa rrjet → ruhet e koduar → dërgohet vetë me orën e shtypjes | Kaloi (rrjeti i ndërprerë me skript) |
| Hapja e aplikacionit me server të ndalur; kushtet e instalimit PWA | Kaloi në Edge pa dritare |
| Operatori: pezullo, vazhdo, përfundo pjesërisht/plot, problem; depoja: dorëzimi; faza dhe specifikimi | Kaluan |
| Pushim (kërkesë → aprovim), korrigjim, punë shtesë, ndërrim, kushtet e pagës, festë | Kaluan |
| Pagat: llogaritje, sqarim, përfundim, regjistrim cash, korrigjim i konfirmimit | Kaluan (të dhëna fiktive) |
| Llogari e re, fjalëkalim i përkohshëm me ndryshim të detyruar, terminal i ri, simulatori | Kaluan |
| Porosi e re nga showroom-i, biseda, lidhjet e vjetra (19) | Kaluan |

**U gjet dhe u rregullua gjatë provës:** radha e operatorit dilte jashtë në 360 px; lista e gjatë e radhës pa kufi; "Përfundo llogaritjen" shfaqej para sqarimit; "Korrigjo" i shfaqej punëtorit për raste që i vendos menaxheri; kamera hapej dy herë në pajisje me një kamerë; pas një dështimi kalimtar të kamerës nuk kishte riprovim (tani "Provo kamerën përsëri", me orën e parë të ruajtur).

**NUK është provuar:** kamera reale (kamera prove e Edge në këtë kompjuter mbyllet vetë brenda 3 s, edhe pa kodin tonë, prandaj rezultati i saj nuk vlen); push në telefon me ekran të kyçur; instalimi në telefon real; tableti fizik; interneti vërtet i dobët; lexuesi i ekranit; terminali fizik. 67 skenarët V2 nuk u përsëritën një nga një në V3: serveri mbulohet nga 84 provat, ekranet nga rrjedhat e mësipërme.

**Nuk është ndërtuar:** instaluesi .exe (Tauri) dhe aplikacionet App Store / Google Play (Capacitor) – në këtë kompjuter mungojnë Rust dhe Android SDK; iOS kërkon Mac. Deri atëherë: "Instalo aplikacionin" (PWA) në Edge/Chrome, "Add to Home Screen" në iPhone.

**Rinisja:** serveri që punon duhet ndalur (Ctrl+C) dhe nisur përsëri me `npm start` që të marrë rrugët e reja. `npm run reset` fshin gjurmët e provave nga demo (vetëm me server të ndalur).

**Vendim i pronarit (16.12.2026):** "Paga ime" mbetet e fshehur për punëtorin. U hoq menyja te `/v2/` dhe rruga `/api/me/pay-statements`; deklaratat i shohin vetëm rolet me leje për pagat. Njoftimi "Transferi u konfirmua" mbetet, pa shumë.

## Redesign V3 · preview (14.12.2026) – historik

- Kërkesa: "TRENDY HOME – EMS Complete Redesign V3". Analiza, Design System, navigimi sipas rolit dhe vendimi për platformat janë te `docs/REDESIGN_V3.md`.
- Kodi: `web/v3/` (`ds.css`, `core.js`, `icons.js`, `app.js`, `mgmt.js`, `floor.js`). Përdor të njëjtin API dhe të njëjtën databazë. Versioni aktual (`/`) nuk u ndryshua.
- Prova vizuale me shumë të dhëna: `node tools/stress-ui.js 3055` → http://127.0.0.1:3055/v3/ (Simulim në memorie: 60 punëtorë, 200 porosi).
- E provuar (14.12.2026, në shfletues): 7 role × 37 ekrane në 6 rezolucione pa scroll horizontal; teksti 130%; pamja e errët; pagesa cash; porosia me 5 hapa; VAZHDO PUNËN; kufizimi i ekraneve sipas rolit. `npm test`: 84/84.
- Nuk u provua: kamera reale (bllokohet në shfletuesin e provës), push, tablet fizik, lexues ekrani.
- Vetëm dizajn (Simulim): kamera me dy pamje dhe "Përfundoj orarin këtu" në V3 nuk dërgojnë asgjë; dalja reale mbetet në versionin aktual.
- **Hapi i radhës:** pronari vlerëson pamjet. Pas miratimit: (1) V3 bëhet versioni kryesor; (2) kalohen ekranet e mbetura (planifikimi, vendimet e pushimeve, kalendari, mbyllja e pagave, administrimi) dhe dalja reale nga terreni; (3) mbështjellësit Tauri (Windows) dhe Capacitor (iOS/Android) + plugin nativ për dy kamera; (4) 67 skenarët pas secilit modul.
- Vendime të hapura: paga në telefonin e punëtorit (V2 e kërkon, V3 e ndalon); Tauri + Capacitor në vend të Flutter.
