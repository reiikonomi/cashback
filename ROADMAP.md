# Cashback & Marketplace Delivery — Përshkrimi i MVP-së & Plani i Zhvillimit

## Tabela e Përmbajtjes

1. [Përmbledhje e MVP-së](#përmbledhje-e-mvp-së)
2. [Arkitektura](#arkitektura)
3. [Funksionalitetet ne MVP](#funksionalitetet-aktuale)
4. [Plani për Zhvillim](#plani-për-prodhim)
5. [Fazat (Milestones)](#fazat-milestones)

---

## Përmbledhje e MVP-së

**Cashback & Marketplace Delivery** është një platformë mobile-first që lidh bizneset lokale me klientët. Përdoruesit kerkojne bizneset, porosisin produkte dhe shërbime, dhe fitojnë cashback në çdo blerje. Bizneset menaxhojnë katalogun e tyre, përpunojnë porositë nëpërmjet një cikli të plotë, dhe marrin pagesa nëpërmjet PayPal.

### Tre Role Përdoruesish

| Roli | Përshkrimi |
|------|------------|
| **Përdorues** | Shfleton bizneset, porosit produkte, fiton cashback, ndjek porositë |
| **Biznes** | Regjistron biznesin, menaxhon produkte/kategori, përpunon porositë, pranon pagesa |
| **Admin** | Mbikëqyrje e platformës (aktualisht e skicuar, do të ndërtohet plotësisht) |

### Vlera Kryesore

- **Për Përdoruesit**: Fitoni cashback (i konfigurueshëm për çdo biznes, zakonisht 3–8%) në çdo porosi
- **Për Bizneset**: Aksesoni një marketplace klientësh, merrni pagesa direkt, menaxhoni operacionet nga një panel i vetëm
- **Për Platformën**: Fitoni një tarifë platforme në çdo transaksion (e konfigurueshme, default 1%)

---

## Arkitektura

### Backend — NestJS

- **Framework**: NestJS 11 (Node.js / TypeScript)
- **Databazë**: PostgreSQL me TypeORM 0.3
- **Autentifikimi**: JWT nëpërmjet Passport.js me guarda bazuar në role
- **Pagesat**: Pattern Abstrakt Gateway — mbështet si Stripe ashtu edhe PayPal
- **Prefiksi i API**: `/api/v1`
- **8 Module Domain**: Auth, Users, Businesses, Products, Orders, Rewards, Payments

### Frontend — Flutter

- **Framework**: Flutter SDK ^3.11.0 (cross-platform: iOS, Android)
- **Menaxhimi i State**: Provider + ChangeNotifiers
- **Klienti HTTP**: Dio me interceptors për JWT
- **UI i Pagesave**: Formë karte (PayPal Advanced Checkout) + ridrejtim PayPal (WebView)

### Pattern-i i Gateway-t të Pagesave

Backend-i implementon një ndërfaqe abstrakte `PaymentGateway` me dy implementime konkrete:

- **PayPalGateway** (aktualisht aktiv): Orders API v2, përpunim kartash nëpërmjet confirm-payment-source, onboarding i tregtarëve bazuar në email
- **StripeGateway** (i disponueshëm): PaymentIntents, Connect Express, bazuar në webhook

Ndërrimi midis gateway-ve është një variabël e vetme: `PAYMENT_GATEWAY=paypal|stripe`.

---

## Funksionalitetet Aktuale

### Autentifikimi & Përdoruesit
- [x] Regjistrim me email/fjalëkalim me zgjedhjen e rolit (Përdorues, Biznes, Admin)
- [x] Autentifikim bazuar në JWT me rifreskimin e token-it
- [x] Guarda kontrolli aksesi bazuar në role
- [x] Endpoint-i i profilit të përdoruesit

### Menaxhimi i Biznesit
- [x] Regjistrim biznesi me NIPT, emër, përshkrim, adresë, qytet, telefon
- [x] Përqindje cashback e konfigurueshme për çdo biznes (1–20%)
- [x] Fluksi i statusit të biznesit (Në Pritje → Verifikuar → Refuzuar/Pezulluar)
- [x] Profili i biznesit + shfletimi i katalogut të produkteve (publik)

### Katalogu i Produkteve
- [x] Produkte me emër, përshkrim, çmim, URL imazhi, toggle aktiv/joaktiv
- [x] Kategori produktesh për çdo biznes me renditje
- [x] Operacione CRUD për pronarët e biznesit
- [x] Çmimi i ruajtur në centë për saktësi

### Sistemi i Porosive
- [x] Flow i plotë i gjendjes: Krijuar → Në Pritje Pagese → Paguar → Konfirmuar → Duke u Përgatitur → Në Rrugë → Dorëzuar
- [x] Gjithashtu mbështet: Anuluar, Rimbursuar
- [x] Artikujt e porosisë janë fotografi të pandryshueshme (ruan çmimin në momentin e blerjes)
- [x] Llogaritje automatike e nëntotalit, tarifës së platformës, shumës së cashback-ut
- [x] Adresë dhe shënime dorëzimi
- [x] Opsioni pagese me para në dorë (anashkalon fluksin e pagesave)
- [x] Bllokimi pesimist për përditësimet konkurruese të porosive

### Pagesat
- [x] Fluksi i ridrejtimit PayPal (bazuar në WebView)
- [x] PayPal Advanced Checkout — numri i kartës, skadenca, CVV futet direkt në aplikacion
- [x] Trajtimi 3D Secure për pagesat me kartë (ridrejtim WebView për verifikim)
- [x] Onboarding i tregtarëve bazuar në email (biznesi jep email-in PayPal → përdoret si payee)
- [x] Kapja e pagesës me sinkronizimin e statusit të porosisë
- [x] Endpoint webhook për njoftimet asinkrone të pagesave
- [x] Mundësia e rimbursimit
- [x] Pattern gateway me Stripe të disponueshëm si alternativë

### Shpërblimet / Cashback
- [x] Cashback-u llogaritet në krijimin e porosisë bazuar në përqindjen e cashback-ut të biznesit
- [x] Cashback-u lëshohet në balancën e pritjes kur porosia dorëzohet
- [x] Vonesë lëshimi e konfigurueshme (parazgjedhja 72 orë) — në pritje → e disponueshme
- [x] Regjistri i shpërblimeve me historikun e plotë të transaksioneve
- [x] Shfaqja e bilancit: shpërblimet në pritje vs. të disponueshme
- [x] Llojet e hyrjeve: CASHBACK_EARNED, CASHBACK_RELEASED, WITHDRAW_REQUESTED, WITHDRAW_COMPLETED, WITHDRAW_FAILED, CASHBACK_REVERSAL

### Ekranet e Aplikacionit Flutter
- [x] Auth: Identifikim, Regjistrim
- [x] Përdorues: Kryefaqe (lista e bizneseve + karta e shpërblimeve), Detaji i Biznesit, Shporta, Lista e Porosive, Shpërblimet/Regjistri
- [x] Biznes: Paneli (statistika, info biznesi, konfigurimi i pagesave), Produktet (CRUD), Porositë (menaxhimi i gjendjes)
- [x] Pagesa: Zgjedhësi i metodës (Kartë vs PayPal), forma e kartës, ridrejtim WebView, trajtimi 3DS, gjendjet sukses/gabim
- [x] Ekrani splash me identifikim automatik

### Të Dhëna Test (Seed)
- [x] 7 përdorues testimi (1 admin, 3 pronarë biznesi, 3 klientë)
- [x] 3 biznese (2 verifikuar, 1 në pritje)
- [x] 6 kategori produktesh, 18 produkte
- [x] 5 porosi në gjendje të ndryshme
- [x] 8 hyrje në regjistrin e shpërblimeve

---

## Plani për Zhvillim

### 1: Forcimi i Bazës se appit

**Qëllimi**: Bërja e funksionaliteteve ekzistuese të sigurta dhe të publikueshme.

#### 1.1 Databaza & Infrastruktura
- [ ] Shto konfigurimin e pool-it të lidhjeve të databazës
- [ ] Konfiguro Docker Compose për zhvillim lokal (app + PostgreSQL + Redis)
- [ ] Konfiguro `.env` specifikë për mjedise (dev, staging, production)
- [ ] Konfiguro pipeline CI/CD (GitHub Actions ose GitLab CI)
- [ ] Deplojo backend-in në cloud (AWS ECS, Railway, ose Render)
- [ ] Konfiguro PostgreSQL të menaxhuar (AWS RDS, Supabase, ose Neon)

#### 1.2 Siguria
- [ ] Rate limit në endpoint-et e auth-it (throttler)
- [ ] Validim i hyrjeve me class-validator në të gjitha DTO-të
- [ ] Helmet për header-at e sigurisë HTTP
- [ ] Konfigurim CORS vetëm për origjina prodhimi
- [ ] Kërkesa për forcën e fjalëkalimit
- [ ] Rotacion i refresh token-it
- [ ] Bllokimi i llogarisë pas tentativave të dështuara
- [ ] Sanitizimi i përgjigjeve të gabimit (pa stack traces në prodhim)
- [ ] Konsiderata PCI DSS — të dhënat e kartës asnjëherë nuk prekin diskun ose log-et

#### 1.3 Verifikimi i Webhook-ut PayPal
- [ ] Implemento verifikimin e nënshkrimit të webhook-ut PayPal (`POST /v1/notifications/verify-webhook-signature`)
- [ ] Konfiguro ngrok ose URL prodhimi për dorëzimin e webhook-ut
- [ ] Shto çelësa idempotence për të parandaluar përpunimin dyfish

#### 1.4 Logimi & Monitorimi
- [ ] Logim i strukturuar (Winston ose Pino)
- [ ] Gjurmim i kërkesave/përgjigjeve me ID korrelacioni
- [ ] Endpoint kontrolli shëndetit
- [ ] Gjurmim errorresh (Sentry)
- [ ] APM bazë (kohët e përgjigjes, normat e gabimeve)

---

### 2: Kompletimi i Funksionaliteteve Kryesore

**Qëllimi**: Plotësimi i funksionaliteteve që mungojnë para lançimit.

#### 2.1 Paneli i Adminit
- [ ] Ekrani i panelit Admin në Flutter
- [ ] Fluksi i verifikimit të bizneseve (aprovo/refuzo bizneset në pritje)
- [ ] Menaxhimi i përdoruesve (shiko, pezullo, çaktivizo)
- [ ] Pasqyrimi i porosive në të gjitha bizneset
- [ ] Analitika në nivel platforme (GMV, porositë totale, përdorues aktivë)
- [ ] Administrimi i shpërblimeve (rregullime manuale, kthime)
- [ ] Konfigurim sistemi (cashback %, tarifa platformës, vonesa e lëshimit)

#### 2.2 Sistemi i Tërheqjeve
- [ ] Implemento endpoint-in e kërkesës për tërheqje
- [ ] Përpunimi i tërheqjeve (PayPal Payouts API ose transfertë bankare manuale)
- [ ] Validimi i shumës minimale të tërheqjes
- [ ] Ekrani i historikut të tërheqjeve në Flutter
- [ ] Fluksi i aprovimit nga admini për tërheqjet
- [ ] Planifikim automatik i tërheqjeve (opsional)

#### 2.3 Automatizimi i Lëshimit të Cashback-ut
- [ ] Cron job / detyrë e planifikuar nëpërmjet `@nestjs/schedule`
- [ ] Ekzekutimi i `releasePendingCashback()` çdo orë
- [ ] Njoftim kur cashback-u lëshohet në balancën e disponueshme
- [ ] Vonesë lëshimi e konfigurueshme për çdo biznes (mbishkruan parazgjedhjen globale)

#### 2.4 Menaxhimi i Dorëzimit
- [ ] Tarifa dorëzimi të konfigurueshme për çdo biznes (normë fikse, bazuar në distancë, ose falas mbi një prag)
- [ ] Vlerësime të kohës së dorëzimit
- [ ] Konfigurim i zonave / rrezes së dorëzimit
- [ ] Opsionale: Roli i dedikuar i korierit

#### 2.5 Njoftimet
- [ ] Njoftime push (Firebase Cloud Messaging)
- [ ] Njoftime për ndryshimin e statusit të porosisë
- [ ] Njoftime për cashback të fituar/lëshuar
- [ ] Biznes: alarm për porosi të re
- [ ] Qendër njoftimesh brenda aplikacionit

---

### 3: Përvoja e Përdoruesit & Rritja

**Qëllimi**: Polish i aplikacionit për lançimin publik dhe shtimi i funksionaliteteve që nxisin rritjen.

#### 3.1 Kërkim & Zbulim
- [ ] Kërkim full-text për biznese dhe produkte
- [ ] Sistem kategorish/filtrash (lloji i kuzhinës, vendndodhja, cashback %)
- [ ] Rendit sipas cashback %, distancës, popullaritetit, vlerësimit
- [ ] Bizneset e vizituara së fundi
- [ ] Biznese të theksuara / të promovuara

#### 3.2 Analitika e Biznesit
- [ ] Panel i të ardhurave (grafiqe ditore, javore, mujore)
- [ ] Analitika e produkteve popullore
- [ ] Demografia e klientëve
- [ ] Analiza e kostos së cashback-ut
- [ ] Normat e konvertimit të porosive

#### 3.3 Profili & Cilësimet e Përdoruesit
- [ ] Redaktimi i profilit (emri, telefoni, avatari)
- [ ] Adresa dorëzimi të ruajtura (libri i adresave)
- [ ] Riporositja (porositje e shpejtë nga historiku)
- [ ] Bizneset e preferuara
- [ ] Cilësimet e aplikacionit (njoftimet, gjuha, monedha)

#### 3.4 Vlerësimet & Komentet
- [ ] Vlerëso bizneset dhe produktet pas dorëzimit
- [ ] Shfaqja e vlerësimit të biznesit në listim
- [ ] Moderimi i komenteve nga admini

#### 3.5 Promocionet & Fushatat
- [ ] Rritje cashback-u me kohë të kufizuar (p.sh. "Cashback i dyfishtë në fundjavë")
- [ ] Kode promocionale / kupona zbritjesh
- [ ] Bonus i porosisë së parë
- [ ] Program referimi (fto miq, fito cashback bonus)

---

### 4: Shkallëzim & Funksionalitete të Avancuara

**Qëllimi**: Trajtimi i rritjes, optimizimi i performancës, dhe shtimi i aftësive të avancuara.

#### 4.1 Performanca & Shkallëzimi
- [ ] Cache Redis për të dhëna të nxehta (listat e bizneseve, kataloget e produkteve)
- [ ] Replikat e databazës për lexim
- [ ] CDN për imazhe (Cloudflare R2 ose S3 + CloudFront)
- [ ] Paginim i përgjigjeve API në të gjitha endpoint-et e listave
- [ ] Optimizim i query-ve të databazës dhe auditim i indekseve

#### 4.2 Menaxhimi i Imazheve
- [ ] Ngarkim imazhesh për bizneset (logo, foto kopertine)
- [ ] Ngarkim imazhesh për produktet
- [ ] Kompresim imazhesh dhe gjenerim miniaturash
- [ ] Integrim me ruajtje cloud (S3 / Cloudflare R2)

#### 4.3 Multi-Currency & Lokalizim
- [ ] Mbështetje për EUR dhe ALL (Lek Shqiptar)
- [ ] Mbështetje shumëgjuhëshe në aplikacion (Shqip + Anglisht)
- [ ] Formatim monedhe sipas lokalit

#### 4.4 Funksionalitete në Kohë Reale
- [ ] WebSocket / SSE për ndjekje të drejtpërdrejtë të porosive
- [ ] Njoftime porosish në kohë reale për bizneset
- [ ] Përditësime të drejtpërdrejta të statusit të dorëzimit
- [ ] Chat midis klientit dhe biznesit (opsionale)

#### 4.5 OCR Faturash (E Ardhme)
- [ ] Ngarko foto të faturës fizike për blerje në dyqan
- [ ] Përpunim OCR (Google Vision API / AWS Textract)
- [ ] Radhë rishikimi admin për verifikimin e faturave
- [ ] Cashback i lëshuar në faturat e verifikuara (lidh online + offline)

#### 4.6 Ligjore & Compliance
- [ ] Kushtet e shërbimit dhe politika e privatësisë
- [ ] Eksport dhe fshirje të dhënash sipas GDPR
- [ ] Integrim raportimi tatimor shqiptar
- [ ] Verifikim KYC i biznesit
- [ ] Gjurmë auditimi transaksionesh

---

## Fazat (Milestones)

### Faza 1: Baza e Zhvillimit (2–3 javë) - 3000 EUR
> Bëje aplikacionin të publikueshem dhe të sigurt

| Detyra | Prioriteti |
|--------|------------|
| Migrime databaze (zëvendëso synchronize) | Kritik |
| Forcim sigurie (kufizim ritmi, helmet, CORS) | Kritik |
| Pipeline CI/CD | I Lartë |
| Deplojim në cloud (backend + databazë) | I Lartë |
| Logim i strukturuar + Sentry | I Lartë |
| Verifikimi i webhook-ut PayPal | Mesatar |
| Health Check + monitorim bazë | Mesatar |

**Rezultati**: Backend-i që funksionon në cloud, i aksesueshëm nga aplikacioni celular, me gjurmim të duhur gabimesh.

---

### Faza 2: Admin + Tërheqje (2–3 javë) - 3000 EUR
> Kompletimi i ciklit të biznesit — bizneset paguhen, admini menaxhon platformën

| Detyra | Prioriteti |
|--------|------------|
| Paneli Admin (verifikimi i bizneseve, menaxhimi i përdoruesve) | Kritik |
| Kërkesa për tërheqje + përpunim | Kritik |
| Cron job për lëshimin e cashback-ut | I Lartë |
| Konfigurim i tarifave të dorëzimit | I Lartë |
| Njoftime push (statusi i porosisë) | Mesatar |

**Rezultati**: Admini mund të verifikojë bizneset, përdoruesit mund të tërheqin cashback-un, bizneset marrin pagesa nga fillimi në fund.

---

### Faza 3: Polish i UX-it (2–3 javë) - 3000 EUR
> Bëje aplikacionin të bukur para lançimit publik

| Detyra | Prioriteti |
|--------|------------|
| Kërkim & zbulim (filtra, renditje, full-text) | I Lartë |
| Ngarkim imazhesh (biznese + produkte) | I Lartë |
| Redaktim profili + adresa të ruajtura | I Lartë |
| Vlerësime & komente | Mesatar |
| Riporositje | Mesatar |
| Fluksi i hyrjes në aplikacion | Mesatar |

**Rezultati**: Aplikacioni është i plotë në funksionalitete dhe i lustruar për testim beta me përdorues realë.

---

### Faza 4: Përgatitja për Lançim (1–2 javë) - 3000 EUR
> Kontrollet finale para publikimit

| Detyra | Prioriteti |
|--------|------------|
| Dorëzim në App Store / Play Store | Kritik |
| Kushtet e shërbimit + politika e privatësisë | Kritik |
| Kredenciale prodhimi PayPal | Kritik |
| Testim ngarkese | I Lartë |
| Integrim analitike (PostHog / Mixpanel) | Mesatar |
| Testim beta me 5–10 biznese reale | I Lartë |

**Rezultati**: Aplikacioni aktiv në dyqane, 5–10 biznese pilote të regjistruara.

---

### Faza 5: Feature te tjera (2-3 jave) - 3000 EUR
> Iterim pas lançimit bazuar në feedback-un e përdoruesve

| Detyra | Prioriteti |
|--------|------------|
| Motori i promocioneve (rritje cashback, kode promo) | I Lartë |
| Programi i referimit | I Lartë |
| Paneli analitik i biznesit | Mesatar |
| Ndjekje porosish në kohë reale (WebSockets) | Mesatar |
| OCR faturash për blerje offline | I Ulët |
| Shumëgjuhësi (Shqip/Anglisht) | Mesatar |
| Cache Redis + optimizim performance | Mesatar |

**Rezultati**: Shkallëzim në 50+ biznese dhe 1000+ përdorues aktivë.

### Faza 6: Rritje & Shkallëzim (Në Vazhdim) - E diskutueshme
> Iterim pas lançimit bazuar në feedback-un e përdoruesve

| Detyra | Prioriteti |
|--------|------------|
| Motori i promocioneve (rritje cashback, kode promo) | I Lartë |
| Programi i referimit | I Lartë |
| Paneli analitik i biznesit | Mesatar |
| Ndjekje porosish në kohë reale (WebSockets) | Mesatar |
| OCR faturash për blerje offline | I Ulët |
| Shumëgjuhësi (Shqip/Anglisht) | Mesatar |
| Cache Redis + optimizim performance | Mesatar |

**Rezultati**: Shkallëzim në 50+ biznese dhe 1000+ përdorues aktivë.

---

## Përmbledhje

MVP-ja është një marketplace cashback plotësisht funksional me:
- **3 role** (Përdorues, Biznes, Admin)
- **8 module backend** me CRUD të plotë
- **Cikël i plotë i porosisë** me makinë gjendjes
- **Pagesa PayPal** (ridrejtim + kartë) me abstragim gateway
- **Sistem shpërblimesh cashback** me bilanc në pritje/të disponueshëm + regjistër
- **Aplikacion Flutter cross-platform** me të gjitha ekranet kryesore

Rruga drejt prodhimit kërkon **~10–12 javë** zhvillim të fokusuar në 5 faza, pasuar nga iterim i vazhdueshëm pas lançimit.
- **Bashkangjitur do te keni dhe nje MVP qe eshte pa pagese.**
- **Per fillimin e projektit duhet parapagese e fazes se pare (3000 EUR). Dhe ne vijim paguhet paraprakisht per cdo faze zhvillimi.**
- **Per fazen 6 do te biem dakord per nje vlere mujore suporti.**
