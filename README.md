# Trendy Home · Faza 3

Sistemi qendror për punëtorët, orarin, pushimet, përqindjen mujore, porositë, repartet, paketimin, ekipet, montimet në terren, pagat e muajit me konfirmimet e arkatares, bisedën me menaxherin dhe "Pyet asistentin". Paneli web punon në kompjuter, tablet dhe telefon (i instalueshëm si aplikacion web). Kamerat për "Përfundo orarin tim" punojnë në shfletuesin e telefonit; prova në telefon real dhe vendimi për aplikacion vendas janë në `PROGRESI.md`.

> Të gjitha të dhënat në demonstrim janë **fiktive**. Terminali është **Simulim**.

## Nisja në Windows

1. Instalo **Node.js 22.13 ose më të ri** (LTS) nga https://nodejs.org. Kontrollo:
   ```powershell
   node -v
   ```
   Duhet të shohësh `v22.13` ose më shumë (në këtë kompjuter: `v24.14.1`).
2. Hap PowerShell në dosjen e projektit:
   ```powershell
   cd "C:\Users\User\OneDrive\Desktop\EMP_fabrika26-7"
   ```
3. Nis serverin (herën e parë krijohen vetë të dhënat e demonstrimit):
   ```powershell
   npm start
   ```
   Duhet të shohësh `Hape në shfletues:  http://localhost:3000`.
4. Hape http://localhost:3000 dhe hyr me një llogari nga `DEMO.md`.
5. Ndalo me `Ctrl + C`.

Nuk ka nevojë për `npm install`: projekti përdor vetëm Node.js (pa pako të jashtme).

### Komanda të tjera

| Komanda | Çka bën |
|---|---|
| `npm test` | Lëshon 84 provat automatike (orari, pushimet, porositë, montimet, pagat, biseda, kopjet, mjedisi real) |
| `npm run load-test` | Prova me 60 përdorues njëkohësisht (T65) në databazë të përkohshme; raporti në `docs/PROVA_NGARKESES.md` |
| `npm run backup` / `npm run restore-test` | Kopje rezervë tani / provë rikthimi pa rrezik (krahason numrat) |
| `npm run reset` | Fshin databazën e demonstrimit dhe e krijon nga e para |
| `$env:HOST="0.0.0.0"; npm start` | Hap serverin edhe për telefonat në të njëjtin rrjet Wi-Fi (vetëm për prova) |

Nëse porta 3000 është e zënë, serveri e thotë qartë. Ndize në portë tjetër me `$env:PORT=3001; npm start`.

Databaza ruhet në `data\trendy.db` (SQLite), fotot e daljeve në `data\photos`. Rifreskimi i faqes ose rinisja e serverit nuk i humb të dhënat.

## Data e demonstrimit

Demonstrimi është ndërtuar për **të enjten, 17 dhjetor 2026** (dita para dërgesës së TH-024). Në meny shfaqet etiketa "Demo · Simulim"; ora e ditës është ora reale. Admini mund ta ndryshojë ose ta heqë te **Cilësimet → Demonstrimi**. Në mjedisin real kjo mundësi nuk ekziston.

Pamja e vjetër (para V3) hapet te `http://localhost:3000/v2/` me të njëjtat të dhëna.

**Instalimi si aplikacion:** menyja e profilit → "Instalo aplikacionin" (Edge/Chrome në kompjuter dhe Android); në iPhone: Safari → Share → Add to Home Screen. Në telefon duhet HTTPS.

## Çka mund të provosh menjëherë

1. **Hyrja 07:58** – hyr si `gent` → Ballina: orari aktiv dhe hyrja e sotme. Orari llogaritet nga 08:00.
2. **Përqindja 50% me 6 orë shtesë** – hyr si `dreni` → Ballina: rrethi 50% dhe 6 orë shtesë; hollësitë te Orari. Asnjë shumë në euro.
3. **Pushimi i verës i rezervuar** – hyr si `arben` → Pushimet: 2027 ka 10 të drejta, 7 të rezervuara (9–17 gusht), 3 të lira.
4. **Rrjedha e pushimit** – si `bleri` → Pushimet → Kërko pushim → zgjidh datat → Dërgo. Pastaj si `menaxheripro` → Punëtorët → Pushimet → Aprovo. Bleri sheh njoftimin, kalendarin dhe bilancin e ri.
5. **Terminali** – si `admin` ose `pronari` → Cilësimet → Demonstrimi (terminali, Simulim): zgjidh kartelën dhe "Hyrje në punë / Dalje nga puna / Lëvizje për punë". Provo "Pa rrjet" dhe "Ridërgo tani": secila ngjarje ruhet vetëm një herë.
6. **Pasqyra** (si `pronari`) ose **Sot** (si `menaxheri`): numrat e ditës dhe çka kërkon vendim.
7. **Porosia TH-024** – si `menaxheri` → Prodhimi → Porositë → TH-024: "24 kuzhinë gati", historia e sharrës 22/24 dhe e materialit, "Konfirmo paketimin" 10/10.
8. **Repartet** – si `gent` → Puna: TH-025 në sharrë; FILLO / VAZHDO / PËRFUNDO PUNËN me sasi, RAPORTO PROBLEM, "Pezullo me arsye". Si `kreshnik` sheh vetëm kantimin.
9. **Planifikimi** – si `menaxheri` → Terreni → Plani i ekipeve (18.12): dy vizita të Ekipit A; "Publiko planin". Provo të shtosh Besën (me pushim) → konflikt.
10. **Montimet** – vendos datën e demonstrimit 18.12, hyr si `arben` → Ballina: "Konfirmo nisjen", PËRFUNDO PUNËN → "Montimi përfundoi" / "Ka vazhdim" → ku shkon tani. Vetëm "Përfundoj orarin këtu" hap kamerën me dy pamje (kërkon kamerë dhe `localhost` ose HTTPS).
11. **Verifikimi i daljeve** – si `menaxheri` → Terreni → Verifikimet: VERIFIKO, PËR SHQYRTIM, Korrigjo orën, fotot.
12. **Pagat** – si `arkatarja` → Pagat → Nëntor 2026 → "Cash në pritje": Genti 850 € neto, 650 € bankë e konfirmuar, 200 € mbetur → Cash → "Regjistro pagesën" → 0 €. Asnjë buton nuk dërgon para.
13. **Llogaritja e dhjetorit** – si `menaxheripro` → Financat (Dhjetor, parashikim) → "Llogarit muajin": Teuta (bruto) mbetet "Për verifikim" pa neto, të tjerët vazhdojnë; "Përfundo llogaritjen" për çdo person, pastaj "Mbyll muajin".
14. **Biseda** – si `bleri` → Mesazhet: biseda me Fatmirin (Lexuar). Shkruaj një mesazh; hyr si `menaxheri` në një shfletues tjetër – mesazhi shfaqet pa rifreskim. Nga porosia: "Bisedo për këtë porosi".
15. **Pyet asistentin** – ikona e ndihmës lart. Provo si `dreni` "pse kam 50% edhe 6 orë shtesë?", si `showroom2` "Kush shkon nesër në Suharekë?", si `menaxheri` "sa është rroga e Gentit?" (refuzohet).
16. **Kopjet rezervë dhe fjalëkalimi** – si `admin` → Cilësimet → Kopjet → kopje e re. Cilësimet → Përdoruesit → "Fjalëkalim i përkohshëm" për një punëtor: në hyrjen e radhës ai duhet të zgjedhë fjalëkalim personal.
17. **Terminalet** – në një dritare tjetër: `node tools/isapi-sim.js` (terminal Hikvision i simuluar në portën 8090). Si `admin` → Cilësimet → Terminalet → "Shto terminal" → Tërheqje, `http://127.0.0.1:8090`, `admin` / `Prove-2026` → "Provo lidhjen" → "Merr ngjarjet tani". Në simulator shkruaj `in CARD-1003`, `none CARD-1003`, `offline`, `online`.

## Mjedisi real (për përdorim me të dhëna reale)

Udhëzuesi i plotë: [docs/PUBLIKIMI.md](docs/PUBLIKIMI.md). Shkurt: `copy .env.example .env` → `APP_ENV=production` + HTTPS → `npm run setup -- --owner emri.mbiemri` → `npm run check` → `npm run start:real`. Krahasimi i terminaleve para blerjes: [docs/KRAHASIMI_TERMINALEVE.md](docs/KRAHASIMI_TERMINALEVE.md).


## Struktura

```
server/            API (Node.js http), logjika dhe lejet në server
  migrations/      migrimet e databazës (SQL)
  time.js          ora e Kosovës (Europe/Belgrade, me ndryshimin sezonal), kohët në UTC
  calendar.js      plani i ditës: ndërrimi personal me vlefshmëri, e shtuna e parë, festat
  attendance.js    intervalet nga ngjarjet origjinale, minutat e njohura, rastet
  progress.js      përqindja mujore
  leave.js         pushimet, bilanci, aprovimi në një transaksion
  terminal.js      pranimi i ngjarjeve nga terminali (simulator / përshtatës)
  dashboard.js     "Sot në Trendy Home", disponueshmëria, punët e planifikuara
  orders.js        porositë, fazat e prodhimit, paketimi, problemet dhe eskalimi
  planning.js      ekipet, vizitat, konfliktet, publikimi, "U kry / Ka vazhdim"
  field.js         dita e monterit, hyrja me telefon, "Përfundo orarin tim", fotot, verifikimi
  routes2.js       rrugët e API-së së Fazës 2
  payroll.js       pagat: llogaritja, sqarimi, konfirmimet bankë/cash, korrigjimet, mbyllja, deklarata, CSV
  chat.js          biseda private me gjendjet Dërguar / Dorëzuar / Lexuar dhe pritjen live
  push.js          njoftimet push (Web Push, VAPID; çelësat vetëm në server)
  assistant.js     "Pyet asistentin": udhëzim sipas rolit; Claude opsional me ANTHROPIC_API_KEY
  routes3.js       rrugët e API-së së Fazës 3
  config.js        konfigurimi nga .env, kontrollet para nisjes së mjedisit real
  backup.js        kopja rezervë (live), verifikimi, rikthimi, afati i ruajtjes
  setup.js         krijimi i databazës reale dhe i pronarit të parë
  cli.js           backup · restore · restore-test · check · reset-password · add-terminal
  routes4.js       fjalëkalimi personal, rikthimi i aksesit, kopjet nga paneli, /api/health
  isapi.js         përshtatësi Hikvision ISAPI: push, tërheqje me Digest, ora, ngjarjet pa drejtim, biometria e bllokuar
  secrets.js       kodimi i fjalëkalimeve të pajisjeve (AES-GCM)
  routes5.js       terminalet reale: regjistrimi, çelësat, lidhja, ngjarjet
  app.js           rrugët e API-së dhe kontrolli i lejeve
web/               index.html + v3/ = aplikacioni (PWA); v2/ dhe app.js, phase2–5.js = pamja e vjetër rezervë; i18n.js; sw.js = njoftimet dhe hapja pa rrjet
tools/load-test.js prova e ngarkesës me 60 përdorues
tools/isapi-sim.js terminal Hikvision i simuluar (Simulim) për prova pa pajisje
docs/              udhëzuesi i publikimit, krahasimi i terminaleve, raporti i ngarkesës
test/              provat automatike (node:test)
SPEC.md            specifikimi i plotë
PROGRESI.md        regjistri i kërkesave dhe provave, gjendja, hapi i rifillimit
DEMO.md            llogaritë e demonstrimit
```

## Siguria

- Fjalëkalimet ruhen me scrypt; seancat me kuki `HttpOnly; SameSite=Strict`, 12 orë; 5 tentime të gabuara bllokojnë 15 minuta.
- Çdo rrugë e API-së kontrollon lejen në server. Çaktivizimi mbyll seancat dhe kartelën menjëherë.
- Terminali real autentikohet me çelës pajisjeje (`X-Terminal-Key`) ose me adresë push me token, jo me llogari përdoruesi. Fjalëkalimi i pajisjes ruhet i koduar dhe nuk del nga API-ja. Ngjarjet me njohje fytyre bllokohen në server.
- Çdo veprim i rëndësishëm shkon në `audit_log` (autori, koha, para/pas, arsyeja); qasjet në pagë në `sensitive_access_log`.
- Pagat: menaxheri i thjeshtë s'i sheh (ekran, API, eksport, asistent); arkatarja konfirmon, por s'ndryshon tarifat; personi që përfundon llogaritjen s'e konfirmon pagesën. Çdo qasje regjistrohet.
- Asistenti AI (opsional): vendos `ANTHROPIC_API_KEY` vetëm në server (`$env:ANTHROPIC_API_KEY="..."; npm start`). Modeli merr vetëm pyetjen, rolin dhe udhëzimin e lejuar – asnjë foto, dokument mjekësor apo listë pagash. Pa çelës punon udhëzimi i integruar.
- Mjedisi real nuk niset pa HTTPS, me databazën demo, me fjalëkalimin demo ose me terminale "Simulim". Pas HTTPS kukia merr `Secure` dhe shtohet HSTS.
- Llogaritë e reja dhe rikthimi i aksesit japin fjalëkalim të përkohshëm që duhet ndryshuar para çdo veprimi tjetër.
- Kopja rezervë bëhet çdo ditë dhe kontrollohet; rikthimi provohet me `npm run restore-test` para të dhënave reale. `.env` dhe çelësat mbeten vetëm në server.
