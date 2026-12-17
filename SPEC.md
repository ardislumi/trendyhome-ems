# TRENDY HOME  |  SPECIFIKIMI I PLOTË PËR CLAUDE.AI  |  V2
Menaxhimi i punëtorëve, orarit, prodhimit, montimeve dhe pagave
Fabrika e Mobiljeve Trendy Home · Kosovë · Fabrika, Showroom 1, Showroom 2

UDHËZIMI I PUNËS PËR CLAUDE

Jam pronari i Trendy Home. Ndërto projekt të ri nga zero për deri në 60 përdorues. Lexoje krejt dokumentin para se të zgjedhësh strukturën teknike. Ky dokument përmban kërkesat, vendimet që i kemi marrë, shembujt e punës së përditshme dhe provat që duhet të kalojë programi. Mund ta përdorësh vetë pa ndonjë bisedë të mëparshme.

Përgjigju në shqip. Zbato programin me kod të plotë dhe të ekzekutueshëm. Kur ke qasje te skedarët, puno në projekt, lësho testet dhe përgatit versionin që mund ta instaloj. Kur ke vetëm bisedën, dorëzo sa herë një pjesë funksionale me strukturën e dosjeve, përmbajtjen e skedarëve dhe komandat për ekzekutim. Mos u mjafto me një pamje HTML, një plan apo të dhëna fiktive që humbin me rifreskimin e faqes.

Fillo duke krijuar SPEC.md me këtë specifikim dhe PROGRESI.md me kolonat “Kërkesa | Roli | Ekrani | Rregulli në server | Testi | Rezultati | Çka mbetet”. Lidhi kërkesat me numrat e kapitujve dhe të provave në fund. Çdo pjesë që nuk e ndërton në përgjigjen e parë mbetet në listën e punës. Jep status “E provuar” vetëm kur e ke ekzekutuar provën. Ruaj shënime për versionin, komandat dhe hapin e saktë të rifillimit nëse biseda ndërpritet.

Kërkesat për sjelljen e programit kanë përparësi ndaj propozimeve teknike. Kur mungon një vendim financiar, tregoje si parametër në pritje dhe vazhdo me pjesët e tjera. Zgjedhjet teknike të kthyeshme bëji vetë. Mos më kërko t’i shpjegoj përsëri pikat e këtij dokumenti.

01 | NJË DITË REALE QË DUHET TË FUNKSIONOJË NGA FILLIMI NË FUND

Përdor këto të dhëna fiktive për demonstrim. Ndërtoje të njëjtën histori në të gjitha rolet, me të njëjtën porosi dhe të njëjtët punëtorë.

A. Showroom 2 regjistron kuzhinën TH-024 në Suharekë. Kati i gjashtë, pa lift, banak i gjatë. Vështirësia “I vështirë”. Kërkohet dërgesë të premten. Menaxheri verifikon kapacitetin dhe cakton afatin e konfirmuar.
B. Specifikimi i kalon sharrës. Operatori hyn në fabrikë në 07:58. Në 08:20 fillon prerjen. Orari i llogaritur fillon në 08:00, ndërsa koha e porosisë te sharra fillon në 08:20. Në 10:00 dorëzon 22 prej 24 pjesëve. Kantimi fillon me 22. Dy pjesët mungojnë për shkak të dekorit. Depoisti merr kërkesën për material. Menaxheri sheh bllokimin dhe showroom-i sheh përparimin dhe rrezikun për afatin.
C. Pas plotësimit të pjesëve dhe fazave të nevojshme, menaxheri konfirmon paketimin. Të enjten përgatit ekipin për të premten me dy vizita dhe një kombi. Drejtuesi sheh emrat dhe itinerarin. Punëtorët marrin njoftim.
D. Të nesërmen Arbeni, Bleri dhe Dreni bëjnë hyrjen te terminali. Nisja për montim nuk ia mbyll ditën askujt. Mbyllja e klientit të parë hap klientin e dytë. Në 16:00 te klienti i dytë, TH-024, ekipi konstaton që dy fronte duhen ribërë. Arbeni zgjedh “Përfundo punën” dhe “Ka vazhdim”. Sistemi ruan çka ka mbetur. Data e kthimit ende nuk dihet.
E. Bleri shkon direkt në shtëpi. Vetëm Bleri hap “Përfundo orarin tim” dhe dërgon dy pamjet në një veprim. Arbeni kthen kombin dhe Dreni kthehet për veturën e vet. Të dy e regjistrojnë daljen në terminal në 16:30. Bleri ka daljen e vet në 16:00 në pritje të verifikimit. Orët e secilit varen nga dalja personale. Një përfundim para ndërrimit trajtohet sipas arsyes dhe aprovimit.
F. Showroom-i sheh vazhdimin. Fabrika merr detyrën për dy fronte nën TH-024. Kur bëhen gati, menaxheri cakton rikthimin. Vetëm pas kryerjes së pjesës së mbetur porosia kalon në “Përfunduar”. Dy vizitat dhe të dy afatet ruhen në histori.
G. Më datën 1 arkatarja hap muajin e kaluar. Një pagesë bankare është kryer dhe cash-i pret dorëzim. Ajo konfirmon vetëm pjesën e mbetur. Pronari mund ta ndjekë llogaritjen deri te orët e verifikuara. Punëtori sheh përqindjen dhe orët shtesë, pa shumën monetare.

02 | PAJISJET, GJUHA DHE PËRDORIMI PA TRAJNIM TË GJATË

• Aplikacion i instalueshëm për iPhone dhe Android me kamera, punë pa rrjet, njoftime dhe biseda. Panel web për kompjuter dhe tablet për zyrat dhe repartet. Të gjithë përdorin të njëjtin sistem qendror.
• Ndërfaqja fillon në shqip. Përgatit përkthime për anglisht dhe boshnjakisht. Përdor butona të mëdhenj me tekst të shkurtër, kontrast të lartë dhe konfirmim të dukshëm të veprimit. Testoje me dikë që ka pak përvojë me telefonin.
• Punëtori sheh sot, punën e vet, përqindjen mujore, orët shtesë, pushimet dhe mesazhet. Në vendin kryesor shfaq vetëm veprimin që ka kuptim në atë moment.

Për telefonin e punëtorit përdor menynë “Sot · Orari im · Pushimet · Mesazhet”. Ndihma “Si bëhet?” është e arritshme në çdo ekran. Kur personi punon në objekt, shfaq “Hyrja u regjistrua në Fabrikë, 07:58. Orari llogaritet nga 08:00.” Mos e detyro të bëjë hyrje edhe në telefon. Për punën e zakonshme në fabrikë mund të kalojë krejt dita pa përdorur telefonin.

Në tablet përdor butona të mëdhenj “Fillo punën” me të gjelbër, “Përfundo punën” me të kuqe dhe “Raporto pengesë” me tekst e simbol. Trego qartë emrin e procesit dhe të klientit mbi buton. Në ekranin e prezencës përdor fjalën “orari”. Shmang dy komanda me emra të njëjtë në të njëjtin ekran. Veprimi i kryer tregon orën, rezultatin dhe gjendjen e dërgimit. Kur një kërkesë po përpunohet, mos lejo prekje të dyfishtë.

Në kompjuter përdor navigim të thjeshtë sipas rolit, kërkim të menjëhershëm, filtra me datë nga/deri, tabela të lexueshme dhe hapje të detajit me një klikim. Trego emrin e objektit aktiv. Stafi i dy showroom-eve duhet ta dallojë origjinën e secilës porosi. Përdor shqip të natyrshme në të gjitha format, gabimet, njoftimet dhe udhëzimet.

03 | LLOGARITË, PUNËTORËT DHE PRIVATËSIA E ROLEVE

Përdor llogari personale të hapura nga administrata. Kontrollo lejet në server për çdo veprim, rekord, fushë, fotografi, njoftim, raport, eksport, kërkim, bisedë dhe përgjigje të AI-së. Përdoruesi i çaktivizuar humb qasjen, ndërsa historia ruhet.

• Pronari ka pamjen e plotë dhe kontrollin e autorizimeve. Admini administron përdoruesit, rolet, pajisjet dhe konfigurimin. Të dy kanë qasje në paga.
• Menaxheri i fabrikës planifikon punët, ndërrimet, ekipet, prodhimin dhe paketimin. Verifikon daljet nga terreni. Sheh disponueshmërinë e punëtorëve. Blloko qasjen në paga, llogari bankare, diagnoza dhe dokumente private.
• Menaxheri Pro ka edhe kompetenca për pagat, tarifat, pushimet, kalendarin e stafit dhe mbylljen e muajit.
• Arkatarja sheh listëpagesën dhe kategoritë e pushimit të nevojshme për të. Konfirmon pagesat. Ndryshimin e pagës bazë rezervoje për Menaxherin Pro, pronarin dhe adminin e autorizuar.
• Showroom-i krijon dhe ndjek porositë, kërkon afate dhe sheh montimet. Repartet shohin radhën dhe të dhënat teknike të tyre. Këto role nuk marrin paga, çmime, qarkullim apo foto verifikimi.
• Punëtori sheh të dhënat e veta operative. Monteri merr kontaktin e klientit vetëm për vizitat e caktuara. Shoferi dhe drejtuesi nuk regjistrojnë orarin e kolegëve.

Krijo panel të posaçëm për secilin rol. Një person mund të jetë njëkohësisht punëtor dhe operator i një reparti. Ndaj pamjen personale nga ekrani publik i tabletit. Përdoruesi zgjedh vetëm role të dhëna nga administrata. Një llogari e repartit ose pajisjes identifikon stacionin. Për veprimet mbi porosi identifikohet edhe operatori individual.

Regjistri i punëtorëve
• Kodi unik, emri, mbiemri, emri i përdoruesit, kontaktet sipas nevojës, data e fillimit/mbarimit, objekti, departamenti, pozita, ekipi, ndërrimi me vlefshmëri, menaxheri përgjegjës, kartela dhe gjendja aktive.
• Departamentet mbulojnë administratë, arkitekturë dhe specifikim, shitje në showroom, prodhim, ngjyrosje, plastifikim, montim në fabrikë, paketim, depo, logjistikë, shoferë dhe montues në terren.
• Në një pjesë të mbrojtur ruaj kushtet e pagës, ndarjen bankë/cash, tarifat, të drejtën e pushimit dhe dokumentet sipas autorizimit. Kur llogaria çaktivizohet, çaktivizo hyrjet, kartelën dhe seancat aktive. Ruaj punën historike.
• Regjistrimi publik është i mbyllur. Admini krijon llogaritë ose dërgon ftesa individuale. Parashih rikthim të qasjes, ndërrim telefoni, zëvendësim kartele, mbyllje të sesioneve në pajisjen e humbur dhe historik të lejeve.

Kufijtë praktikë të qasjes
• Menaxheri i thjeshtë sheh “I padisponueshëm deri më 14 gusht”. Menaxheri Pro sheh kategorinë e pushimit për vendim. Arkatarja sheh llojin dhe ditët që ndikojnë në llogaritje. Dokumenti mjekësor kërkon leje të veçantë.
• Arkatarja mund të shënojë pagesa të kryera. Nuk i jep vetes të drejtën për ndryshim page. Menaxheri i thjeshtë mund të verifikojë orë pa parë kundërvlerën në euro.
• Showroom-i kërkon datë dhe urgjencë. Menaxheri konfirmon planin. Operatori i sharrës ndryshon vetëm procesin e sharrës për të cilin është autorizuar. Monteri sheh vetëm vizitat e caktuara. Vendndodhja në plan nënkupton adresën e porosisë dhe statusin e deklaruar.
• Llogaria personale e adminit ose menaxherit, kur regjistron vetë orarin, ndjek të njëjtat rregulla si të tjerët. Për rastet ku vetë është objekt i korrigjimit cakto një verifikues tjetër të autorizuar.

04 | PRONARI, MENAXHERI DHE PUNËT QË MUND TË HARROHEN

Në krye të “Sot në Trendy Home” shfaq numrin e personave në fabrikë, Showroom 1, Showroom 2, në terren, në pushim të aprovuar dhe me hyrje të munguar pasi ka ardhur ora e ndërrimit. Mbaj “Ende pa filluar ndërrimi” veç. Një punëtor numërohet vetëm një herë. Shfaq burimin dhe orën e përditësimit kur mungon sinjali. Një plan për nesër nuk e dëshmon praninë sot.

Krijo tri lista me veprime
• “Kërkon vendim sot” për mungesa, dalje të paverifikuara, korrigjime, punë jashtë orarit dhe afate që rrezikohen.
• “Plani për nesër” për porosi gati pa ekip, klientë me afat por me pako të paplota, konflikte ekipi, mungesë shoferi dhe ndryshime pas publikimit të planit.
• “Punë të pambyllura” për procese të mbetura, rikthime pa datë, kërkesa materiali, pengesa pa përgjigje dhe pagesa të pjesshme për rolet financiare.

Çdo problem ka numër, porosi ose person të lidhur, raportues, përgjegjës, prioritet, afat, gjendje, bisedë dhe provë të zgjidhjes. Gjendjet përfshijnë “E re”, “E marrë përsipër”, “Në punë”, “Në pritje”, “E zgjidhur” dhe “E rihapur”. Për pritjen kërko shkakun dhe datën e kontrollit të ardhshëm. Kur mungon përgjegjësi, rasti i del menaxherit për caktim. Afatet e reagimit konfigurohen sipas prioritetit. Kujto përgjegjësin, pastaj menaxherin dhe në fund pronarin kur rrezikohet afati ose kërkohet vendim i tij. Dedupliko njoftimet për të njëjtin problem.

Shembull për depon — Monterit i duhen 4 bagllama për TH-024. Ai prek “Raporto problem”, zgjedh “Mungon material”, shkruan sasinë dhe dërgon. Klienti, porosia e ekipi plotësohen automatikisht. Depoisti pranon kërkesën, konfirmon sa ka në dispozicion, shënon çfarë u dorëzua dhe kujt. Kur dorëzon vetëm 2, dy të tjerat mbeten të hapura. Monterit i shfaqet përparimi. Zgjidhja nuk humbet në mesazhe private.

05 | SHOWROOM-I DHE KARTELA E VETME E POROSISË

Formulari “Porosi e re” përfshin
• Kod unik automatik, showroom-in, krijuesin, datën e regjistrimit, emrin dhe mbiemrin e klientit, vendin, adresën, numrin kryesor të telefonit dhe numrin e dytë opsional.
• Një ose më shumë produkte me llojin, modelin, sasinë, përshkrimin dhe lidhjet e specifikimit teknik. Për shembull kuzhinë dhe garderobë në të njëjtën porosi me procese të ndryshme.
• Katin, liftin, hyrjen, parkimin dhe shënime si “Kati 6, banak i gjatë, hyrje e ngushtë”. Vështirësia zgjidhet “I lehtë / Mesatar / I vështirë”. Menaxheri e përdor për të zgjedhur madhësinë e ekipit, kohën e parashikuar dhe automjetin.
• Afatin e kërkuar të dërgimit, datën e propozuar për montim kur ndryshon nga dërgesa, prioritet normal, të lartë ose urgjent dhe arsyen e urgjencës. Mbaj veç datën që konfirmon fabrika dhe arsyen e çdo ndryshimi.

“Dërgo në fabrikë” krijon një njoftim dhe një punë për specifikim. Mos e bëj kopje të re të porosisë për secilin repart. Njofto showroom-in kur menaxheri konfirmon ose propozon datë tjetër. Kur ndryshon një dimension ose material pas nisjes së prodhimit, ruaj versionin e vjetër, sinjalizo repartet e prekura dhe kërko vendim për pjesët në përpunim.

Pamjet e showroom-it — “Porositë”, “Në prodhim”, “Gati për dërgesë”, “Terrenet sot”, “Nesër”, “Ka vazhdim” dhe “Të përfunduara”. Kërko sipas emrit, numrit të porosisë, telefonit të autorizuar ose vendit. Filtro sipas datës, showroom-it, fazës dhe prioritetit. Rendit sipas afatit më të afërt me urgjencat të dallueshme. Në detaje shfaq historinë e fazave, çka pret, ekipin, emrat e pjesëtarëve, adresën e punës, datën e kthimit ose “Për t’u caktuar”. Showroom-i mund të ndjekë punën pa iu telefonuar operatorëve.

06 | REPARTET DHE PAKETIMI

Rrjedha tipike e porosisë
Showroom → Specifikimi → Sharra → Kantimi → CNC → Ngjyrosja dhe/ose Plastifikimi sipas specifikimit → Montimi në fabrikë kur kërkohet → Paketimi → Gati për dërgesë → Dorëzimi dhe montimi në terren → Përfunduar ose Pret vazhdim.

Në specifikim cakto për çdo produkt cilat faza nevojiten. Përdor si stacione fillestare sharrën Biesse Selco SK4, sharrën e vogël SCM Nova si 400, kantimin Biesse Rover Edge Go dhe CNC Biesse Rover A. Ekranet regjistrojnë punën e operatorit. Kontrolli fizik i makinave nuk është pjesë e këtij projekti.

Në radhën e repartit secila kartelë ka klientin, kodin, produktin, afatin, prioritetin, sasinë e pranuar, të kryer dhe të mbetur, shënimet teknike dhe pengesat. “Fillo punën” ruan operatorin, stacionin, orën dhe nis matjen e kohës. “Pezullo” ruan arsyen dhe punën e mbetur. “Vazhdo” hap interval tjetër. “Përfundo punën” konfirmon sasinë dhe dorëzimin. Raporto kohën aktive dhe kohën e pritjes veçmas. Koha në prodhim nuk krijon hyrje të re në orarin personal.

Kur një punë vazhdon nesër, ajo figuron në krye të listës së dorëzimit mes ndërrimeve me pjesët e bëra, çka mbeti dhe udhëzimin për operatorin pasues. Në dorëzim të pjesshëm procesi pasues mund të pranojë vetëm sasinë që ka mbërritur. Produktet mund të jenë në faza të ndryshme. Përmbledhja e porosisë duhet ta tregojë këtë, p.sh. “22 në kantim · 2 në sharrë”.

Për porositë ku CNC është procesi i fundit, menaxheri hap porosinë, kontrollon pakot dhe prek “Konfirmo paketimin”. Nëse kërkohet ngjyrosje, plastifikim ose montim, shfaq çka e bllokon paketimin e plotë. Për 8/10 pako ruaj gjendjen e pjesshme. Kur janë të gjitha gati, porosia kalon në pritje për nisje te klienti. Shfaq veçmas planifikimin, nisjen, dorëzimin dhe përfundimin e montimit.

07 | PLANIFIKIMI I EKIPEVE PA RISHKRUAR EMRAT ÇDO MËNGJES

Majtas shfaq klientët gati dhe vazhdimet, djathtas ekipet e ruajtura me oraret e lira. Menaxheri zgjedh datën, porosinë dhe ekipin me prekje ose tërheqje. Ruan rendin e vizitave, orën e synuar, kohën e parashikuar, vendnisjen, drejtuesin, mjetin, shoferin dhe kthimin e planifikuar. Mund të kopjojë përbërjen e ekipit të djeshëm dhe të ndryshojë vetëm përjashtimet. Kopjimi i ekipit nuk kopjon prezencën apo punët e përfunduara.

Për çdo punëtor kontrollo ndërrimin, pushimin dhe rezervimin në ekip tjetër. Mos lejo ndarje të dyfishtë në të njëjtat orë. Shfaq paralajmërim kur vizitat s’kanë kohë për udhëtim, kur një ekip nuk ka kapacitet ose paketimi mbetet i hapur. Lejo plan paraprak. Para nisjes kontrollo gatishmërinë. Njofto vetëm ekipet e prekura nga ndryshimet.

Ekipi i caktuar bartet nga klienti i parë te tjetri. Drejtuesi mund ta konfirmojë përbërjen operative një herë në nisje ose të raportojë “Mungon”, “U bashkua më vonë” apo “Ndryshoi ekip”. Këto nuk ndërrojnë minutat e paguara të kolegut. Çdo hyrje dhe dalje e vlefshme është individuale. Një montim disaditor ose jashtë shtetit ruan të njëjtën porosi me vizita dhe orare të veçanta për secilën ditë.

08 | ORARI PERSONAL, NDËRRIMET DHE TRI TERMINALET

Ruaj veçmas kalimin e derës, orarin personal, kohën e një procesi prodhimi dhe vizitën te klienti. Orari mund të ketë disa intervale brenda ditës pa mbivendosje. Ndërrimi personal ka datë fillimi të vlefshmërisë.

• Për 08:00–17:00 regjistro 9 orë prezencë me pauzat e përfshira 12:00–12:30 dhe 15:00–15:05. Ndërrimi 11:00–19:00 ka 8 orë. Klasifikimi për pagë kontrollon edhe totalin javor dhe rregullat e zbatueshme.
• Hyrja 07:58 llogaritet nga 08:00 kur puna nis në 08:00. Kur puna mbaron në 17:00, dalja deri në 17:06 përfshirë llogaritet 17:00. Pas tolerancës kërko verifikim. Zbatoje sipas ndërrimit personal. Ruaj çdo orë reale dhe lejo deklarimin e punës faktike para ose pas ndërrimit, edhe brenda tolerancës.
• Mungesa e daljes krijon rast për verifikim. Mos shpik orë daljeje dhe mos krijo orë shtesë vetëm pse sesioni mbeti hapur. Për korrigjim ruaj origjinalin, propozimin, arsyen, vendimin, autorin dhe datën. Punëtori e sheh dhe mund të kërkojë rishikim.
• Në fabrikë dhe dy showroom-et hyrja e dalja regjistrohen me kartelë në terminal. Lëvizja për punë mes objekteve ose nisja për montim e vazhdon të njëjtin orar. Hyrja me telefon lejohet për nisje direkte të planifikuar, p.sh. në 07:40 para hapjes së fabrikës. Dallo nisjen reale të autorizuar nga ardhja e hershme te dera.
• Për integrim eksploro Hikvision DS-K1T342MWX me MIFARE dhe ISAPI. Ende s’kemi blerë pajisje. Ndërto një simulator të dallueshëm dhe përshtatës të zëvendësueshëm. Kontrollo modelin, firmuerin, autentikimin, drejtimin e regjistrimit, identifikimin e terminalit, orën dhe rikuperimin pas shkëputjes. Provoje një terminal fizik para blerjes së tre copëve. Mbaje njohjen biometrike të fytyrës të çaktivizuar deri në plotësimin e kushteve ligjore dhe autorizimit përkatës.

Katër mënyrat e një dite pune
1. Objekt → terren → objekt. Hyrje në terminal, dalje në terminal. Zero veprime në telefon për prezencë.
2. Objekt → terren → shtëpi. Hyrje në terminal, dalje personale me fotografi live. Një regjistrim telefonik i orarit.
3. Nisje direkte e autorizuar para hapjes → objekt. Fillo orarin në telefon në vendnisjen e caktuar. Dalja në terminal. Një regjistrim telefonik.
4. Nisje direkte e autorizuar → terren → shtëpi. Hyrje personale në telefon, dalje personale me fotografi. Dy regjistrime telefonike.

Për një ditë vetëm në fabrikë ose në showroom përdoren terminalet. Nëse personi nis në Showroom 1 dhe kthehet në fabrikë, të dyja lidhen me të njëjtin punëtor. Regjistro objektin në secilën ngjarje. Kartela duhet të funksionojë në lokacionet e lejuara. Një veprim për hapje dere ose dalje për ngarkim nuk duhet të kuptohet si mbyllje e ndërrimit. Nëse terminali nuk dallon llojin e veprimit, ofro zgjedhje të qartë “Hyrje në punë / Dalje nga puna / Lëvizje për punë” në pajisje ose në një ekran pranë saj. Shmang alternimin automatik hyrje–dalje për çdo prekje.

Në mungesë të ndërrimit, me terminal jashtë funksionit, kartelë të humbur, bateri të fikur ose fabrikë të mbyllur pas kthimit të vonë, regjistro rastin në “Mungon regjistrimi”. Lejo kërkesë personale korrigjimi ose evidentim nga administrata me arsyetim dhe konfirmim të gjurmueshëm. Ruaj orën e pretenduar, orën e kërkesës, vendin, arsyen dhe vendimin. As drejtuesi as shoferi nuk fitojnë të drejtë të vendosin orën për kolegun.

Për orët shtesë, punëtori kërkon vazhdim me arsye ose deklaron punën faktike të kryer. Menaxheri kontrollon faktet dhe Menaxheri Pro e trajton pjesën financiare. Ora e përfundimit të ndërrimit varet nga personi. Në 17:00 ndalo vetëm rritjen e orëve të planifikuara të një ndërrimi që përfundon atëherë. Mos mbyll artificialisht një montim që vazhdon. Kërkesa e paaprovuar ose e vonuar nuk zhduk evidencën e punës. Vendos alarm për atë që ka filluar punë të autorizuar shtesë dhe s’ka bërë dalje.

Para blerjes përgatit një krahasim për dy ose tre terminale me kosto të arsyeshme në Kosovë ose rajon. Verifiko dokumentacionin e modelit dhe variantit të saktë, çmimet me datë e burim, kartelat e përputhshme, mënyrën kartelë + fytyrë bashkë kundrejt alternativave të ndara, funksionimin pa internet, lidhjen me API/SDK, kërkesat e licencimit dhe mbështetjen. Llogarit tri terminale, kartelat për 60 persona, instalimin dhe çdo kosto periodike. Krahaso edhe zgjidhjen vetëm me kartelë. Identifikimi biometrik i terminalit është funksion i veçantë nga kamera e telefonit. Mos vendos emërtimin “Apple Face ID” mbi pajisje të prodhuesve të tjerë.

09 | PËRFUNDO PUNËN, VAZHDIMI DHE PËRFUNDO ORARIN TIM

Së pari “Përfundo punën te klienti”. Monteri përgjegjës regjistron një herë për ekipin “U kry” ose “Ka vazhdim”. Për vazhdim shënon çka mbeti. Lejo rikthim pa datë, por cakto përgjegjës dhe afat për veprimin e radhës. Njofto menaxherin dhe showroom-in. Kur mbetet punë në fabrikë, lidhe me repartin dhe porosinë origjinale.

• Nëse vazhdon te klienti tjetër, orari mbetet aktiv. Nëse kthehet në fabrikë ose showroom, edhe vetëm për veturën personale, fundi i orarit është mbërritja e regjistruar në terminal. Asnjë foto ose dalje nga telefoni në këtë rast.
• Vetëm kur përfundon ditën direkt në terren, punëtori zgjedh “Përfundo orarin tim”. Kamera e pasme tregon montimin në pamjen e madhe, e përparmja tregon punëtorin në dritaren e vogël. Një prekje “Fotografo dhe përfundo” merr dy pamje live njëkohësisht dhe paraqet daljen për verifikim. Blloko importin nga galeria. Në telefonat pa mbështetje bëj dy shkrepje të njëpasnjëshme me një veprim dhe shëno mënyrën. Testo modelet reale.
• Çdo punëtor mbyll vetëm orarin personal. Nëse largohet para ekipit, lejo përfundimin e angazhimit personal dhe daljen e tij pa mbyllur punën e ekipit. Klienti nuk kryen asnjë verifikim.
• Menaxherit i dalin të dyja pamjet, porosia, punëtori, orët dhe veprimet “Verifiko” / “Për shqyrtim”. Për shqyrtim kërko arsye dhe mundëso bisedë e korrigjim. Asnjë vendim automatik për ulje page mbi bazë dyshimi.
• Pa internet ruaj lokalisht me enkriptim një ngjarje unike të lidhur me pajisjen, kohën e deklaruar dhe të dyja pamjet. Riprovimet ruajnë të njëjtin identifikues. Shfaq “Në pritje të dërgimit”. Ruaj kohën e pranimit nga serveri veçmas. Mospërputhjet e orës, mungesa e fotos, pajisja e prishur dhe regjistrimet pa rrjet kërkojnë verifikim. Lejo deklarimin në çast edhe kur kamera dështon. Vonesa e dërgimit s’krijon minuta pune. Fotografia nuk provon minutën e saktë të ndërprerjes së punës.
• Kufizo fotot te verifikuesit e autorizuar, me qasje të regjistruar dhe fshirje sipas afatit të miratuar. Minimizo ekspozimin e banesës dhe personave të tjerë. Parashih rrugë alternative për raste ku fotografimi është i papërshtatshëm. Mos aktivizo gjurmim të vazhdueshëm apo krahasim automatik të fytyrave.

Ekrani i mbylljes duhet të ketë dy hapa të dallueshëm. Në hapin e parë përgjegjësi zgjedh gjendjen e vizitës. Në hapin e dytë secilit i del vetëm veprimi personal që i takon sipas planit. Kur është planifikuar kthimi, shfaq “Orari vazhdon deri në terminal” dhe mos e hap kamerën. Kur është planifikuar dalja direkte, shfaq “Përfundo orarin tim”. Nëse plani ndryshon papritur, bëje të arritshëm veprimin “Ndryshoi kthimi” me arsye dhe verifikim.

Katër rezultate të ndryshme
• “U kry” + klient tjetër ose kthim. Mbyllet montimi dhe orari vazhdon.
• “U kry” + shkoj në shtëpi. Mbyllet montimi, pastaj bëhet dalja personale me foto.
• “Ka vazhdim” + klient tjetër ose kthim. Krijohet puna e mbetur dhe orari vazhdon.
• “Ka vazhdim” + shkoj në shtëpi. Krijohet puna e mbetur dhe dalja personale pret verifikim.

Te “Ka vazhdim” ofro zgjedhje të shpejta “Mungon pjesë”, “Dimension i gabuar”, “Mungon material”, “Nevojitet ditë tjetër”, “Objekti s’është gati” dhe “Tjetër”. Shënimi i shkurtër plotëson arsyen. Lejo vazhdim nesër, në një datë tjetër ose pa datë. Krijo detyrë të lidhur me porosinë, cakto repartin ose menaxherin dhe afatin për kontroll. Kur ka disa çështje të hapura, përfundimi i njërës nuk e mbyll porosinë. Historia e montimit të parë mbetet e pandryshuar edhe kur korrigjimi rikthehet në CNC.

10 | VERIFIKIMI I FOTOVE, RRJETI DHE DREJTËSIA E ORARIT

Para aktivizimit në telefon bëj test real të kamerave. Kur të dyja punojnë njëherësh, pamjet kapen nga e njëjta prekje. Ruaj identifikuesin e përbashkët dhe kohën për secilën. Për shkrepje të njëpasnjëshme në modele të kufizuara, udhëzo punëtorin në ekran dhe shënoje mënyrën te menaxheri. Kur pajisja nuk mbështet rrjedhën, ofro rastin e shqyrtimit. Të dyja pamjet lidhen me një punëtor dhe një vizitë. Mos lejo ngarkim nga galeria, zgjedhje të datës së fotografisë, ripërdorim të një regjistrimi apo ruajtje të panevojshme në albumin personal.

Radha “Daljet për verifikim” ka filtrat sot, në pritje, pa rrjet, për shqyrtim, të verifikuara dhe të vonuara. Trego të dyja fotot, kohën e mbylljes së punës, kthimin e planifikuar, orën e deklaruar të daljes, orën e serverit dhe çfarë dallimi ekziston ndërmjet tyre. “Verifiko” regjistron vendimin dhe hap rastin tjetër. “Për shqyrtim” kërkon arsye, njofton punëtorin dhe hap bisedë private. Pas sqarimit verifikuesi mund ta pranojë orën ose të propozojë korrigjim me arsyetim. Regjistro vendimin përfundimtar, njofto punëtorin dhe mundëso kundërshtim për rishikim nga person tjetër i autorizuar.

Trajto këto situata pa paragjykuar
• Puna u mbyll në 15:30, fotografimi u bë në 16:00. Trego diferencën dhe kërko sqarim kur kalon kufirin e përcaktuar, p.sh. paketimi i veglave. Krahaso kolegët vetëm nëse kishin të njëjtën detyrë të fundit dhe të njëjtin plan kthimi.
• Fotografia u mor në 15:30, interneti u rikthye në 16:10. Ora e pranimit nuk bëhet ora e përfundimit. Kërko verifikim edhe kur rrjeti është fikur disa herë. Një mbulim i dobët i zonës nuk provon mashtrim.
• Kur je online, lidhe ngjarjen me serverin përpara ose gjatë fotografimit. Kur je pa rrjet, ruaj kohën lokale, referencën e fundit të sinkronizimit dhe sinjalet e ndryshimit të orës kur pajisja i ofron. Shëno pasigurinë. Mos premto identifikim të sigurt të qëllimit të përdoruesit.
• Nëse njëra foto u ngarkua dhe tjetra dështoi, ruaj të njëjtën dalje në pritje, riprovo pjesën e munguar dhe mos e quaj verifikimin të plotë. Mbyllja e aplikacionit nuk duhet të humbasë radhën e dërgimit.
• Nëse pas një daljeje telefonike vjen edhe dalje nga terminali për të njëjtin interval, ruaji të dy burimet për sqarim. Mos e përdor automatikisht orën më të hershme ose më të vonshme. Punëtori dhe verifikuesi shohin arsyen e korrigjimit.
• Kur të gjithë raportojnë njëkohësisht, grupoji sipas klientit dhe ekipit për lexim të shpejtë. Vendimi i orarit mbetet individual.

11 | PUSHIMET, FUNDJAVAT DHE NJOFTIMET PËR STAFIN

Punëtori zgjedh vetë a do ta planifikojë gjithë pushimin në fillim të vitit, a do të kërkojë periudha gradualisht gjatë vitit apo do t’i kombinojë. Lejo planifikim të hershëm edhe për periudhat e ardhshme. Mos e detyro të zgjedhë një mënyrë të përhershme. Mund të kërkojë ndryshim ose anulim. Menaxheri Pro mund ta regjistrojë kërkesën edhe kur punëtori e njofton gojarisht. Datat kalojnë për marrëveshje dhe aprovim.

• Para dërgimit shfaq ditët e punës që do të konsumohen, ditën e kthimit dhe bilancin pas aprovimit. Trego të drejtën vjetore, bartjet me afatet, ditët në kërkesë, të rezervuara, të shfrytëzuara dhe të lira. Mbaj veç planifikimin, të drejtën e fituar dhe përdorimin real.
• Rezervo ditët e aprovuara vetëm një herë. Kur dita kalon, kaloje nga e rezervuar në të shfrytëzuar. Liroji rezervimet kur anulohen. Rillogarit ndryshimet e kalendarit me historik. Blloko mbivendosjet dhe tejkalimin e bilancit, edhe kur dy kërkesa shqyrtohen njëkohësisht.
• Numëro sipas ndërrimit personal. Përjashto ditët e lira dhe festat zyrtare që përjashtohen nga pushimi. E shtuna e parë e muajit planifikohet punë për të gjithë, përveç përjashtimeve të kalendarit. Të shtunat e tjera dhe të dielat janë pushim. Mbaj kategori të veçanta për pushimin vjetor, mungesën pa pagesë, pushimin mjekësor, lëndimin në punë dhe daljen më herët. Kur bilanci s’mjafton, kërko vendim të posaçëm për ditët e pambuluara.
• Menaxheri Pro cakton pushime për gjithë stafin një vit përpara ose edhe në momentin e fundit, me tekst të personalizuar. Dërgo njoftimin një ditë para, ose menjëherë nëse koha e njoftimit ka kaluar. Ndryshimet dhe anulimet njoftohen menjëherë. Shembull — “Urime Dita e Pavarësisë! Nesër është ditë pushimi për gjithë stafin. Trendy Home.”
• Blloko fillimin e zakonshëm të punës në ditët e lira në të gjitha kanalet. Lejo autorizim të veçantë për person dhe datë. Ruaj për verifikim çdo evidencë të punës faktike, edhe kur mungon autorizimi. Trego përplasjet me montimet e planifikuara.

Shtypja e “Kërko pushim” hap kalendarin personal. Lejo një interval ose disa periudha të ndara. Punëtori mund të planifikojë pushimin e verës në janar dhe pjesën tjetër ta kërkojë më vonë. Mos kushtëzo kërkesën e re me zgjedhjen që ka bërë në fillim. Lejo edhe plan paraprak që ende nuk i rezervon ditët. Shfaq arsyen kur një periudhë kërkon sqarim. Propozimi i një date tjetër nga Menaxheri Pro i kthehet punëtorit për marrëveshje.

Shembull i bilancit — Nëse punëtori ka 10 ditë të lira dhe i aprovohen 7 ditë pune për gusht, mbeten 3 të lira për rezervim. Shtatë ditët janë “Të rezervuara”. Pas shfrytëzimit shfaq 7 të shfrytëzuara, 0 të rezervuara dhe 3 ende të lira. Nëse ai zgjedh vetëm 7 ditë kalendarike, numëro ditët reale të punës brenda tyre. Ndryshimi i një feste ose ndërrimi pas aprovimit krijon rishikim me shpjegim dhe njoftim.

Pushimi pa pagesë ndikon në llogaritje sipas orëve të planifikuara të munguara dhe politikës së verifikuar. Shmang zbritjen dy herë për të njëjtën mungesë. Nëse punëtori kërkon 7 ditë pune me vetëm 4 ditë të lira, paraqit dallimin prej 3 ditësh dhe opsionet e lejueshme. Mungesa e dokumentit mjekësor krijon rast për sqarim. Mbaj veç pushimin e zakonshëm mjekësor dhe lëndimin në punë. Mos e kalo vetvetiu mungesën në pa pagesë.

Kalendarin e festave dhe pushimeve kolektive mund ta ndryshojë Menaxheri Pro pa kufi artificial të planifikimit. Një ditë e caktuar katër ditë para dhe një ditë e caktuar një vit para ndjekin të njëjtin rregull. Nëse festa bie të hënën, dërgo njoftimin të dielën. Nëse festa mbivendoset me të shtunën e parë, shfaq rregullin që mbizotëroi dhe listën e detyrave të prekura. Anulo njoftimet e vjetra kur ndryshon data. Mbaj edhe njoftimin në aplikacion për personat që i kanë njoftimet e telefonit të fikura.

12 | PËRQINDJA MUJORE LIVE DHE ORËT SHTESË

Në profilin e punëtorit shfaq “Përmbushja e orarit mujor” nga 0% në fillim të çdo muaji deri në 100%. Shfaq veçmas totalin e orëve shtesë të konfirmuara dhe statusin e orëve në shqyrtim. Fsheh shumat në euro në profilin e punëtorit. Ruaj historinë e muajve.

• Llogarit në minuta. Përqindja është 100 × minutat e rregullta të njohura deri tani / minutat e rregullta të planifikuara të muajit. Kufizoje në 100%. Përdor vetëm minutat brenda periudhës së punësimit. Shmang numërimin e dyfishtë të intervaleve dhe trajto objektivin zero me “Pa orar të planifikuar”. Përdor orën e serverit për ecurinë live. Dallo qartë pjesën provizore nga ajo e verifikuar. Mos lër një hyrje të pambyllur të grumbullojë minuta pas ndërrimit.
• Si rregull të propozuar që mund ta konfigurojë administrata, pushimi vjetor i paguar e ruan mundësinë për 100%. Kredito minutat e planifikuara kur kalon periudha e aprovuar. Rezervimi në janar për gusht nuk e rrit përqindjen e janarit. Pushimi pa pagesë nuk shton minuta. Pushimi mjekësor trajtohet sipas kategorisë së verifikuar. Festat përjashtohen nga objektivi kur s’ka detyrim pune. Orët shtesë përjashtohen nga të dyja anët e formulës. Shmang përshtatjen e objektivit për të maskuar mungesat.

Ekrani personal mund të tregojë “Dhjetor · 50%”, “90 nga 180 orë të rregullta të njohura”, “Orë shtesë të konfirmuara 6 orë”, “Për verifikim 30 min”. Mos ia dërgo telefonit të punëtorit pagën në euro, pjesën bankare, cash-in ose tarifën financiare të orës shtesë në këtë pamje. Ora shtesë shfaqet si kohë.

Përditëso progresin gjatë sesionit aktiv. Llogarit nga intervalet reale, merr bashkimin e minutave pa mbivendosje dhe ndaj kohën e verifikuar nga ajo e parashikuar deri tani. Kur një orë është në shqyrtim tregoje, pa e paraqitur si vendim përfundimtar. Mos e rrumbullakos para kohe në 100%. Mos lër që 6 orë shtesë të mbulojnë automatikisht 6 orë mungesë. Kur ndryshon muaji, fillo përqindjen e re në zero duke ruajtur historinë.

Dallo planifikimin e pushimit nga bilanci ligjor dhe nga krediti mujor. Punëtori zgjedh kur të planifikojë. Trajtimi prej 100% i pushimit vjetor të paguar është propozim fillestar i ndryshueshëm për treguesin e progresit. Për pagën ndiq rregullat e verifikuara të kompensimit. Për një punëtor që fillon në mes të muajit ndërto objektivin nga dita e punësimit. Ndërrimi i ndryshuar nga data 15 vlen prej datës 15. Një muaj i mbyllur ka versionin e vet të planit, rregullave dhe llogaritjes.

13 | PAGAT DHE PUNA E ARKATARES MË DATËN 1

• Përllogaritja financiare përdor evidencën e verifikuar dhe rregullat e kontratës. Mos shumëzo automatikisht përqindjen e ekranit me pagën. Mbaj pagën bazë, llojin bruto/neto, pjesën bankare dhe cash, tarifën individuale të orës shtesë, datën e vlefshmërisë, mungesat, shtesat, zbritjet, tatimin, kontributet dhe neton. Trajto 5 ose 10 euro për orë si shembuj konfigurimi. Dallo tarifën e plotë nga shtesa mbi orën bazë. Shfaq konfliktet me tarifat dhe kufijtë ligjorë për verifikim.
• Më datën 1 arkatarja sheh listën e muajit të kaluar dhe rastet e pambyllura. Filtro sipas bankës, cash-it, pagesave të pjesshme, të papaguara dhe të kryera. Butona të veçantë “Konfirmo transferin” dhe “Konfirmo dorëzimin cash” me datë, shumë, përgjegjës dhe referencë ose dëshmi. Regjistro pagesën e kryer jashtë aplikacionit. Kontrollo bankë + cash = netoja dhe parandalo dublikatat. Përgatit deklaratën individuale për dorëzim privat dhe regjistrin e pagesave. Pas mbylljes ruaj versionin e muajit. Çdo ndryshim i mëvonshëm bëhet me korrigjim të gjurmueshëm.

Karta e punëtorit për Menaxherin Pro
• Vendos pagën bazë mujore me llojin e saj dhe datën nga kur vlen. Vendos tarifën personale për punën shtesë, si dhe ndarjen e zakonshme bankë/cash. Lejo pagë të plotë në bankë, pjesë në bankë e pjesë cash ose pagesë cash kur lejohet. Ruaj të plotë shumën e deklaruar dhe detyrimet. Nëse ndryshon netoja, rishiko ndarjen para konfirmimit. Parandalo vlera negative dhe mospërputhje.
• Për një tarifë të plotë të konfirmuar prej 10 €/orë, 90 minuta japin 15 €. Me 5 €/orë japin 7,50 €. Këto janë raste aritmetike prove. Verifiko normat, bazën e llogaritjes dhe shtesat e detyrueshme para përdorimit në paga reale. Ndryshimi i tarifës nuk vepron para datës së vlefshmërisë.
• Në llogaritjen mujore trego rresht për rresht bazën, minutat e rregullta, shtesat, pushimet me dhe pa pagesë, mungesat, korrigjimet, detyrimet, neton, shumën në bankë, shumën cash, të paguarën dhe atë që mbetet. Hap evidencën përkatëse nga çdo rresht. Filtro çka pret sqarim pa i bllokuar të gjithë punëtorët e tjerë.

Ekrani i arkatares
• “Kush mungon sot?” me filtrat pushim vjetor, pa pagesë, mjekësor dhe lëndim në punë. Shfaq datën e kthimit. “Pagat e muajit” paraqet parashikimin gjatë muajit dhe muajin e kaluar më datën 1, edhe kur data 1 është janar.
• Kolonat — Punëtori, neto, bankë e planifikuar, bankë e konfirmuar, cash i planifikuar, cash i dorëzuar, mbetur, gjendja. Trego totalin për secilin filtër dhe sa cash duhet përgatitur realisht.
• “Konfirmo transferin” dhe “Konfirmo dorëzimin cash” veprojnë veçmas për çdo person dhe muaj. Para konfirmimit trego emrin, shumën, kanalin dhe muajin. Konfirmimi regjistron pagesën që ka ndodhur. Asnjë klikim i zakonshëm nuk dërgon para në bankë. Regjistro referencën e pagesës, personin dhe kohën. Shuma zero nuk kërkon konfirmim.
• Nëse netoja është 850 €, 650 € kaluan në bankë dhe 200 € janë ende cash, personi shfaqet vetëm te pjesa që pret cash dhe te pagesat e pjesshme. Pas dorëzimit shfaq 0 € të mbetura. Kur një konfirmim u regjistrua gabim, kërko korrigjim me arsye dhe leje. Ruaj të dyja veprimet.
• Gjendjet janë “Në përgatitje”, “Për verifikim”, “Gati për pagesë”, “Pjesërisht e paguar” dhe “E paguar”. Gjendja e mbylljes së muajit ruhet veçmas. Përdor dy kontrolle të ndryshme për përfundimin e llogaritjes dhe për ekzekutimin e pagesës.

14 | CHAT-I, NJOFTIMET DHE ASISTENTI AI

Ndërto bisedë private live me menaxherin, të hapshme edhe nga porosia ose kërkesa. Dërgo njoftime push në iOS dhe Android kur lejohen. Ruaj mesazhet në aplikacion, me gjendjen e dërgimit dhe leximit, dhe rikuperoji pas shkëputjes. Fshih informacionet private në ekranin e kyçur.

Asistenti AI udhëzon hap pas hapi sipas rolit dhe ekranit aktual. Shembull — “Qysh e lë montimin për vazhdim?” e çon monterin te butoni përkatës. “Kujt i ka mbetur cash?” hap filtrin vetëm për rolin e autorizuar. Jepi vetëm qasje të kontrolluar në burimet e lejuara nga serveri. Mos i dërgo modelit fotografi, dokumente mjekësore ose listëpagesa të plota. Vendimet për pagesa, leje, korrigjime e verifikime kryhen nga njeriu i autorizuar. Siguro udhëzime bazë kur shërbimi AI mungon.

Në bisedë shfaq “Në pritje të dërgimit”, “Dërguar”, “Dorëzuar” kur konfirmohet nga pajisja dhe “Lexuar” kur hapet. Mesazhi nga menaxheri te punëtori dhe përgjigjja në drejtimin tjetër duhet të shfaqen menjëherë në aplikacion kur të dy kanë internet. Në prapavijë ose ekran të kyçur dërgo njoftim push me përmbajtje të kufizuar. Prekja e njoftimit hap bisedën pas autentikimit. Mos e barazo dërgimin e një njoftimi me leximin. Shfaq numrin e palexuar dhe historikun pas rikthimit në rrjet.

Njofto sipas rolit për planin e nesërm, ndryshimin e klientit, detyrën e re, pengesën e marrë përsipër, kthimin e pacaktuar, daljen për verifikim, kërkesën për sqarim, rezultatin e pushimit, afatin e rrezikuar dhe festat. Kur një punëtor i shkruan menaxherit, biseda nuk bëhet e dukshme për të gjithë ekipin. Njoftimet e porosive për showroom-in përmbajnë vetëm informacionin operacional.

Emri i butonit ndihmës është “Pyet asistentin”. Përdor si burim udhëzimet e versionit aktual dhe ekranet që ka roli. Mbaj buton të ndryshëm për të biseduar me një menaxher real. Asistenti duhet të kuptojë pyetje në shqip të Kosovës. Përgjigjja përmban hapa të shkurtër me emrat e saktë të komandave dhe mundësinë “Hape këtu”. Për shembull
• Punëtor — “Pse i kam 50% kur kam edhe 6 orë shtesë?” Shpjego minutat e njohura dhe orët shtesë veçmas.
• Monter — “E kom kry kuzhinën, po kthehem për kerr.” Trego mbylljen e vizitës dhe daljen në terminal pa foto.
• Operator CNC — “Dy pjesë duhet me i kthy në sharrë.” Hape raportimin për sasinë e prekur.
• Showroom — “Kush shkon nesër në Suharekë?” Shfaq ekipin e vizitës së caktuar dhe statusin.
• Menaxher — “Cilat porosi i kam për nesër pa ekip?” Hape filtrin përkatës.
• Menaxher Pro — “Qysh ia ndryshoj ndërrimin prej së hënës?” Udhëzo te data e vlefshmërisë.
• Arkatare — “Kush e ka bankën të paguar, por pret cash?” Apliko filtrin në ekranin e autorizuar.
• Admin — “Si ia ndërroj kartelën e humbur?” Trego çaktivizimin dhe lidhjen e kartelës së re.
• Pronar — “Ku kemi ngecje që i rrezikojnë dërgesat?” Hap listën me arsyen, përgjegjësin dhe afatin.

15 | TË DHËNAT, SIGURIA DHE BESUESHMËRIA

Zgjidh një arkitekturë të mirëmbajtshme për 60 përdorues. Propozim fillestar — Flutter me integrime vendase për kamerat, panel web TypeScript, API me PostgreSQL, ruajtje private të fotove dhe punë të planifikuara për njoftimet. Mund të zgjedhësh teknologji të tjera kur e arsyeton. Mbaj logjikën financiare dhe të lejeve në server. Përdor transaksione, kufizime në databazë, kohë UTC me kalendar sipas Kosovës dhe ndryshim sezonal, shuma në cent ose decimal dhe historik ndryshimesh. Siguro autentikim të fortë, mbrojtje shtesë për rolet financiare, kopje rezervë dhe provë rikthimi. Përdor vetëm të dhëna fiktive në demonstrim.

Projektimi i databazës duhet të lidhë të paktën këto grupe
• Identitetet, punëtorët, rolet, lejet, objektet, departamentet, stacionet, kartelat, terminalet dhe pajisjet personale.
• Versionet e ndërrimeve, kalendarin, përjashtimet, punën e fundjavës, kërkesat, rezervimet, lëvizjet e bilancit dhe kategoritë e mungesës.
• Ngjarjet origjinale të orarit, intervalet e llogaritura, korrigjimet, verifikimet, punën shtesë dhe shpjegimin e minutave të njohura.
• Klientët, porositë, produktet, specifikimet, fazat e kërkuara, kohët aktive, dorëzimet e pjesshme, paketimin, pengesat dhe zgjidhjet.
• Ekipet, përbërjen me datë, planin e ditës, vizitat, pjesëmarrjen individuale, vazhdimet, dëshmitë private dhe vendimet.
• Kushtet e pagës me periudhë vlefshmërie, llogaritjet e versionuara, pagesat sipas kanalit dhe korrigjimet e tyre.
• Mesazhet, pjesëmarrësit, njoftimet, veprimet në pritje, historikun e ndryshimeve dhe regjistrin e qasjes në të dhënat e ndjeshme.

Për çdo shkrim të rëndësishëm, sidomos ngjarjet pa rrjet dhe pagesat, përdor identifikues unik që e bën riprovimin të sigurt. Përditësimi i bilancit dhe aprovimi i pushimit kryhen bashkë në një transaksion. Kur dy menaxherë ndryshojnë të njëjtin plan, paralajmëro për konfliktin dhe shfaq versionin e fundit. Mos lejo humbjen e ndryshimeve në heshtje. Ruaj historinë e veprimeve me autor, kohë, objekt, vlerën përpara, vlerën pas dhe arsye. Kufizo informacionin që futet në logje.

Kërkesat për dy kamera, terminale, njoftime dhe AI të kenë integrime të ndara që testohen edhe me simulator. Shëno “Simulim” kudo që përdoret. Mos vendos kredenciale reale ose çelësa API në aplikacionin e telefonit. Ndaj mjedisin e demonstrimit nga ai real. Përdor lidhje të mbrojtura për skedarët, kontroll të qasjes në çdo hap dhe afat të shkurtër për lidhjet e fotografive. Provo rikthimin nga kopja rezervë përpara përdorimit me të dhëna reale.

16 | VENDIMET QË DUHEN TRAJTUAR ME KUJDES

Vendime të pronarit — 9 orë prezencë për 08:00–17:00 me pauza, mbyllje në mbërritje kur kthehet në objekt, ndarje e punës nga orari, foto vetëm për daljen direkte nga terreni, zgjedhje personale e kohës së planifikimit të pushimit, përqindje mujore pa euro për punëtorin, shtesat veçmas dhe leje të veçanta për Menaxherin Pro.

Propozime të konfigurueshme — toleranca 6 minuta për vonesën e prekjes pas përfundimit faktik, njohja e pushimit të paguar në përqindje kur shfrytëzohet, koha e njoftimit një ditë para, pragjet e shqyrtimit, afatet për përgjigje, alternativa e dy fotografive njëra pas tjetrës për telefonat e papërputhshëm dhe teknologjia e zgjedhur. Mos i paraqit si vendime që pronari i ka konfirmuar të gjitha.

Pika që kërkojnë verifikim para përdorimit real
Para aktivizimit real të pagave, kontrollo rregullat aktuale të Kosovës me kontabilistin. Një javë me pesë ditë nga 9 orë jep 45 orë prezencë. Kontrollo kufirin e zakonshëm 40 orë, shpërndarjen e lejuar, shtesat, fundjavat dhe pushimin javor. Shëno çdo konflikt duke ruajtur orët e plota. Verifiko të drejtën vjetore, përvojën, punësimin gjatë vitit, afatet e kërkesës, pjesën kryesore prej 10 ditësh pune të pandërprera kur pushimi ndahet dhe bartjen e ditëve. Shifra 10 nuk është bilanc universal. Kontrollo kushtet për fotografitë dhe autorizimin e biometrisë sipas nenit 83. Pika fillestare zyrtare për verifikim janë ligjet e Kosovës dhe ndryshimet në fuqi.
Kontrollo sidomos javën ku ka edhe të shtunë pune. Kur modeli i propozuar tejkalon kufijtë e zbatueshëm, sinjalizo konfliktin në planifikim dhe llogaritjen financiare. Asnjë rregull tolerance, kufi planifikimi ose mungesë aprovimi nuk fshin kohën reale të punuar. Para përdorimit të biometrisë në sektorin privat verifiko domosdoshmërinë, njoftimin paraprak dhe autorizimin e Agjencisë për Informim dhe Privatësi. Vlerëso veçmas përdorimin e fotove të terrenit. Mos supozo se një terminal që teknikisht e ofron këtë funksion është autorizuar tashmë për evidentim të orarit.

Burime zyrtare fillestare për rishikim
https://gzk.rks-gov.net/ActDocumentDetail.aspx?ActID=2735
https://gzk.rks-gov.net/ActDocumentDetail.aspx?ActID=18616

17 | FAZAT, DORËZIMI DHE PUBLIKIMI

Faza 1 — Krijo projektin, databazën, migrimet, llogaritë provë, lejet, ndërrimet, simulatorin e terminalit, prezencën, pushimet dhe përqindjen. Dorëzo një rrjedhë funksionale ku punëtori kërkon pushim, Menaxheri Pro e aprovon dhe kalendari, bilanci dhe përqindja përditësohen siç duhet.
Faza 2 — Lidh kartelën e porosisë, repartet, ekipet, vizitat, kamerat, sinkronizimin pa rrjet dhe verifikimin.
Faza 3 — Shto listëpagesën, konfirmimet, bisedat, njoftimet dhe asistentin sipas rolit.
Faza 4 — Testo integrimet reale, ngarkesën, rikthimin e të dhënave dhe publikimin. Përgatit udhëzues në shqip për instalim nga Windows, kërkesat e ndërtimit iOS, konfigurimin e serverit dhe publikimin në emër të Trendy Home. Përfshi Apple Developer, App Store Connect, TestFlight, shpërndarjen me link nëse aprovohet, Google Play Console, Android App Bundle, testimin dhe publikimin falas me hyrje të mbyllur për stafin. Kontrollo dokumentacionin zyrtar aktual, tarifat, deklarimet e privatësisë, lejet e kamerës, nënshkrimin dhe llogaritë e demonstrimit. Llogaritë dhe çelësat mbeten pronë e kompanisë.

Kërko një provë të hershme të kamerave në iPhone dhe Android dhe një provë të shkëmbimit të ngjarjeve të terminalit sapo të ketë pajisje. Mos e shty gjithë punën e programeve deri te blerja e pajisjeve. Për çdo fazë dorëzo kodin, migrimet, konfigurimin shembull pa sekrete, të dhënat fiktive të testit, komandat e sakta për nisje në Windows, llogaritë demo për rolet, hapat e testimit, rezultatet dhe kufizimet. Mbaj një projekt të vetëm që zhvillohet hap pas hapi.

Udhëzuesi i publikimit duhet të më çojë nga kompjuteri im te instalimi në telefon të punëtorit
1. Çfarë duhet të shkarkoj në Windows, ku t’i vendos skedarët, cilat komanda të përdor dhe çfarë duhet të shoh pas secilës. Për iOS shpjego çka kërkon macOS/Xcode ose ndërtim të përshtatshëm në cloud.
2. Si të krijoj në emër të kompanisë mjedisin e testit dhe atë të punës, domain-in, lidhjen HTTPS, databazën, hapësirën e fotove, backup-in, pronarin e parë dhe rikthimin e aksesit.
3. Si të lidh një terminal prove në rrjetin e fabrikës, si ta lidh kartelën me personin, si të provoj regjistrimet kur mungon interneti dhe si t’i shtoj dy showroom-et. Jep hapat sipas dokumentacionit të modelit real.
4. Si të regjistrohem si organizatë te Apple dhe Google, cilat dokumente duhen për kompaninë në Kosovë, si të kontrolloj tarifat, çfarë duhet të paguaj një herë, çdo vit ose çdo muaj. Kontrollo burimet zyrtare në kohën e publikimit.
5. Për Apple përfshi identifikuesin, nënshkrimin, lejet, TestFlight, pamjet e ekranit, privatësinë, kredencialet e demonstrimit, App Review dhe kërkesën për shpërndarje me link për stafin. Trego alternativën nëse kjo nuk miratohet.
6. Për Google përfshi emrin e paketës, nënshkrimin, AAB, provën e brendshme, deklarimet e të dhënave, llogarinë e provës për shqyrtim dhe kalimin në publikim falas me hyrje vetëm për stafin. Për telefona të menaxhuar të kompanisë shpjego alternativën private.
7. Si punëtori e shkarkon, bën hyrjen e parë, aktivizon njoftimet dhe kamerën kur i duhet dhe si merr versionin e ri. Si pronari heq qasjen kur dikush largohet.
8. Si të provoj me një ekip, një repart dhe një muaj llogaritjesh paralele. Përditësimet duhet të ruajnë historinë e pagave. Shpjego si kthehemi te versioni i mëparshëm në rast problemi. Veprimet që kërkojnë pagesë, kredenciale të pronarit ose publikim real mbeten hapa të autorizuar veçmas.

18 | PROVAT E PRANIMIT

Për secilin skenar ruaj të dhënat hyrëse, rolin, veprimin, rezultatin e pritur, rezultatin e marrë dhe provën. Përdor teste automatike për llogaritjet, lejet dhe ngjarjet e dyfishta. Për kamerat, terminalet, njoftimet dhe dyqanet dallo provat fizike nga simulimet.

A. Prezenca dhe terreni
T01. Hyrje në fabrikë, tri montime dhe kthim në fabrikë. Vetëm dy regjistrime prezence në terminal dhe zero foto.
T02. Hyrje në Showroom 1, kthim në fabrikë. I njëjti orar me dy lokacione.
T03. Kartela hap derën gjatë nisjes së ekipit. Orari personal mbetet aktiv.
T04. Nisja direkte e autorizuar në 07:40 regjistrohet në telefon. Dalja në objekt e mbyll të njëjtin interval.
T05. Nisja dhe përfundimi direkt në terren. Hyrje individuale dhe dalje me kamerë, pa përfshirë klientin.
T06. Montimi mbaron në 16:00. Monteri mbërrin në 16:30 për veturën e vet. Dalja e regjistruar është 16:30 pa foto.
T07. Tre kolegë, njëri në shtëpi, njëri për veturën, tjetri dorëzon veglat. Tri dalje personale, një raport montimi.
T08. Njëri largohet gjatë punës. Vetëm angazhimi i tij mbyllet. Ekipi vazhdon.
T09. Drejtuesi tenton t’i shënojë kolegut daljen 30 minuta më herët ose më vonë. Kërkesa refuzohet edhe në server.
T10. Në 07:58–17:06 me punë 08:00–17:00 dalin 9 orë prezencë. Regjistrimet origjinale mbeten të dukshme.
T11. Në 17:07 hapet verifikim. Puna reale deri në 17:04 mund të deklarohet edhe brenda tolerancës.
T12. Ndërrimi 11:00–19:00 jep 8 orë prezencë. Kalimi i 17:00 nuk krijon vetvetiu shtesë.
T13. Intervalet 08:00–10:00 dhe 14:00–17:00 japin 5 orë. Një prekje e përsëritur nuk shton interval.
T14. Mungon dalja. Sesioni shkon për verifikim pa gjeneruar orë shtesë gjatë natës.
T15. Montim disaditor jashtë shtetit. Ditët kanë hyrje e dalje veçmas dhe vizitat lidhen me të njëjtën porosi.
T16. Kthimi pas mesnate kalon në muaj tjetër. Minutat i atribuohen periudhës përkatëse pa u dyfishuar.

B. Kamerat dhe verifikimi
T17. Në telefon të përputhshëm, një prekje regjistron të dyja pamjet me porosinë e saktë. Galeria mungon.
T18. Në telefon të papërputhshëm, alternativa tregohet qartë në të dy ekranet. Provo edhe lejen e refuzuar të kamerës.
T19. Dalje pa rrjet në 15:30, dërgim në 16:10. Asnjë shtesë automatike prej 40 minutash.
T20. Pas fotografimit mbyllet aplikacioni. Kur hapet përsëri përfundon dërgimin një herë.
T21. Një foto dështon pas dërgimit të së parës. Kërkesa mbetet e paplotë deri në rikuperim ose sqarim.
T22. Ora lokale ndryshon ose ngjarjet mbërrijnë në rend të kundërt. Programi nuk krijon interval negativ ose orë të dyfishta.
T23. “Për shqyrtim” i dërgon punëtorit arsyen. Ai përgjigjet dhe verifikuesi e mbyll me vendim të regjistruar.
T24. Ndryshimi i kthimit nga fabrika në shtëpi kërkon shpjegim dhe lejon deklarimin e daljes në moment.
T25. Dalje në telefon dhe në terminal për të njëjtin interval. Regjistrimet ruhen si konflikt për shqyrtim.
T26. Fotoja hapet nga verifikuesi i autorizuar. Showroom-i dhe kolegu nuk e hapin dot, edhe me lidhje të kopjuar.

C. Pushimet dhe përqindja
T27. E shtuna e parë është punë. E dyta, e treta, e katërta, e pesta kur ka dhe të dielat janë pushim.
T28. Në ditë pushimi bllokohet fillimi i zakonshëm në telefon dhe evidenca normale në terminal. Autorizimi për një person vlen vetëm për atë datë.
T29. Pushimi kolektiv caktohet një vit përpara ose katër ditë përpara. Stafi merr vetëm një kujtesë një ditë para.
T30. Pushim të hënën, njoftim të dielën. Ndryshimi i minutës së fundit përditëson planin dhe njofton stafin.
T31. Punëtori rezervon një periudhë në janar dhe të tjerat gradualisht. Bilanci i shfrytëzuar nuk rritet para datës së pushimit.
T32. Shtatë ditë kalendarike hënë–e diel konsumojnë 5 ditë normale ose 6 kur e shtuna është e planifikuar punë, pa festa.
T33. Një festë e përjashtuar gjatë pushimit të aprovuar rikthen ditën përkatëse vetëm një herë.
T34. Dy kërkesa të njëkohshme tejkalojnë bilancin. Nuk mund të aprovohen të dyja duke krijuar bilanc negativ.
T35. Me 4 ditë në dispozicion kërkohen 7 ditë pune. Tre ditët e pambuluara kërkojnë vendim.
T36. Anulimi i një pushimi të aprovuar liron rezervimin. Riprovimi i anulimit nuk shton ditë.
T37. Arkatarja sheh kategorinë mjekësore, menaxheri i thjeshtë disponueshmërinë. Asnjëri nuk merr diagnozë pa leje.
T38. Fillimi i muajit tregon 0%. Në 90 nga 180 orë dhe 6 orë shtesë tregon 50% dhe 6 orë veçmas.
T39. Për rregullin e propozuar, 171 orë të rregullta dhe 9 orë pushim vjetor të shfrytëzuar japin 100% nga 180.
T40. Me 174 nga 180 orë dhe 6 shtesë, rezultati është 96,67%. Orët shtesë nuk e mbulojnë mungesën.
T41. Pa orar të planifikuar, pa pjesëtim me zero. Fillimi i punës në mes të muajit llogarit vetëm periudhën përkatëse.
T42. Provë me pesë ndërrime 9-orëshe dhe një të shtunë. Kontrollo orët javore dhe klasifikimin e kompensimit pa humbur prezencën.
T43. Katër orë mungesë pa pagesë të miratuara ulin llogaritjen vetëm një herë sipas rregullit të verifikuar.

D. Prodhimi dhe montimi
T44. Showroom-i dërgon porosi urgjente për katin 6, pa lift dhe me dy telefona. Menaxheri sheh të dhënat, konfirmon datë tjetër dhe ruhet historia.
T45. Sharra fillon në 08:20. Hyrja e operatorit në 07:58 ruhet e ndarë. Kantimi nuk mund të mbyllë sharrën.
T46. Dorëzohen 22 nga 24 pjesë. Kantimi mund të fillojë. Dy të tjerat mbeten të hapura te sharra.
T47. Puna e pezulluar sot shihet nesër me udhëzimin. Koha e natës nuk i shtohet procesit aktiv.
T48. Porosia pa faza të tjera kalon nga CNC te konfirmimi i paketimit. Ajo me ngjyrosje të papërfunduar nuk kalon.
T49. Me 8/10 pako porosia është e pjesshme. Vetëm kur bëhet 10/10 dhe plotësohen proceset, del gati për dërgesë.
T50. I njëjti ekip shkon te dy klientë. Emrat barten. Një punëtor me pushim ose i angazhuar tjetërkund krijon konflikt.
T51. “Ka vazhdim” pa datë i shfaqet menaxherit dhe showroom-it. Dy fronte kthehen në prodhim dhe rikthimi caktohet më vonë.
T52. Kur mbetet edhe një detyrë e hapur, porosia nuk mund të mbyllet gabimisht si e përfunduar.
T53. Kërkohen 4 bagllama, dorëzohen vetëm 2. Dy mbeten për depon. Kalimi i afatit e njofton menaxherin.
T54. Ndryshon dimensioni pas fillimit të prerjes. Reparti merr versionin e ri dhe vendimin për pjesët në proces.

E. Financat, komunikimi dhe publikimi
T55. I njëjti numër minutash me dy tarifa individuale jep dy rezultate të sakta. Versioni i muajit të kaluar ruhet.
T56. Më 1 janar hapet dhjetori i vitit të kaluar. Shuma bankë + cash përputhet me neton.
T57. Nga 850 € neto konfirmohen 650 € bankë. Mbeten 200 € te filtri cash. Pas dorëzimit mbeten 0 €.
T58. Dy konfirmime të njëkohshme për të njëjtën pagesë nuk e regjistrojnë dy herë. Pjesa 0 € s’kërkon veprim.
T59. Menaxheri i thjeshtë kërkon pagën përmes ekranit, API-së, eksportit dhe AI-së. Të gjitha rrugët e refuzojnë.
T60. Arkatarja mund të konfirmojë pagesën por nuk mund ta ndryshojë tarifën personale pa lejen përkatëse.
T61. Një punëtor i shkruan menaxherit dhe merr përgjigje. Provo aplikacionin e hapur, të mbyllur, pa rrjet dhe me njoftimet e fikura.
T62. Asistenti jep udhëzim të ndryshëm për secilin rol. Kontrollo që lidhjet e tij të respektojnë lejet aktuale.
T63. E njëjta llogari çaktivizohet teksa është e hapur në telefon. Sesioni, kartela dhe lidhjet e mbrojtura humbasin qasjen sipas politikës.
T64. Terminali punon pa rrjet, pastaj ridërgon ngjarjet. Secila hyrje ose dalje shfaqet vetëm një herë.
T65. Simulo deri në 60 përdorues me regjistrime, përditësime porosish dhe mesazhe njëkohësisht. Mat gabimet dhe kohën e përgjigjes.
T66. Provo rikthimin nga kopja rezervë dhe kontrollo numrin e porosive, intervaleve, bilanceve dhe pagesave.
T67. Instalo versionin e provës në iPhone dhe Android. Testo hyrjen, kamerat, njoftimet dhe rinovimin e versionit. Regjistro cilat prova kërkojnë ende pajisje ose llogari të kompanisë.

19 | ÇFARË TË MË DORËZOSH NË PËRGJIGJEN E PARË

Fillo menjëherë. Më jep përmbledhjen e rrjedhës së TH-024 dhe vendimet teknike shkurt. Krijo regjistrin e plotë të kërkesave dhe provave. Pastaj ndërto fazën e parë me hyrje reale të llogarive provë, ruajtje në databazë, ekranin e punëtorit, kalendarin, Menaxherin Pro dhe simulatorin e terminalit. Demonstro hyrjen 07:58, një pushim të rezervuar për verë dhe progresin 50% me 6 orë shtesë. Dorëzo versionin që punon dhe vazhdo sipas rendit të fazave. Kur një provë kërkon pajisje fizike, vazhdo me punët e pavarura dhe shënoje provën si të hapur.

Në fund të çdo dorëzimi përgjigju shkurt në shqip — çka mund të përdor tani, si ta hap, çka u provua realisht, cilat raste dështuan, çka kërkon pajisje ose kredenciale dhe nga cili hap vazhdon zhvillimi. Mos e shëno projektin të përfunduar vetëm sepse ekrani duket i plotë.
