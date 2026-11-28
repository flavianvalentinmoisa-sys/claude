# Fier — specificație de construcție

Aplicație web pentru notarea antrenamentelor de forță. Este gândită mai întâi pentru telefon, cu un panou clar pe desktop.

> Stare: **ciornă, așteaptă aprobarea**. Nu există încă niciun rând de cod. După aprobare, construcția urmează ordinea din secțiunea 12.

---

## Cuprins

1. Produsul pe scurt
2. Direcția de design
3. Ecrane
4. Fluxuri principale
5. Modelul de date
6. Rute API
7. Autentificare și izolarea datelor
8. Reguli de calcul (precompletare, serie săptămânală, set de vârf, unități)
9. Infrastructură: Docker Compose, Caddy, variabile de mediu
10. Scriptul de seed pentru contul demo
11. Plan de testare
12. Ordinea de construcție
13. Întrebări deschise

---

## 1. Produsul pe scurt

**Pentru cine:** oameni care merg la sală de 2–5 ori pe săptămână, lucrează cu greutăți libere și aparate și vor să știe ce au ridicat data trecută.

**Treaba principală:** între două seturi, cu respirația tăiată și telefonul într-o mână, notezi setul în mai puțin de 5 secunde. Totul în rest (istoric, grafice, rutine) servește acel moment sau se uită înapoi la el.

**Ce intră în prima versiune**

| Zonă | Conținut |
|---|---|
| Cont | Creare cont, intrare, ieșire, cu email și parolă |
| Exerciții | Listă căutabilă cu ~60 de exerciții de bază, plus exerciții proprii |
| Seturi | Repetări, greutate (kg sau lb), dată; editare și ștergere; precompletare din setul anterior |
| Rutine | Antrenamente reutilizabile (ex. Împins, Tras, Picioare) cu exerciții în ordine; pornire cu o atingere |
| Istoric | Antrenamente recente, serie săptămânală, grafic cu setul de vârf pe exercițiu |
| Interfață | Limba română, telefon și desktop, temă deschisă și închisă |

**Ce nu intră acum:** cronometru de pauză cu notificări, mod offline complet, aplicație nativă, partajare socială, recuperare parolă prin email (vezi întrebările deschise).

---

## 2. Direcția de design

### 2.1 De unde vine identitatea

Lumea subiectului: bara olimpică, discurile colorate, magneziul, tabla albă pe care antrenorul scrie „5×5 @ 100”. Cel mai caracteristic obiect din lumea asta este **bara încărcată cu discuri**. Discurile de competiție au culori standard (roșu 25 kg, albastru 20, galben 15, verde 10, alb 5), pe care oricine a intrat într-o sală le recunoaște.

De aici vine singurul element îndrăzneț al aplicației: **fiecare greutate de la exerciții cu bara este afișată și ca bară încărcată**, văzută din profil, cu discurile pe o parte. Nu e decor: îți spune exact ce discuri pui pe bară pentru setul următor. Restul interfeței e liniștit, tehnic și disciplinat, ca un carnet de antrenament bine ținut.

### 2.2 Culori

Fundal de oțel rece, nu crem; text grafit; o singură culoare de acțiune, luată din discul albastru. Culorile discurilor apar **doar** în vizualizarea barei și în graficul de progres, ca să-și păstreze sensul.

| Nume | Hex (temă deschisă) | Hex (temă închisă) | Rol |
|---|---|---|---|
| Oțel | `#E3E6E8` | `#1B1F22` | Fundalul paginii |
| Placă | `#F7F8F9` | `#252A2E` | Suprafețe (foi, rânduri, panouri) |
| Grafit | `#1C2125` | `#E6E9EB` | Text principal |
| Zgârietură | `#5B656D` | `#9AA4AC` | Text secundar, axe, bordurile câmpurilor |
| Disc albastru | `#0B4FA8` | `#5B9BFF` | Acțiunea principală, focus, linia din grafic |
| Disc roșu | `#C42B2B` | `#FF6B6B` | Ștergere și erori (și discul de 25 kg) |

Culorile discurilor în vizualizarea barei (identice în ambele teme, cu contur de 1 px în culoarea Grafit ca discul alb să se vadă pe fundal deschis):

| Disc kg | Disc lb (echivalent vizual) | Culoare |
|---|---|---|
| 25 | 55 | `#C42B2B` |
| 20 | 45 | `#0B4FA8` |
| 15 | 35 | `#E8B10E` |
| 10 | 25 | `#2E8B47` |
| 5 | 10 | `#F2F2F2` |
| 2,5 / 1,25 / 0,5 | 5 / 2,5 | `#3A3F44` (discuri mici, mai înguste) |

Toate perechile text/fundal trec de WCAG AA (4,5:1 pentru text normal). Culoarea nu poartă niciodată singură informația: lângă bară scrie mereu numărul.

### 2.3 Tipografie

O singură familie: **Archivo** (Google Fonts, variabilă pe greutate și pe lățime 62–125). Lățimea devine element de design:

| Rol | Setare | Unde |
|---|---|---|
| Cifra mare | Archivo, lățime 62 (condensat), greutate 800, cifre tabulare, 64–96 px | Greutatea și repetările în ecranul de antrenament activ |
| Titlu ecran | Archivo, lățime 100, greutate 700, 28 px mobil / 34 px desktop | Antetul fiecărui ecran |
| Titlu secțiune | Archivo, lățime 100, greutate 600, 20 px | Numele exercițiului, titluri de panou |
| Text | Archivo, lățime 100, greutate 400, 16 px, interlinie 1,5 | Tot restul |
| Text mic | Archivo, lățime 100, greutate 500, 14 px | Date, note, etichete de axe |

Scară modulară cu raport ~1,25 (14 · 16 · 20 · 25 · 31 · 39), rotunjită la valorile de mai sus. Cifrele sunt mereu tabulare, ca seturile din listă să se alinieze pe coloană. Fără majuscule pentru etichete, fără etichete puse deasupra titlurilor, fără font monospațiat. Rândurile de text au maximum ~70 de caractere.

### 2.4 Formă și spațiu

- Raze de colț pe ierarhie, nu una pentru tot: butoanele mari de acțiune 14 px; câmpurile și rândurile 8 px; jetoanele de filtru complet rotunjite; panourile de desktop 4 px.
- Fără umbre decorative. Foile care urcă de jos au o singură umbră, pentru că stau literalmente deasupra conținutului.
- Spațiere pe o grilă de 4 px. Ținte de atingere de minimum **48×48 px**; butoanele din zona degetului mare au **64 px** înălțime.
- Text aliniat la stânga peste tot. Cifrele din tabele aliniate la dreapta.

### 2.5 Mișcare

Un singur moment orchestrat: când salvezi un set, discurile „alunecă” pe bară în 180 ms și noul rând apare în lista de seturi. Orice altă mișcare răspunde unei acțiuni (deschiderea unei foi, confirmarea ștergerii cu „Anulează”). Cu `prefers-reduced-motion` totul devine instantaneu.

### 2.6 Machete

**Telefon, antrenament activ** (ecranul cel mai important; jumătatea de jos e zona degetului mare)

```
┌──────────────────────────────┐
│ ‹ Împins          38:12  Gata│  antet: rutină, durată, „Termină”
├──────────────────────────────┤
│ Împins la piept cu bara      │  exercițiul curent
│ Data trecută: 3×5 @ 80 kg    │
│                              │
│ 1   5 × 80 kg            ⋯   │  seturi deja salvate
│ 2   5 × 80 kg            ⋯   │  (atingi rândul ca să-l editezi)
│                              │
│  ▐█▌▐█▌▐▌▌━━━━━━━━━━━━━━━    │  bara: 25 + 2,5 pe parte
│                              │
├──────────────────────────────┤
│   Repetări        Greutate   │
│  ┌──┐ 5 ┌──┐  ┌──┐ 80 ┌──┐   │  cifre mari, butoane − / +
│  │− │   │+ │  │− │kg  │+ │   │  (pas: 1 rep, 2,5 kg / 5 lb)
│  └──┘   └──┘  └──┘    └──┘   │
│ ┌──────────────────────────┐ │
│ │      Salvează setul 3    │ │  64 px, culoarea Disc albastru
│ └──────────────────────────┘ │
│  ‹ Exercițiul anterior  Următorul ›│
└──────────────────────────────┘
```

**Desktop, panou** (grilă de 12 coloane, max. 1280 px)

```
┌───────────┬──────────────────────────────────────────────┐
│ Fier      │ Bună, Andrei                [Pornește antrenament]│
│           ├──────────────────────┬───────────────────────┤
│ Panou     │ Seria ta: 6 săptămâni│ Rutine                │
│ Istoric   │ ■■■■□■■■■■■■  ultimele│  Împins   Pornește    │
│ Rutine    │ 12 săptămâni          │  Tras     Pornește    │
│ Progres   ├──────────────────────┤  Picioare Pornește    │
│ Exerciții │ Progres: Genuflexiuni ▾│                       │
│           │  ╱╲__╱‾‾╲__╱‾         ├───────────────────────┤
│ Setări    │  (setul de vârf, 6 luni)│ Antrenamente recente │
│           │                       │  joi · Picioare · 18 seturi│
│           │                       │  marți · Tras · 16 seturi│
└───────────┴──────────────────────┴───────────────────────┘
```

Pe desktop, ecranul de antrenament activ e împărțit în două: în stânga lista de exerciții din antrenament, în dreapta exercițiul curent cu același panou de introducere, plus scurtături de tastatură (↑/↓ repetări, Shift+↑/↓ greutate, Enter salvează).

### 2.7 Verificarea planului față de brief

Am trecut planul prin întrebarea: „aș fi ajuns la același rezultat pentru orice aplicație de fitness?”

- **Prima variantă:** fundal aproape negru cu un accent verde-acid, cifre uriașe. Este exact estetica implicită pentru „aplicație de sport”. **Am schimbat-o** cu fundalul de oțel rece și culoarea de acțiune luată din discul albastru, pentru că vin din obiectele reale din sală.
- **Prima variantă a panoului de desktop:** carduri identice rotunjite cu umbră gri și câte un număr mare deasupra fiecăruia. **Am înlocuit-o** cu panouri cu raze mici și fără umbre, iar seria săptămânală e desenată ca rând de pătrate (o săptămână = un pătrat), nu ca un număr mare cu etichetă.
- **Tipografia:** prima tentație a fost o pereche serif + sans. Am rămas la o singură familie, cu lățimea variabilă folosită ca diferență între „cifra de pe tablă” și text.
- **Ce am păstrat ca element memorabil:** bara încărcată. E singurul loc unde designul își permite culoare multă, și are o funcție practică.

### 2.8 Ton și text

Text scurt, la persoana a doua, cu verbe simple. Butoanele spun exact ce se întâmplă, iar confirmarea folosește același cuvânt:

| Acțiune | Buton | Confirmare |
|---|---|---|
| Salvare set | „Salvează setul” | „Set salvat” |
| Ștergere set | „Șterge setul” | „Set șters. Anulează” |
| Pornire din rutină | „Pornește” | Se deschide antrenamentul |
| Terminare | „Termină antrenamentul” | „Antrenament terminat: 18 seturi, 52 min” |

Stări goale care îndeamnă la acțiune: „Încă nu ai rutine. Creează una, de exemplu Împins, Tras sau Picioare.” Erori concrete: „Parola trebuie să aibă cel puțin 10 caractere.”, nu „A apărut o eroare”.

---

## 3. Ecrane

Navigație pe telefon: bară jos cu **Acasă, Istoric, Rutine, Progres**. Când un antrenament e în curs, deasupra barei apare o bandă „Antrenament în curs: Împins, 38 min”, care te duce înapoi la el. Pe desktop, aceleași secțiuni stau într-o coloană fixă în stânga.

| # | Ecran | Rută | Conținut | Telefon | Desktop |
|---|---|---|---|---|---|
| 1 | Intră în cont | `/intra` | Email, parolă, „Intră în cont”, link spre creare cont | Formular pe toată lățimea | Formular centrat, 400 px |
| 2 | Creează cont | `/cont-nou` | Email, parolă (min. 10 caractere), unitatea preferată | Idem | Idem |
| 3 | Acasă / Panou | `/` | Antrenament în curs sau „Pornește antrenament”, rutine cu „Pornește”, seria săptămânală, ultimele 3 antrenamente | O coloană | Grilă cu panouri (vezi macheta) |
| 4 | Antrenament activ | `/antrenament/[id]` | Exercițiul curent, seturi salvate, bara, panoul de introducere, navigare între exerciții, „Adaugă exercițiu”, „Termină antrenamentul” | Panoul de introducere fixat jos | Două coloane |
| 5 | Alege exercițiul | foaie peste ecranul 4 sau 8 | Căutare (fără diacritice: „genuflexiuni” găsește „Genuflexiuni”), filtre pe grupă musculară, exerciții recente sus, „Adaugă exercițiu propriu” | Foaie pe toată înălțimea, tastatura deschisă automat | Fereastră de dialog |
| 6 | Exercițiu propriu nou | foaie | Nume, grupă musculară, echipament (bară, gantere, aparat, cablu, greutatea corpului, altele) | Foaie | Dialog |
| 7 | Editează setul | foaie | Repetări, greutate, unitate, dată, încălzire da/nu, „Salvează modificările”, „Șterge setul” | Foaie de jos | Dialog |
| 8 | Rutine | `/rutine` | Lista rutinelor cu numărul de exerciții și „Pornește”; „Rutină nouă” | Listă | Listă + editor alăturat |
| 9 | Editor rutină | `/rutine/[id]` | Nume, exerciții în ordine (trage pentru reordonare, plus butoane sus/jos pentru accesibilitate), seturi și repetări țintă opționale | Listă | Idem |
| 10 | Istoric | `/istoric` | Antrenamente grupate pe săptămâni, cu nume, dată, durată, număr de seturi, volum total; încărcare progresivă | Listă | Tabel |
| 11 | Detaliu antrenament | `/istoric/[id]` | Toate exercițiile și seturile; editare set, editare dată și notițe, ștergere antrenament | Listă | Două coloane |
| 12 | Progres | `/progres` și `/progres/[exercitiuId]` | Alegere exercițiu, grafic cu setul de vârf în timp (3 luni / 6 luni / 1 an / tot), record personal, tabel cu valorile | Grafic pe lățime, tabel dedesubt | Grafic mare + tabel lateral |
| 13 | Setări | `/setari` | Unitatea preferată, obiectiv săptămânal (1–7 antrenamente), fus orar, „Ieși din cont” | Listă | Idem |
| 14 | Pagini de eroare | `404`, `500` | Ce s-a întâmplat și un link înapoi la Acasă | | |

**Banda contului demo:** când e conectat contul demo, pe fiecare ecran apare sus o bandă permanentă: „Ești în contul demo. Datele sunt exemple și pot fi resetate oricând.”

---

## 4. Fluxuri principale

### 4.1 Antrenament pornit dintr-o rutină

1. Acasă → „Pornește” lângă rutina Împins (o atingere).
2. Serverul creează antrenamentul cu exercițiile rutinei, în ordine, și te duce la primul exercițiu.
3. Panoul de introducere e precompletat (regula din 8.1). Atingi „Salvează setul”.
4. Setul următor e precompletat cu valorile setului tocmai salvat. De cele mai multe ori atingi doar „Salvează setul” din nou.
5. „Următorul ›” trece la exercițiul următor. „Termină antrenamentul” închide sesiunea.

### 4.2 Antrenament liber

„Pornește antrenament” fără rutină → se deschide „Alege exercițiul”. Dacă notezi un set fără antrenament în curs, se creează automat „Antrenament liber” pe data de azi.

### 4.3 Editare și ștergere

Orice set, din antrenamentul curent sau din istoric, se poate edita (atingi rândul) sau șterge. Ștergerea are 6 secunde în care poți apăsa „Anulează”. Ștergerea unui antrenament întreg cere confirmare explicită.

### 4.4 Rețea slabă la sală

Salvarea unui set e optimistă: rândul apare imediat, cu un indicator discret până confirmă serverul. Dacă cererea eșuează, rândul rămâne marcat „Nesalvat. Reîncearcă” și se reîncearcă automat la revenirea conexiunii. Fiecare set nou are un `clientId` (UUID generat în browser), ca reîncercările să nu creeze dubluri.

---

## 5. Modelul de date

PostgreSQL 17, gestionat cu Prisma. Identificatori `cuid2`. Toate datele în UTC; „ziua” antrenamentului e calculată în fusul orar al utilizatorului.

**Principiu:** fiecare tabel cu date de utilizator are coloana `userId`, inclusiv tabelele „copil” (seturi, exerciții din rutină). Duplicarea e voită: orice interogare poate filtra direct `WHERE userId = ?`, fără join-uri, iar regula „totul limitat la utilizatorul conectat” devine simplu de verificat.

### 5.1 Tabele

**User**

| Câmp | Tip | Note |
|---|---|---|
| id | string (cuid) | PK |
| email | string | unic, salvat cu litere mici |
| passwordHash | string | argon2id |
| unitPreference | enum `KG`, `LB` | implicit `KG` |
| weeklyGoal | int | 1–7, implicit 3 |
| timezone | string | IANA, implicit `Europe/Bucharest` |
| isDemo | boolean | implicit `false`; `true` doar pentru contul demo |
| createdAt, updatedAt | datetime | |

**Session**

| Câmp | Tip | Note |
|---|---|---|
| id | string | PK |
| userId | FK → User | ștergere în cascadă |
| tokenHash | string | unic; SHA-256 al tokenului din cookie (tokenul brut nu se salvează) |
| expiresAt | datetime | 30 de zile, prelungit la folosire dacă a trecut mai mult de o zi |
| createdAt, lastUsedAt | datetime | |
| userAgent | string? | pentru o eventuală listă de sesiuni |

**Exercise**

| Câmp | Tip | Note |
|---|---|---|
| id | string | PK |
| userId | FK → User | obligatoriu (vezi 5.2) |
| name | string | ex. „Împins la piept cu bara” |
| nameSearch | string | nume fără diacritice, cu litere mici, pentru căutare |
| muscleGroup | enum | `PIEPT`, `SPATE`, `UMERI`, `BICEPS`, `TRICEPS`, `PICIOARE`, `FESIERI`, `ABDOMEN`, `ALTELE` |
| equipment | enum | `BARA`, `GANTERE`, `APARAT`, `CABLU`, `CORP`, `ALTELE` |
| isCustom | boolean | `false` pentru cele din catalog |
| archivedAt | datetime? | exercițiile folosite nu se șterg, se arhivează |
| createdAt | datetime | |
| | | unic: `(userId, nameSearch)`; index: `(userId, nameSearch)` cu `pg_trgm` |

**Routine**

| Câmp | Tip | Note |
|---|---|---|
| id | string | PK |
| userId | FK → User | |
| name | string | 1–40 caractere |
| notes | string? | |
| archivedAt | datetime? | |
| createdAt, updatedAt | datetime | |

**RoutineExercise**

| Câmp | Tip | Note |
|---|---|---|
| id | string | PK |
| userId | FK → User | |
| routineId | FK → Routine | cascadă |
| exerciseId | FK → Exercise | |
| position | int | 0, 1, 2… ; unic `(routineId, position)` |
| targetSets | int? | |
| targetReps | int? | |

**Workout**

| Câmp | Tip | Note |
|---|---|---|
| id | string | PK |
| userId | FK → User | |
| routineId | FK → Routine? | `null` la antrenament liber; `SET NULL` la ștergerea rutinei |
| name | string | copiat din rutină la pornire, ca istoricul să nu se schimbe dacă redenumești rutina |
| startedAt | datetime | |
| finishedAt | datetime? | `null` = în curs; cel mult unul în curs per utilizator (index unic parțial) |
| notes | string? | |
| | | index: `(userId, startedAt DESC)` |

**WorkoutExercise**

| Câmp | Tip | Note |
|---|---|---|
| id | string | PK |
| userId | FK → User | |
| workoutId | FK → Workout | cascadă |
| exerciseId | FK → Exercise | |
| position | int | unic `(workoutId, position)` |

**Set** (numit `WorkoutSet` în Prisma, ca să nu se confunde cu `Set` din JavaScript)

| Câmp | Tip | Note |
|---|---|---|
| id | string | PK |
| clientId | uuid | unic `(userId, clientId)`; face crearea idempotentă |
| userId | FK → User | |
| workoutExerciseId | FK → WorkoutExercise | cascadă |
| exerciseId | FK → Exercise | duplicat voit, pentru grafice și „data trecută” rapide |
| position | int | ordinea în exercițiu |
| reps | int | 1–100 |
| weight | decimal(6,2) | exact cum a fost introdusă; 0–1000 |
| unit | enum `KG`, `LB` | unitatea în care a fost introdus setul |
| weightKg | decimal(7,3) | greutatea normalizată în kg, pentru comparații și grafice |
| isWarmup | boolean | seturile de încălzire nu contează la setul de vârf |
| performedAt | datetime | implicit momentul salvării; editabil (cerința „dată”) |
| createdAt, updatedAt | datetime | |
| | | index: `(userId, exerciseId, performedAt DESC)` |

### 5.2 De ce fiecare utilizator are propriul catalog de exerciții

Variantele erau: un catalog global comun (`userId = null`) sau o copie a catalogului pentru fiecare cont nou. Am ales **copia la crearea contului** (~60 de rânduri, neglijabil): regula „orice interogare e limitată la utilizatorul conectat” rămâne fără excepții, iar utilizatorul își poate redenumi sau arhiva și exercițiile din catalog. Catalogul de pornire stă într-un fișier de date versionat (`prisma/catalog.ro.json`).

### 5.3 Relații

```
User 1─* Session
User 1─* Exercise
User 1─* Routine 1─* RoutineExercise *─1 Exercise
User 1─* Workout 1─* WorkoutExercise 1─* WorkoutSet
                 *─1 Routine (opțional)      WorkoutExercise *─1 Exercise
```

---

## 6. Rute API

Route Handlers din Next.js (App Router), sub `/api`. Corpurile cererilor sunt JSON validat cu **Zod**; aceleași scheme se folosesc și în formulare. Toate rutele, cu excepția celor marcate „public”, cer o sesiune validă.

**Format de eroare unic:**
`{ "error": { "code": "VALIDATION", "message": "Mesaj în română", "fields": { "reps": "Minimum 1" } } }`

| Cod HTTP | Când |
|---|---|
| 400 | validare eșuată |
| 401 | fără sesiune sau sesiune expirată |
| 404 | resursa nu există **sau aparține altui utilizator** (nu dezvăluim că există) |
| 409 | conflict (email deja folosit, alt antrenament deja în curs) |
| 429 | prea multe încercări de autentificare |

### 6.1 Cont

| Metodă | Rută | Ce face |
|---|---|---|
| POST | `/api/auth/signup` (public) | Creează contul, copiază catalogul, deschide sesiunea, setează cookie-ul |
| POST | `/api/auth/signin` (public) | Verifică parola, creează sesiune, setează cookie-ul |
| POST | `/api/auth/signout` | Șterge sesiunea din bază și cookie-ul |
| GET | `/api/me` | Profilul (fără hash) |
| PATCH | `/api/me` | Unitate, obiectiv săptămânal, fus orar |

### 6.2 Exerciții

| Metodă | Rută | Ce face |
|---|---|---|
| GET | `/api/exercises?q=&muscleGroup=` | Căutare fără diacritice; cele folosite recent primele |
| POST | `/api/exercises` | Exercițiu propriu |
| PATCH | `/api/exercises/:id` | Redenumire, grupă, echipament |
| DELETE | `/api/exercises/:id` | Arhivare (sau ștergere definitivă dacă nu a fost folosit niciodată) |
| GET | `/api/exercises/:id/last` | Ultimul set și ultima sesiune („Data trecută: 3×5 @ 80 kg”), pentru precompletare |
| GET | `/api/exercises/:id/progress?range=3m\|6m\|1y\|all` | Seria setului de vârf pe zi, în unitatea preferată, plus recordul personal |

### 6.3 Rutine

| Metodă | Rută | Ce face |
|---|---|---|
| GET | `/api/routines` | Lista, cu numărul de exerciții |
| POST | `/api/routines` | Rutină nouă (nume + listă opțională de exerciții) |
| GET | `/api/routines/:id` | Rutina cu exercițiile în ordine |
| PATCH | `/api/routines/:id` | Nume, notițe |
| PUT | `/api/routines/:id/exercises` | Înlocuiește lista ordonată, într-o tranzacție |
| DELETE | `/api/routines/:id` | Arhivare; antrenamentele vechi rămân neatinse |
| POST | `/api/routines/:id/start` | Pornește antrenamentul (409 dacă e altul în curs, cu id-ul lui în răspuns) |

### 6.4 Antrenamente și seturi

| Metodă | Rută | Ce face |
|---|---|---|
| GET | `/api/workouts?cursor=&limit=20` | Istoric paginat cu cursor, cu sumare (seturi, volum, durată) |
| GET | `/api/workouts/active` | Antrenamentul în curs sau `null` |
| POST | `/api/workouts` | Antrenament liber |
| GET | `/api/workouts/:id` | Antrenamentul complet, cu exerciții și seturi |
| PATCH | `/api/workouts/:id` | Nume, notițe, dată de început |
| POST | `/api/workouts/:id/finish` | Setează `finishedAt` |
| DELETE | `/api/workouts/:id` | Șterge antrenamentul cu tot ce conține |
| POST | `/api/workouts/:id/exercises` | Adaugă un exercițiu la final |
| PUT | `/api/workouts/:id/exercises/order` | Reordonare |
| DELETE | `/api/workout-exercises/:id` | Scoate exercițiul (și seturile lui) |
| POST | `/api/workout-exercises/:id/sets` | Set nou (`clientId`, reps, weight, unit, isWarmup?, performedAt?) |
| POST | `/api/sets` | Set rapid fără antrenament în curs (`exerciseId` + câmpurile de mai sus); creează „Antrenament liber” |
| PATCH | `/api/sets/:id` | Editare oricare câmp |
| DELETE | `/api/sets/:id` | Ștergere |

### 6.5 Statistici și sistem

| Metodă | Rută | Ce face |
|---|---|---|
| GET | `/api/stats/streak` | Seria curentă, cea mai lungă serie, ultimele 12 săptămâni (număr de antrenamente pe săptămână) |
| GET | `/api/stats/dashboard` | Tot ce trebuie panoului, într-o singură cerere |
| GET | `/api/health` (public) | `200` dacă aplicația și baza răspund; folosit de Docker |

Paginile se randează pe server (Server Components) și citesc datele prin aceleași funcții din stratul de acces la date ca rutele API; rutele API servesc mutațiile din client și actualizările optimiste.

---

## 7. Autentificare și izolarea datelor

### 7.1 Parole

- Hash cu **argon2id** (`@node-rs/argon2`), parametri: memorie 19 MiB, 2 iterații, paralelism 1 (recomandarea OWASP). Parametrii sunt incluși în hash, deci pot fi crescuți ulterior cu re-hash la următoarea intrare în cont.
- Parolă de minimum 10 caractere, maximum 128. Fără alte reguli de compoziție.
- La email inexistent se rulează totuși o verificare argon2 pe un hash fals, ca timpul de răspuns să nu dezvăluie dacă emailul are cont. Mesajul e același în ambele cazuri: „Email sau parolă greșite.”

### 7.2 Sesiuni

- Token aleator de 32 de octeți (`crypto.randomBytes`), trimis doar în cookie; în bază se salvează doar SHA-256 al lui. O scurgere a bazei nu permite preluarea sesiunilor.
- Cookie: `__Host-fier_session`, `HttpOnly`, `Secure`, `SameSite=Lax`, `Path=/`, `Max-Age` 30 de zile. Prefixul `__Host-` impune `Secure` și interzice domeniul explicit.
- La intrarea în cont se creează o sesiune nouă (fără fixare de sesiune). La ieșire se șterge rândul din bază.
- `middleware.ts` verifică doar prezența cookie-ului și redirecționează spre `/intra`; validarea reală (căutarea tokenului în bază) se face pe server, în `getCurrentUser()`.

### 7.3 Protecții suplimentare

- **CSRF:** `SameSite=Lax` plus verificarea antetului `Origin` (trebuie să fie egal cu `APP_ORIGIN`) pentru orice metodă diferită de GET.
- **Limitare încercări:** max. 10 încercări de autentificare pe 15 minute per IP și per email, ținute într-un tabel mic în Postgres (fără Redis). Răspuns 429 cu „Prea multe încercări. Încearcă din nou peste 15 minute.”
- **Antete:** Caddy adaugă HSTS; aplicația setează Content-Security-Policy strict, `X-Content-Type-Options`, `Referrer-Policy`.

### 7.4 Regula „totul limitat la utilizatorul conectat”

1. **Un singur strat de acces la date** (`src/server/data/*`). Componentele și rutele nu importă direct clientul Prisma; o regulă ESLint (`no-restricted-imports`) blochează asta.
2. Fiecare funcție din strat primește `userId` ca prim argument obligatoriu: `getWorkout(userId, workoutId)`.
3. Se folosesc doar `findFirst / updateMany / deleteMany` cu `where: { id, userId }`, niciodată `findUnique({ id })` sau `update({ where: { id } })` singure. Dacă `updateMany` atinge 0 rânduri, răspunsul e 404.
4. La creare, orice id primit de la client (ex. `exerciseId` pentru un set) e verificat că aparține aceluiași utilizator, în aceeași tranzacție.
5. **Plasă de siguranță:** o extensie Prisma (`$extends`) care, în modul de dezvoltare și în teste, aruncă eroare dacă o interogare pe un model cu `userId` nu are `userId` în `where`.
6. Testele de autorizare din secțiunea 11 încearcă fiecare rută cu resursele altui utilizator.

---

## 8. Reguli de calcul

### 8.1 Precompletarea setului nou

În ordinea priorității:

1. Dacă exercițiul are deja seturi în antrenamentul curent → valorile **ultimului set** (repetări, greutate, unitate).
2. Altfel, dacă exercițiul a fost făcut într-un antrenament anterior → **primul set de lucru** (fără încălzire) din cea mai recentă sesiune.
3. Altfel, dacă rutina are repetări țintă → acele repetări, greutate goală.
4. Altfel → câmpuri goale, focus pe greutate.

Unitatea implicită pentru un set nou e unitatea setului precedent; dacă nu există, unitatea preferată a utilizatorului.

### 8.2 Unități

- 1 lb = 0,45359237 kg. `weightKg` se calculează la fiecare salvare și editare.
- Setul își păstrează unitatea în care a fost introdus. Istoricul îl afișează ca atare; graficele și „data trecută” convertesc în unitatea preferată, rotunjit la 0,5.
- Pasul butoanelor ±: 2,5 kg sau 5 lb; apăsare lungă = pas ×4.
- Bara încărcată: bară de 20 kg / 45 lb, discuri disponibile (kg) 25, 20, 15, 10, 5, 2,5, 1,25 (lb) 45, 35, 25, 10, 5, 2,5; algoritm greedy pe jumătate din (greutate − bară). Apare doar la echipamentul `BARA`. Dacă greutatea nu se poate încărca exact, se afișează cea mai apropiată combinație și diferența („lipsesc 0,5 kg”).

### 8.3 Seria săptămânală

- Săptămâna începe luni, în fusul orar al utilizatorului.
- O săptămână „bifată” are cel puțin `weeklyGoal` antrenamente terminate (sau cu cel puțin un set).
- **Seria curentă** = numărul de săptămâni bifate consecutiv, numărând înapoi de la săptămâna trecută; săptămâna curentă se adaugă dacă e deja bifată, iar dacă nu e încă bifată **nu rupe** seria (săptămâna nu s-a terminat).
- Indicatorul: 12 pătrate, câte unul pe săptămână. Plin = bifată; jumătate = cel puțin un antrenament, dar sub obiectiv; gol = niciunul. Fiecare pătrat are text accesibil („Săptămâna 3–9 noiembrie: 2 din 3 antrenamente”).

### 8.4 Setul de vârf

- Pentru fiecare zi în care exercițiul a fost făcut: setul cu `weightKg` maxim dintre seturile care nu sunt de încălzire. La egalitate, cel cu mai multe repetări.
- Graficul: linie cu puncte (axa X = data, axa Y = greutatea în unitatea preferată), cu tooltip „12 nov: 85 kg × 5”. Recordul personal e marcat pe grafic. Sub grafic, același șir de valori ca tabel, pentru accesibilitate.
- Bibliotecă de grafice: **Recharts** (randare SVG, funcționează bine pe mobil).

---

## 9. Infrastructură

### 9.1 Stivă

| Componentă | Alegere |
|---|---|
| Limbaj | TypeScript strict |
| Cadru | Next.js 15 (App Router, Route Handlers, `output: "standalone"`) |
| Bază de date | PostgreSQL 17 + Prisma 6 |
| Validare | Zod |
| Stiluri | CSS Modules cu tokenuri de design în variabile CSS (fără bibliotecă de componente; designul e prea specific) |
| Teste | Vitest, Playwright, axe-core |
| Rulare | Node 22 LTS |

### 9.2 Docker Compose (trei servicii)

| Serviciu | Imagine | Detalii |
|---|---|---|
| `app` | construită local din `Dockerfile` (multi-stage: dependențe → build → rulare pe `node:22-alpine`, utilizator non-root) | La pornire rulează `prisma migrate deploy`, apoi `node server.js` pe portul 3000. **Nu** expune porturi spre exterior. Healthcheck pe `/api/health`. Pornește după ce `db` e sănătos. |
| `db` | `postgres:17-alpine` | Date în volumul numit **`pgdata`** (`/var/lib/postgresql/data`). Nu expune porturi spre exterior. Healthcheck `pg_isready`. |
| `caddy` | `caddy:2-alpine` | Porturile 80 și 443. HTTPS automat (Let's Encrypt) pentru `APP_DOMAIN`. Volumele numite `caddy_data` și `caddy_config` păstrează certificatele. `Caddyfile` minimal: domeniu → `reverse_proxy app:3000`, compresie, HSTS. |

- Rețea internă comună; doar Caddy e accesibil din afară.
- Pentru dezvoltare locală: `compose.override.yml` cu `APP_DOMAIN=localhost` și `tls internal` (certificat local Caddy), plus portul bazei expus doar pe `127.0.0.1`.

### 9.3 Variabile de mediu

Toate secretele vin **doar** din variabile de mediu. În depozit există doar `.env.example`, cu valori goale și comentarii; `.env` este în `.gitignore` și în `.dockerignore`. Aplicația validează variabilele la pornire cu Zod și refuză să pornească dacă lipsește ceva.

| Variabilă | Serviciu | Rol |
|---|---|---|
| `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` | db, app | Credențialele bazei |
| `DATABASE_URL` | app | Construit din cele de mai sus, ex. `postgresql://…@db:5432/…` |
| `APP_DOMAIN` | caddy | Domeniul public (ex. `fier.exemplu.ro`) |
| `ACME_EMAIL` | caddy | Email pentru Let's Encrypt |
| `APP_ORIGIN` | app | `https://` + domeniu; folosit la verificarea CSRF |
| `DEMO_USER_PASSWORD` | seed | Parola contului demo (vezi secțiunea 10) |
| `SEED_DEMO` | seed | `true` ca să permită seed-ul în producție |

Nu e nevoie de un secret de semnare a cookie-urilor: tokenul de sesiune e aleator și verificat în bază.

---

## 10. Scriptul de seed pentru contul demo

Fișier: `prisma/seed.ts`, rulat cu `npm run seed` (local) sau `docker compose exec app npm run seed`.

**Cum e marcat clar contul demo**

- Email: `demo@fier.local` (domeniul `.local` nu poate primi email real).
- `isDemo = true` în bază; interfața afișează banda permanentă „Ești în contul demo…”.
- Pagina „Intră în cont” are, doar când există contul demo, un buton secundar „Intră în contul demo”.
- Parola vine din `DEMO_USER_PASSWORD`; dacă lipsește, scriptul se oprește cu un mesaj clar. Nicio parolă nu e scrisă în cod.

**Siguranță**

- În `NODE_ENV=production` scriptul rulează doar cu `SEED_DEMO=true`.
- Scriptul atinge **doar** utilizatorul cu `isDemo = true` și emailul demo: îl șterge (cascada curăță tot) și îl recreează. Poate fi rulat de oricâte ori, cu același rezultat.
- Datele sunt generate cu un generator pseudo-aleator cu sămânță fixă, deci identice la fiecare rulare (util și pentru testele E2E).

**Ce conține**

| Element | Detalii |
|---|---|
| Profil | Unitate kg, obiectiv 3 antrenamente/săptămână, fus orar `Europe/Bucharest` |
| Catalog | Cele ~60 de exerciții standard |
| Exercițiu propriu | „Împins la aparat Hammer, înclinat” |
| Rutine | **Împins:** împins la piept cu bara, împins înclinat cu gantere, presă militară, flotări la paralele, extensii triceps la cablu. **Tras:** îndreptări, tracțiuni, ramat cu bara, ramat la cablu, flexii biceps cu bara. **Picioare:** genuflexiuni, îndreptări românești, presă picioare, fandări cu gantere, ridicări pe vârfuri |
| Antrenamente | 12 săptămâni în urmă până ieri, rotație Împins → Tras → Picioare, ~3 pe săptămână |
| Progres | Creștere liniară realistă (ex. genuflexiuni de la 80 la 102,5 kg), cu mici stagnări și o descărcare în săptămâna 8 |
| Variație intenționată | O săptămână cu un singur antrenament (seria se rupe și se reia; seria curentă ajunge la 5); 2 seturi de încălzire per exercițiu principal; câteva seturi introduse în lb, ca să se vadă conversia; notițe pe 3 antrenamente |
| În curs | Niciun antrenament lăsat deschis, ca demo-ul să pornească de la ecranul Acasă |

---

## 11. Plan de testare

### 11.1 Teste unitare (Vitest)

| Zonă | Cazuri |
|---|---|
| Unități | conversie kg↔lb în ambele sensuri, rotunjire la 0,5, valori-limită 0 și 1000 |
| Bara încărcată | 20 kg (bară goală), 102,5 kg, 135 lb, greutate imposibil de încărcat exact, sub greutatea barei |
| Precompletare | fiecare dintre cele 4 reguli din 8.1; seturile de încălzire ignorate la regula 2 |
| Serie săptămânală | săptămână curentă incompletă nu rupe seria; antrenament duminică 23:30 în București (sâmbătă/duminică UTC); trecerea la ora de iarnă/vară; obiectiv schimbat |
| Set de vârf | egalitate de greutate, seturi mixte kg/lb în aceeași zi, doar încălzire în acea zi |
| Validare | schemele Zod: repetări 0 respinse, greutate negativă respinsă, email invalid, parolă scurtă |
| Căutare | „genuflexiuni”, „GENUFLEXIUNI”, „genufl” găsesc „Genuflexiuni”; „impins” găsește „Împins” |

### 11.2 Teste de integrare (Vitest + Postgres real în container)

- Bază curată pentru fiecare fișier de test (schemă separată sau `TRUNCATE` între teste).
- Fiecare rută API: cazul bun, validare eșuată, fără sesiune (401).
- **Matricea de autorizare:** se creează utilizatorii A și B; pentru fiecare rută care primește un id, B încearcă să citească, modifice și șteargă resursele lui A → **404** de fiecare dată, iar datele lui A rămân neschimbate. Include cazul subtil: B adaugă la antrenamentul propriu un `exerciseId` al lui A → 404.
- Cont: cookie-ul are `HttpOnly`, `Secure`, `SameSite=Lax`, `Path=/`; tokenul brut nu apare în bază; ieșirea invalidează sesiunea; sesiune expirată → 401; hash-ul începe cu `$argon2id$`.
- Limitare: a 11-a încercare greșită → 429.
- CSRF: POST cu `Origin` străin → 403.
- Idempotență: același `clientId` trimis de două ori → un singur set.
- Pornire rutină: exercițiile apar în ordinea rutinei; al doilea antrenament în curs → 409.
- Seed: rulat de două ori → aceleași numere de rânduri; nu atinge alți utilizatori.

### 11.3 Teste end-to-end (Playwright)

Rulate pe două profiluri: **iPhone 14** (telefon) și **Desktop Chrome 1440×900**.

1. Creează cont → ajunge la Acasă cu starea goală.
2. Creează rutina „Împins” cu 3 exerciții, reordonează, salvează.
3. „Pornește” → antrenamentul are exercițiile în ordine.
4. Salvează un set (80 kg × 5) → setul 2 e precompletat cu 80 × 5 → „Salvează setul” fără alte modificări.
5. Editează setul 2 la 82,5 kg; șterge setul 1, apoi „Anulează”; șterge-l definitiv.
6. Adaugă un exercițiu propriu din „Alege exercițiul” și notează un set.
7. Termină antrenamentul → apare în Istoric; graficul de progres arată un punct.
8. Ieși din cont → orice pagină protejată redirecționează la `/intra`.
9. Contul demo: banda e vizibilă, graficul genuflexiunilor are ~36 de puncte, seria e 5.
10. Pe desktop: scurtăturile de tastatură din ecranul de antrenament activ.

### 11.4 Accesibilitate și ergonomie

- axe-core pe fiecare ecran, în ambele teme: zero încălcări „serious” sau „critical”.
- Test automat: toate elementele interactive din ecranul de antrenament activ au cel puțin 48×48 px; butonul „Salvează setul” e în treimea de jos a ecranului pe telefon.
- Navigare completă doar din tastatură, cu focus vizibil.
- `prefers-reduced-motion`: animația discurilor dezactivată.
- Verificare manuală cu VoiceOver (iOS) pe fluxul de notare a unui set.

### 11.5 Infrastructură și securitate

- **Fum (smoke) Docker:** `docker compose up` cu `tls internal` → `/api/health` răspunde 200 prin Caddy pe HTTPS; după `docker compose down` și `up`, datele sunt încă în baza din `pgdata`.
- Baza și aplicația nu sunt accesibile pe porturi externe (verificare cu `docker compose ps`).
- `gitleaks` în CI: niciun secret în depozit. Test care pornește aplicația fără `DATABASE_URL` și verifică faptul că refuză să pornească.
- `npm audit` fără vulnerabilități ridicate.

### 11.6 CI

GitHub Actions: lint + typecheck → teste unitare → teste de integrare (serviciu Postgres) → build imagine Docker → Playwright pe imaginea construită.

---

## 12. Ordinea de construcție

1. Schelet: Next.js, TypeScript strict, ESLint, tokenuri de design, fonturi, Docker Compose cu cele trei servicii, `/api/health`.
2. Schema Prisma, migrarea inițială, catalogul de exerciții, stratul de acces la date cu plasa de siguranță.
3. Cont: creare, intrare, ieșire, middleware, limitare, teste de autorizare.
4. Exerciții: căutare, exerciții proprii.
5. Antrenament activ: notare, precompletare, editare, ștergere, bara încărcată, actualizări optimiste.
6. Rutine: editor, reordonare, pornire cu o atingere.
7. Istoric, serie săptămânală, grafic de progres.
8. Panou desktop, scurtături de tastatură, temă închisă.
9. Seed demo, teste E2E, accesibilitate, CI.

Fiecare pas se termină cu testele lui trecute înainte de pasul următor.

---

## 13. Întrebări deschise

1. **Numele aplicației.** Am folosit provizoriu „Fier”. Îl păstrăm?
2. **Unde stă codul?** Depozitul conține deja proiectul `ads/`. Propun ca aplicația să stea în `workout-tracker/` din acest depozit. Preferi un depozit separat?
3. **Recuperarea parolei.** Cere trimitere de email (SMTP sau un serviciu ca Resend). O lăsăm pentru o versiune ulterioară?
4. **Catalogul de exerciții.** E în regulă copia per utilizator (secțiunea 5.2), sau preferi un catalog global comun?
5. **Mod offline.** Specificația acoperă rețeaua slabă (reîncercări, fără dubluri). Vrei și o aplicație instalabilă (PWA) care merge complet fără internet?
6. **Cronometru de pauză** între seturi: îl adăugăm în prima versiune?
7. **Obiectivul săptămânal implicit** pentru serie: 3 antrenamente e potrivit, sau 1 („măcar o dată pe săptămână”)?
8. **Domeniul și serverul** pe care rulează Docker Compose: ai deja un domeniu pentru Caddy?
9. **Contul demo în producție:** să fie disponibil public (cu butonul „Intră în contul demo”) sau doar local?
10. **Limba.** Doar română, sau pregătim de pe acum traducerea (texte în fișiere separate) pentru engleză?
11. **Ștergerea contului** (GDPR): o includem acum, cu ștergerea tuturor datelor?
