# Kompendium pilota balonowego (BPL)

Interaktywne kompendium do egzaminu teoretycznego na licencję pilota balonowego **BPL** w Urzędzie Lotnictwa Cywilnego. Cała wiedza z 9 przedmiotów egzaminu w jednym miejscu i baza **1069 pytań**: 903 z [pliku ULC z 4.04.2025](https://ulc.gov.pl/_download/personel_lotniczy/lke/bpl.pdf), 47 z numerami ULC spoza tego pliku, 70 z radiotechniki i 49 z papierowego testu – z quizem i egzaminem próbnym.

**Strona: [cerantror.github.io/kompendium-bpl](https://cerantror.github.io/kompendium-bpl/)**

Kompendium powstało na podstawie kursu BPL w FBSN i oficjalnej bazy pytań ULC. Przygotował je Mateusz Korona.

## Co jest w środku

- **12 bloków wiedzy**: droga do licencji BPL, 9 przedmiotów egzaminu ULC, praktyka na balonie SP-BFN i ściągawka liczb.
- **Quiz** w dwóch trybach: nauka (od razu widzisz poprawną odpowiedź i odnośnik do wyjaśnienia) oraz egzamin próbny z liczbą pytań, czasem i progiem 75% jak w ULC.
- **Jedna baza pytań** – wszystkie 1069, w quizie, w egzaminie próbnym i pod każdym blokiem z przedmiotu egzaminu.
- **Odnośnik przy każdym pytaniu**: po złej odpowiedzi przechodzisz do fragmentu kompendium, który wyjaśnia pytanie, i jednym kliknięciem wracasz do testu.
- Kalkulatory, checklisty, tryb jasny i ciemny. Strona to jeden plik HTML – działa też offline.
- **Wersja PDF** do druku: spis treści, wszystkie bloki i cała baza pytań z odpowiedziami.

## Jak korzystać

| Co | Gdzie |
| --- | --- |
| Strona z quizem | online: [cerantror.github.io/kompendium-bpl](https://cerantror.github.io/kompendium-bpl/); offline: pobierz [`docs/index.html`](docs/index.html) i otwórz go w przeglądarce |
| PDF do druku | [`docs/Kompendium-BPL.pdf`](docs/Kompendium-BPL.pdf) |
| Baza pytań ULC w arkuszu | [`docs/baza-pytan-ulc-2025.csv`](docs/baza-pytan-ulc-2025.csv) – separator `;`, kodowanie UTF-8 |

Wyniki quizu i listę pytań, w których się pomyliłeś, zapisuje tylko Twoja przeglądarka.

**Co się zmieniło w kolejnych wersjach:** [CHANGELOG.md](CHANGELOG.md).

**Pełna instrukcja dla kursanta** – wyszukiwarka, tryb nauki i egzamin próbny, wyjaśnienia z powrotem do testu, adnotacje, postępy, kalkulatory, checklisty i plan nauki: [INSTRUKCJA.md](INSTRUKCJA.md).

## Klucz ULC ma zawsze rację

Na egzaminie liczy się odpowiedź z klucza ULC – także wtedy, gdy opiera się na dawnych przepisach albo jest merytorycznie wątpliwa. Kompendium i quiz traktują ją jako poprawną. Tam, gdzie klucz różni się od obecnych przepisów lub od fizyki (np. dawne krajowe przepisy o tlenie i lotach nocnych, stare wytyczne pierwszej pomocy), pod tekstem i pod odpowiedzią w quizie jest **adnotacja** z wyjaśnieniem. W bazie jest 37 takich pytań.

## Treść pytań a plik ULC

Pytania są zgodne z plikiem ULC `bpl.pdf`: te same numery, ta sama kolejność odpowiedzi (pierwsza jest poprawna) i ta sama treść. Poprawiony jest tylko zapis, bo w pliku ULC są błędy, które utrudniają czytanie:

- zgubione znaki, np. „15 0C” zamiast „15°C”, „m3” zamiast „m³”, „O2” zamiast „O₂”,
- sklejone wyrazy i oczywiste literówki, np. „oczyi”, „Prezez ULC”,
- ukośniki użyte jako nawiasy, proste cudzysłowy, spacje przed dwukropkiem, zakresy liczb bez półpauzy.

45 pytań nie pochodzi z pliku z 4.04.2025, tylko z wcześniejszej listy pytań ULC (PL(FB), 12.10.2012). Jedenaście z nich ma numery, których w pliku z 2025 nie ma:

- „Człowiek”: PL040-0170, PL040-0234, PL040-0235,
- „Meteorologia”: PL050-0029, PL050-0041, PL050-0047, PL050-0083,
- „Nawigacja”: PL060-0192, PL060-0193, PL060-0194, PL060-0195.

Pozostałe 34 to pytania z „Prawa lotniczego”, pod których numerami plik z 2025 ma już inne pytanie. Mają w numerze dopisek „/2012”, np. PL010-0027/2012, i stoją w bazie obok aktualnego pytania o tym samym numerze. Część z nich opisuje dawne krajowe przepisy o licencjonowaniu – mówi o tym adnotacja.

Wszystkie 45 mają w `data/bank.json` pole `"src": "2012"`. Pozostałe numery pytań w tych działach są w obu plikach te same; tam, gdzie ULC zmienił tylko brzmienie pytania albo odpowiedzi, w bazie jest wersja z 2025.

Dział „Łączność” ma 72 pytania, których nie ma w żadnym z tych dwóch plików ULC:

- PL090-0019 i PL090-0022 – pytania z numerami ULC (`"src": "ulc"`),
- RT-01 do RT-71 (bez RT-35) – 70 pytań z radiotechniki: jednostki, modulacja, nadajnik, odbiornik superheterodynowy, anteny. Nie mają numerów ULC i mają po trzy odpowiedzi (`"src": "rt"`).

Te pytania są w tej samej puli co pytania ULC z „Łączności”, więc losuje je też egzamin próbny.

49 pytań o numerach TEST-01 do TEST-49 pochodzi z papierowego testu ułożonego z bazy pytań ULC (96 pytań z ośmiu przedmiotów, bez „Łączności”). 47 pytań z tego testu było już w bazie. Dodane zostały te, których nie ma w żadnym z dwóch plików ULC (37), i te, które w bazie mają tylko odpowiednik o innym brzmieniu (12):

- „Prawo lotnicze”: TEST-01 do TEST-04,
- „Ogólna wiedza o statku powietrznym”: TEST-05 do TEST-16,
- „Wykonanie i planowanie lotu”: TEST-17 do TEST-28,
- „Meteorologia”: TEST-29 do TEST-33,
- „Nawigacja”: TEST-34 do TEST-41,
- „Procedury operacyjne”: TEST-42 do TEST-49.

Te pytania nie mają numerów ULC i **nie mają klucza ULC** – na arkuszu były tylko odpowiedzi osoby zdającej. Poprawną odpowiedź ustalono na podstawie przepisów (Part-BOP z AMC i GM, Part-ML, SERA, Prawo lotnicze) i treści kompendium. Każde z nich ma o tym adnotację i pole `"src": "test"`; część ma trzy odpowiedzi. Egzamin próbny losuje je razem z pytaniami ULC z tego samego przedmiotu.

Opis poprawek: [CHANGELOG.md](CHANGELOG.md).

## Zgłaszanie błędów i pomysłów

Zauważyłeś błąd w treści, pytanie ze złą odpowiedzią, odnośnik do niewłaściwego fragmentu albo masz pomysł na nową funkcję?

- załóż [zgłoszenie (Issue)](../../issues/new/choose) – są gotowe szablony,
- albo napisz: **korona.mateusz@gmail.com**. W quizie przy każdym pytaniu jest link „Zgłoś problem z tym pytaniem”, który wypełnia temat wiadomości za Ciebie.

Poprawki mile widziane jako pull requesty – zobacz niżej, jak zbudować kompendium.

## Struktura repozytorium

```
src/
  shell_head.html      nagłówek strony: style (kolory, tryb ciemny, układ)
  shell_body.html      szkielet strony: pasek, menu, quiz, kontakt; {{BLOCKS}} = bloki wiedzy
  shell_script.js      logika strony: nawigacja, quiz, egzamin próbny, odnośniki, kalkulatory
  blocks/NN_nazwa.html bloki wiedzy – jeden plik = jeden blok
data/
  bank.json            1069 pytań (pierwsza odpowiedź = poprawna według klucza, adn = adnotacja, src = pytanie spoza pliku ULC z 2025)
  refs_manual.json     ręczne poprawki odnośników pytanie → fragment tekstu
scripts/
  link_refs.py         łączy każde pytanie z fragmentem tekstu, który je wyjaśnia
  build.py             składa stronę docs/index.html i eksportuje CSV
  build_pdf.py         buduje PDF (dwa przebiegi – numery stron w spisie treści)
pdf/
  render.js            render PDF w Chromium (Playwright)
  transform.js         zamienia stronę na dokument do druku (okładka, spis, dodatek z bazą pytań)
  print.css            style druku
docs/                  gotowe pliki do publikacji (GitHub Pages): strona, PDF, CSV
INSTRUKCJA.md          instrukcja korzystania z kompendium dla kursantów
CHANGELOG.md           historia zmian
VERSION                data wersji pokazywana na stronie i w PDF
```

## Jak edytować treść

- **Tekst kompendium** – pliki `src/blocks/*.html`. Każdy blok to `<section class="block" id="…" data-title="…" data-group="…">`. Fragmenty, które odpowiadają tylko na pytania z bazy ULC, są na końcu bloku w sekcji „Z bazy ULC – do zapamiętania”.
- **Adnotacja w tekście** – wewnątrz punktu listy: `<span class="adn"><b>Adnotacja:</b> …</span>`.
- **Baza ULC** – `data/bank.json`. Nie zmieniaj treści pytań ani klucza. Dozwolone są tylko poprawki zapisu (literówki, zgubione znaki, spacje) – opisz je w [CHANGELOG.md](CHANGELOG.md). Zastrzeżenia do klucza wpisuj jako `"adn"`.
- **Odnośniki** – tworzą się automatycznie. Jeśli pytanie prowadzi do złego fragmentu, dopisz do `data/refs_manual.json` wpis `"ID_PYTANIA": "<id bloku>|<fragment tekstu docelowego punktu>"`. Pytania o niskiej pewności dopasowania lądują w `build/refs_review.json`. Fragmenty wewnątrz elementu z klasą `refs-manual` są pomijane przy automatycznym dopasowaniu – można do nich prowadzić tylko wpisem w `data/refs_manual.json`.
- **Data wersji** – plik `VERSION`. Każdą zmianę dopisz też do [CHANGELOG.md](CHANGELOG.md).

Po każdej zmianie przebuduj pliki w `docs/` i dodaj je do commita.

## Budowanie

Strona i CSV (Python 3.9+):

```sh
pip install -r requirements.txt
python3 scripts/build.py
```

Skrypt sprawdza, czy każde z 1069 pytań ma odnośnik do tekstu i czy w HTML nie ma powtórzonych identyfikatorów ani pustych kotwic – przy błędzie przerywa budowanie.

PDF (dodatkowo Node.js 18+):

```sh
npm install
npx playwright install chromium
python3 scripts/build_pdf.py
```

## Licencja

- **Treść kompendium** (`src/blocks/`, adnotacje oraz strona i PDF w `docs/`) – [CC BY-NC-SA 4.0](LICENSE-CONTENT.md): możesz kopiować i przerabiać z podaniem autora, niekomercyjnie i na tych samych warunkach.
- **Kod** (`scripts/`, `pdf/`, `src/shell_*`) – [MIT](LICENSE).
- **Pytania** (`data/bank.json` poza adnotacjami) nie są objęte licencją repozytorium: pochodzą z publicznych plików Urzędu Lotnictwa Cywilnego, a 72 pytania z działu „Łączność” i 49 pytań z testu (TEST-…) – spoza tych plików.

## Zastrzeżenie

Kompendium jest pomocą do nauki, a nie oficjalnym materiałem ULC ani szkoły lotniczej. W sprawach przepisów rozstrzygają aktualne akty prawne, AIP Polska i instrukcja użytkowania balonu (AFM).
