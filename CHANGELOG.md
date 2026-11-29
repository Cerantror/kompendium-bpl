# Historia zmian

Najnowsze zmiany są na górze. Data wersji jest też widoczna na stronie (blok „Kontakt i zgłoszenia”) i na okładce PDF.

## 29.11.2026 – 49 pytań z papierowego testu

Baza została porównana z papierowym testem ułożonym z bazy pytań ULC: 96 pytań z ośmiu przedmiotów, po 12 z każdego (bez „Łączności”). 47 pytań było już w bazie, w tym wszystkie z „Człowieka” i „Zasad lotu”. Pozostałych nie ma ani w pliku ULC z 4.04.2025, ani na liście z 2012:

- 37 pytań nie było w bazie wcale,
- 12 miało w bazie tylko odpowiednik – inne pytanie o to samo.

**Wszystkie 49 zostały dodane** z numerami TEST-01 do TEST-49 (pole `"src": "test"`): „Prawo lotnicze” 4, „Ogólna wiedza o statku powietrznym” 12, „Wykonanie i planowanie lotu” 12, „Meteorologia” 5, „Nawigacja” 8, „Procedury operacyjne” 8.

- **Klucz nie pochodzi z ULC.** Na arkuszu były tylko odpowiedzi osoby zdającej, więc poprawną odpowiedź ustalono na podstawie przepisów (Part-BOP z AMC i GM, Part-ML, SERA, Prawo lotnicze) i treści kompendium. Każde z tych pytań ma o tym adnotację.
- TEST-44 (symulowanie sytuacji awaryjnych z pasażerami): za poprawną przyjęta jest odpowiedź zgodna z BOP.BAS.160 – dozwolone tylko w lotach niezarobkowych, gdy pasażerowie zostali poinformowani i się zgodzili. Starsze pytanie ULC PL070-0108 uznaje takie symulowanie za niedopuszczalne; mówi o tym adnotacja.
- TEST-15 (obsługa pilota-właściciela): poprawna jest wymiana O-ringów na wylocie zaworu fazy ciekłej butli, zgodnie z listą czynności w AMC do Part-ML. W bloku „Ogólna wiedza o statku powietrznym” poprawiony przykład czynności pilota-właściciela: zamiast wymiany prefabrykowanych przewodów paliwowych (ta pozycja dotyczy silników sterowców) jest wymiana O-ringów.
- Baza ma teraz 1069 pytań; adnotację ma 86.
- Sześć bloków ma nową część „Pytania z testu – spoza plików ULC” z faktami do tych pytań.
- CSV: w kolumnie „Źródło” nowa wartość dla pytań z testu; przedmiot tych pytań wynika z bloku.
- PDF: wstęp do dodatku z bazą pytań podaje liczbę pytań z testu.

## 28.11.2026 – Prawo lotnicze: 34 pytania z listy ULC z 2012

Dział „Prawo lotnicze” został porównany z wcześniejszą listą pytań ULC (PL(FB), 12.10.2012), która ma w tym dziale 186 pytań. Wszystkie te numery są w pliku z 4.04.2025 (który ma jeszcze 21 nowych), ale ULC przerobił 99 z nich:

- pod 34 numerami jest dziś inne pytanie – **dawne pytania zostały dodane do bazy** z dopiskiem „/2012” w numerze (np. PL010-0027/2012, pole `"src": "2012"`),
- w 41 pytaniach zmieniła się poprawna odpowiedź (zwykle zniknęło „Wszystkie odpowiedzi są prawidłowe”) – w bazie zostaje tylko wersja z 2025,
- w 24 zmieniły się błędne odpowiedzi albo samo brzmienie pytania – w bazie zostaje wersja z 2025.

Do tego:

- Baza ma teraz 1020 pytań, a „Prawo lotnicze” – 241.
- 12 z dodanych pytań ma adnotację: dziesięć opisuje dawne krajowe przepisy o licencjonowaniu (ważność licencji i uprawnień), jedno – dawny tryb odwołania od orzeczenia lekarza orzecznika, jedno pyta o rezerwat, którego nie nazywa. Adnotację ma teraz 37 pytań.
- Blok „Prawo lotnicze”: nowa część „Pytania z listy ULC z 2012 – dawne brzmienie” z faktami do tych pytań.
- Odnośniki: fragmenty w elemencie z klasą `refs-manual` nie biorą udziału w automatycznym dopasowaniu, żeby aktualne pytania nie prowadziły do części o dawnym brzmieniu.
- Zapis poprawiony tak jak w pozostałych pytaniach (spacje, łączniki, oczywiste literówki, zbędne przecinki na końcu odpowiedzi).

## 28.11.2026 – Nawigacja: cztery pytania z wcześniejszej listy ULC

Dział „Nawigacja” został porównany z wcześniejszą listą pytań ULC (PL(FB), 12.10.2012), która ma w tym dziale 88 pytań. Plik z 4.04.2025 ma 84 z tych numerów; cztery brakujące zostały dodane do bazy (pole `"src": "2012"`):

- **PL060-0192 do PL060-0195** – w której ćwiartce (NE, NW, SE, SW) leży punkt o współrzędnych λ = ±120°45′, φ = ±23°15′.

Baza ma teraz 986 pytań, a „Nawigacja” – 88. Tekst bloku już zawierał regułę ćwiartek, więc doszły tylko odnośniki.

W tym dziale ULC zmienił w pliku z 2025 brzmienie ponad połowy wspólnych pytań – około 55 z 84 (m.in. „stopy” zamiast „ft”, „deklinacja” zamiast ΔM, doprecyzowane definicje). W bazie zostaje wersja z 2025. Inne liczby albo inny klucz mają trzy pytania: PL060-0017 (inklinacja na południowym biegunie magnetycznym: −90 stopni zamiast 90), PL060-0072 (15 m/s w węzłach: 29 zamiast 30) i PL060-0086 (nowe zadanie: 100 węzłów przez 18 minut = 55 km).

## 28.11.2026 – Meteorologia: cztery pytania z wcześniejszej listy ULC

Dział „Meteorologia” został porównany z wcześniejszą listą pytań ULC (PL(FB), 12.10.2012), która ma w tym dziale 122 pytania. Plik z 4.04.2025 ma 118 z tych numerów; cztery brakujące zostały dodane do bazy (pole `"src": "2012"`):

- **PL050-0029** – front chłodny II rodzaju widać z powietrza z odległości ok. 50 km.
- **PL050-0041** – masy powietrza polarno-kontynentalne obejmują Polskę najczęściej zimą.
- **PL050-0047** – mgły o największym zasięgu obszarowym występują w wyżach.
- **PL050-0083** – prędkość wiatru w prądach strumieniowych przekracza 80 kt.

Baza ma teraz 982 pytania, a „Meteorologia” – 122. Tekst bloku już zawierał te fakty, więc doszły tylko odnośniki.

W pięciu pytaniach (PL050-0074, 0084, 0096, 0123, 0127) ULC zmienił w pliku z 2025 brzmienie pytania albo odpowiedzi; w bazie zostaje wersja z 2025.

## 28.11.2026 – Łączność: 72 pytania spoza pliku ULC

Do działu „Łączność” doszły 72 pytania, których nie ma w plikach ULC z pytaniami do BPL (ani z 4.04.2025, ani z 12.10.2012). Baza ma teraz 978 pytań, a „Łączność” – 124.

- **PL090-0019** – raport czytelności 3 lub niższy podczas łączności sprawdzającej; **PL090-0022** – znak wywoławczy „Gdańsk Zbliżanie”. Oba mają numery ULC.
- **RT-01 do RT-71** (bez RT-35) – 70 pytań z radiotechniki: jednostki, modulacja, odstęp międzykanałowy, nadajnik, odbiornik superheterodynowy, anteny, simpleks. Nie mają numerów ULC i mają po trzy odpowiedzi.
- RT-21 („aktualnie obowiązujący odstęp międzykanałowy” – klucz: 25 kHz) ma adnotację o odstępie 8,33 kHz. Adnotację ma teraz 25 pytań.
- RT-51: w materiale źródłowym pierwsza odpowiedź była rozbita na dwie części; pytanie zostało złożone z powrotem do trzech odpowiedzi, a poprawna jest ta sama co w RT-50 (różnica o częstotliwość pośrednią).
- Zapis poprawiony tak jak w pozostałych pytaniach: potęgi (10⁻⁶), Δf/f, λ, spacje przed jednostkami, oczywiste literówki.
- Blok „Łączność”: nowa część „Radiotechnika – budowa i działanie radiostacji” z faktami do tych pytań oraz dwa fakty do pytań PL090-0019 i PL090-0022.
- Nowe pytania są w tej samej puli co pytania ULC, więc losuje je także egzamin próbny z „Łączności”.
- Quiz, PDF i CSV obsługują pytania z trzema odpowiedziami. CSV ma nową kolumnę „Źródło”.
- W `data/bank.json` pole `src`: `"ulc"` – numer ULC spoza plików BPL, `"rt"` – radiotechnika.

## 28.11.2026 – trzy pytania z wcześniejszej listy ULC

Dział „Człowiek – możliwości i ograniczenia” został porównany z wcześniejszą listą pytań ULC (PL(FB), 12.10.2012), która ma w tym dziale 300 pytań. W pliku z 4.04.2025 jest ich 297 – tych samych, bez trzech. Te trzy pytania zostały dodane do bazy:

- **PL040-0170** – „Podczas wykonywania „pętli odwróconej” działa na pilota przeciążenie z wektorem siły zwróconym w kierunku:” – klucz: kończyny dolne – głowa (Gz−).
- **PL040-0234** – „Szybkość „spalania” (metabolizmu) etanolu u człowieka o masie około 70 kg wynosi przeciętnie:” – klucz: 7 g/godzinę.
- **PL040-0235** – „Szybkość metabolizmu alkoholu zależy od masy ciała człowieka:” – klucz: prawda i wynosi ok. 10 mg/kg masy ciała na godzinę. Pytanie ma adnotację, bo ta wartość nie zgadza się z kluczem pytania PL040-0234.

Do tego:

- Baza ma teraz 906 pytań (dział „Człowiek”: 300), a adnotację mają 24 pytania.
- Trzy dodane pytania mają w `data/bank.json` pole `"src": "2012"`; zapis poprawiony tak jak w pozostałych pytaniach (nawiasy, cudzysłowy, spacje).
- Blok „Człowiek”: dopisane fakty do tych pytań (pętla odwrócona, tempo metabolizmu alkoholu).
- Strona, PDF i README podają, skąd pochodzą pytania: 903 z pliku z 4.04.2025 i 3 z listy z 2012.

## 27.11.2026 – tylko pytania z bazy ULC

- Usunięte pytania kontrolne (116 pytań napisanych do kompendium, numery K1–K116). Quiz, egzamin próbny i przyciski pod blokami losują teraz wyłącznie z 903 pytań bazy ULC.
- **Egzamin próbny** składa się tylko z pytań ULC – wcześniej dolosowywał też pytania kontrolne.
- **Pod każdym blokiem z przedmiotu egzaminu**, zamiast pytań kontrolnych: „20 losowych pytań” i „Wszystkie pytania (N)” z bazy ULC z tego przedmiotu oraz „Egzamin próbny”.
- Z ustawień quizu zniknęło pole „Źródło pytań”.
- Bloki bez pytań w bazie ULC („Licencja BPL”, „Praktyka: balon SP-BFN”, „Ściągawka liczb”) nie mają przycisków z pytaniami.
- PDF: jeden dodatek – baza pytań ULC z odpowiedziami (bez dodatku z pytaniami kontrolnymi).
- Usunięty plik `data/own.json`.
- **Postępy:** wyniki, powtórzone bloki i zaznaczenia na checklistach zostają. Z listy „pytań, w których się pomyliłem” znikają tylko usunięte pytania kontrolne.

## 22.11.2026 – usunięta adnotacja przy wysokościomierzu

- PL024-0029 („Zmiana nastawienia w wysokościomierzu wartości ciśnienia na większą spowoduje…”): usunięta adnotacja w quizie i w bloku „Wiedza o balonie”. Zostaje sama odpowiedź z klucza ULC: „Wskazanie mniejszej wysokości”.
- Adnotację mają teraz 23 pytania z bazy ULC.

## 19.11.2026 – poprawki zapisu pytań ULC

Treść wszystkich 903 pytań została porównana z plikiem ULC `bpl.pdf`. Numery pytań, kolejność odpowiedzi (klucz) i treść zgadzają się z plikiem. Poprawiony został tylko zapis – w 843 polach (pytaniach lub odpowiedziach) w 362 pytaniach.

**Co się nie zmienia:** klucz odpowiedzi, numery pytań, adnotacje, odnośniki do wyjaśnień i zapisane w przeglądarce postępy.

### Zgodność z plikiem ULC

- Wielka litera na początku odpowiedzi i kropka na końcu – tak jak w pliku ULC (482 pola), np. „serię błysków czerwonych” → „Serię błysków czerwonych.”.
- Przecinki, brakujący znak zapytania i dwa znaki stopnia przeniesione z pliku ULC, np. „Osobie która…” → „Osobie, która…”, „pomiędzy 10 a 11°” → „pomiędzy 10° a 11°”.
- PL010-0128: „lotniczego o.” → „lotniczego.” (w pliku ULC jest „lotniczegoo.”; wcześniejsza poprawka była błędna).

### Błędy zapisu, które są w pliku ULC

- **Stopnie, indeksy, jednostki** (45 pól): „15 0C” → „15°C”, „300C” → „30°C”, „m3” → „m³”, „N/m2” → „N/m²”, „O2” → „O₂”, „CO2” → „CO₂”, „Mpa” → „MPa”, „Gz +” → „Gz+”.
- **Nawiasy i cudzysłowy** (53 pola): ukośniki użyte jako nawiasy zamienione na nawiasy („/FIR/” → „(FIR)”), proste i niedomknięte cudzysłowy zamienione na „polskie”, usunięte spacje wewnątrz nawiasów.
- **Sklejone wyrazy** (13 pól): np. „+Gxdziałanie … w kierunkupleców” → „+Gx – działanie … w kierunku pleców”, „oczyi” → „oczy i”, „innychrównoczesnych” → „innych równoczesnych”.
- **Literówki** (39 pól): atmoferze → atmosferze, bedzie → będzie, Bernouliego → Bernoulliego, Farenhaita → Fahrenheita, lączności → łączności, lotnoczego → lotniczego, łaczącą → łączącą, Majac → Mając, miedzy → między, naziemniej → naziemnej, Obowiązakowe → Obowiązkowe, okomodacji → akomodacji, pleceń → poleceń, połnocnym → północnym, porcjalnego → parcjalnego, Prezez → Prezes, pwawdziwe → prawdziwe, rónoleżnikiem → równoleżnikiem, sładek → składek, starowej → startowej, straty cieple → straty cieplne, wysokosciomierzu → wysokościomierzu, zatwierdzedniu → zatwierdzeniu, Zdowia → Zdrowia, MADAY → MAYDAY, Shantza / Schantza → Schanza, antychololinoalergicznych → antycholinergicznych, Dimenhydrant → Dimenhydrynat.
- **Liczby, zakresy, minusy** (75 pól): „4.000-5.500 m” → „4000–5500 m”, „60 - 80 km/h” → „60–80 km/h”, „- 10°C” → „−10°C”, „1 : 250 000” → „1:250 000”, „25000 stóp” → „25 000 stóp”.
- **Spacje i interpunkcja** (160 pól): usunięta spacja przed dwukropkiem i znakiem zapytania, dodana spacja przed jednostką („200m” → „200 m”), łącznik w wyrazach złożonych („lotniczo- lekarskim” → „lotniczo-lekarskim”), usunięty przecinek na końcu odpowiedzi.

### Poprawki, w których zapis został zinterpretowany

- PL080-0676: „[J/kg0]” → „[J/(kg·K)]”.
- PL040-0046: „Gy-+” → „Gy±”.
- PL040-0226: „od 6.000 – 8.000 mnpm” → „od 6000 do 8000 m n.p.m.”.
- PL040-0015: „Asertywność relacjach” → „Asertywność w relacjach”; PL040-0103: „przeciwwskazane w przy operowaniu” → „przeciwwskazane przy operowaniu”.
- PL040-0121: „odczuwalnymi najbardziej” → „odczuwalnym i najbardziej”.

### Celowo bez zmian (tak jest w pliku ULC)

- PL040-0249: dwie identyczne błędne odpowiedzi.
- PL040-0021: czwarta odpowiedź jest tekstem z innego pytania.
- PL050-0095: „Symbol graficzny ,, oznacza” – dwa przecinki to symbol mżawki.

### Pozostałe

- Tekst kompendium, blok „Zasady lotu”: ujednolicona pisownia „w paskalach”.
- Dodana historia zmian (ten plik) i link do niej w bloku „Kontakt i zgłoszenia”.
- README: nowa sekcja o tym, czym treść pytań różni się od pliku ULC.

## 16.11.2026 – instrukcja i linki

- Dodana [INSTRUKCJA.md](INSTRUKCJA.md) – instrukcja korzystania z kompendium dla kursantów.
- Blok „Kontakt i zgłoszenia”: linki do repozytorium, zgłoszeń na GitHubie (Issues), strony online, PDF i CSV.
- README, instrukcja i okładka PDF podają adres strony.

## 15.11.2026 – pierwsza wersja

- 12 bloków wiedzy: droga do licencji BPL, 9 przedmiotów egzaminu ULC, praktyka na balonie SP-BFN, ściągawka liczb.
- 116 pytań kontrolnych z wyjaśnieniami i 903 pytania z bazy ULC; quiz w trybie nauki i egzamin próbny.
- Odnośnik od każdego pytania do fragmentu kompendium, który je wyjaśnia, z powrotem do testu.
- Zasada „klucz ULC ma zawsze rację” i 24 adnotacje przy pytaniach, w których klucz różni się od obecnych przepisów lub od fizyki.
- Wersja PDF do druku i baza pytań ULC w pliku CSV.
