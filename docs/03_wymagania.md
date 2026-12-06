# 03. Wymagania

## 3.1. Wymagania funkcjonalne

<!-- Priorytet MoSCoW: M (Must), S (Should), C (Could), W (Won't – tym razem nie). Źródło: kto/co zgłosiło wymaganie (INT-xx, wywiad z dnia…). -->

| ID | Wymaganie (System musi/powinien…) | Aktor | Priorytet | Źródło | Historyjki |
|---|---|---|---|---|---|
| WF-01 | System musi umożliwiać nauczycielowi wystawienie oceny uczniowi z przypisanego przedmiotu. | Nauczyciel/Wychowaca | M | INT-02,INT-03, wywiad 1 | US-01|
| WF-02 |System musi umożliwiać nauczycielowi edycję wystawionej oceny |Nauczyciel |M |INT-02,INT-03 wywiad 1  |US-02 |
| WF-03 |System musi umożliwiać uczniowi przeglądanie własnych ocen |Uczeń |M |INT-04, wywiad 1  |US-03 |
| WF-04 |System musi umożliwiać rodzicowi przeglądanie  ocen swojego dziecka|Rodzic |M |INT-05, wywiad 1  |US-04 |
| WF-05 | System musi umożliwiać nauczycielowi wstawienie obecności/nieobecności/spóźnienia uczniowi z przypisanego przedmiotu. | Nauczyciel/Wychowawca | M | INT-02, INT-03, wywiad 1 | US-05 |
| WF-06 | System musi umożliwiać uczniowi przeglądanie własnej frekwencji z przypisanego przedmiotu. | Uczeń | M | INT-04, wywiad 1 | US-06|
| WF-07 | System musi umożliwiać rodzicowi/ opiekunowi ucznia przeglądanie  frekwencji własnego dziecka. | Rodzic/Opiekun | M | INT-05, wywiad 1 | US-07 |
| WF-08 | System musi umożliwiać komunikację elektroniczną nauczyciela/wychowawcy z rodzicem/rodzicami  | Nauczyciel/Wychowawca | M | INT-02, INT-03, wywiad 1 | US-08 |
| WF-09 | System musi umożliwiać komunikację elektroniczną rodzica/opiekuna z nauczycielem/wychowawcą ucznia | Rodzic/Opiekun | M | INT-04, wywiad 1 | US-01, US-02 |
| WF-10 | System musi umożliwiać pracownikowi szkoły zarządzanie danymi uczniów i klas. | Pracownik szkoły | M | INT-07, wywiad 1 | US-09 |
| WF-11 | System musi umożliwiać administratorowi systemu sprawne zarządzanie kontami użytkowników. | Administrator | M | INT-06, wywiad 1 | US-10 |
| WF-12 | System powinien umożliwiać nauczycielowi, pełniącemu dyżur na  świetlicy szkolnej, prowadzenie ewidencji i wstawianie obecności podczas pobytu na świetlicy/informację o uczestnictwie w zajęciach dodatkowych | Nauczyciel | S | INT-02, wywiad 1 | US-11 |

## 3.2. Wymagania niefunkcjonalne

<!-- Każde wymaganie MUSI być mierzalne/weryfikowalne. Kategorie jakości wg ISO/IEC 25010 (wyd. 2023; w nawiasie nazwy z wyd. 2011). Wymagania prawne to ograniczenia spoza modelu jakości – zapisujemy je w tej samej tabeli z kategorią „Ograniczenie prawne”. -->

| ID | Kategoria | Wymaganie | Miara / sposób weryfikacji | Priorytet |
|---|---|---|---|---|
| WNF-01 | Efektywność wydajnościowa | Główny widok dziennika elektronicznego ładuje się w czasie ≤ 2 s dla 95% żądań przy 50 równoczesnych użytkownikach. | test obciążeniowy | M |
| WNF-02 | Bezpieczeństwo | System musi przechowywać hasła użytkowników w postaci bezpiecznych skrótów kryptograficznych, z wykorzystaniem mechanizmu przeznaczonego do haszowania haseł.|Przegląd konfiguracji i test bezpieczeństwa |M |
| WNF-03 | Niezawodność |System musi zapewniać dostępność na poziomie co najmniej 99% w skali miesiąca, z wyłączeniem wcześniej zaplanowanych przerw technicznych. |Monitoring dostępności i raport miesięczny |Monitoring dostępności i raport miesięczny |
| WNF-04 | Zdolność interakcji: inkluzywność (dostępność, accessibility) | Interfejs spełnia WCAG 2.2 na poziomie AA. | audyt narzędziem + checklista | S |
| WNF-05 |Zdolność interakcji (użyteczność)  |Użytkownik powinien móc dotrzeć do podstawowych funkcji systemu (oceny, frekwencja) w maksymalnie 3 działaniach od ekranu głównego. |Test użyteczności z udziałem użytkowników |M |
| WNF-06 | Łatwość utrzymania (utrzymywalność) |System powinien umożliwiać administratorowi odtworzenie działania po awarii na podstawie kopii zapasowej w czasie nie dłuższym niż 4 godziny. |Test odtworzeniowy |M |
| WNF-07 | Ograniczenie prawne (poza ISO 25010) | System przetwarza dane osobowe zgodnie z RODO. | przegląd z checklistą z 08_bezpieczenstwo | M |

## 3.3. Historyjki użytkownika

<!--
Format: Jako <aktor> chcę <cel>, aby <korzyść>.
Kryteria akceptacji w formacie Given/When/Then (Zakładając/Gdy/Wtedy). Min. 2 kryteria na historyjkę, w tym 1 scenariusz błędny.
Historyjka spełnia INVEST.
-->

### US-01: Wstawianie ocen

**Jako** Nauczyciel **muszę**  wstawiać do dziennika oceny uczniów z przypisanych do mnie przedmiotów.

- Wymaganie: WF-01· Priorytet: M · Szacunek: [punkty / S-M-L]

**Kryteria akceptacji:**

```gherkin

Scenariusz: Udane wystawienie oceny
  Zakładając że jestem zalogowanym nauczycielem
  I jestem przypisany do klasy 5A i przedmiotu Matematyka
  Gdy wybiorę ucznia z klasy 5A
  I wprowadzę ocenę 4
  I zatwierdzę jej zapis
  Wtedy ocena zostanie zapisana w systemie
  I będzie widoczna na koncie tego ucznia

Scenariusz: Brak uprawnień do wystawienia oceny
  Zakładając że jestem zalogowanym nauczycielem
  I nie jestem przypisany do klasy 4B
  Gdy spróbuję wystawić ocenę uczniowi z klasy 4B
  Wtedy system odmówi wykonania operacji
  I wyświetli komunikat o braku uprawnień
  I ocena nie zostanie zapisana
```

### US-02: Edycja ocen
**Jako** Nauczyciel **muszę ** edytować oceny w dzienniku z przypisanych przeze mnie przedmiotów, np. po poprawie przez Ucznia na wyższą ocenę.

- Wymaganie: WF-02· Priorytet: M · Szacunek: [punkty / S-M-L]
```gherkin
Scenariusz: Udana edycja oceny
  Zakładając że jestem zalogowanym nauczycielem
  I jestem przypisany do klasy 5A i przedmiotu Matematyka
  Gdy wybiorę ucznia z klasy 5A, który np. poprawił ocenę z klasówki
  I zmienię mu ocenę np. z 2 na 4
  I zatwierdzę jej zapis
  Wtedy zmieniona ocena zostanie zapisana w systemie
  I będzie widoczna na koncie tego ucznia

Scenariusz: Brak uprawnień do zmiany oceny
  Zakładając że jestem zalogowanym nauczycielem
  I  jestem przypisany do klasy 4B, ale prowadzę przedmiotu Matematyka
  Gdy spróbuję zmienić ocenę uczniowi z klasy 4B
  Wtedy system odmówi wykonania operacji
  I wyświetli komunikat o braku uprawnień
  I ocena nie zostanie zapisana  
```
### US-03: Sprawdzenie oceny przez ucznia

**Jako** Uczeń  **chcę ** sprawdzić oceny w dzienniku z konkretnego przedmiotu, np. fizyki.

- Wymaganie: WF-03· Priorytet: M · Szacunek: [punkty / S-M-L]

```gherkin
Scenariusz: Sprawdzenie oceny
  Zakładając że jestem zalogowanym uczniem
  I jestem przypisany do klasy 5A 
  Gdy wybiorę przedmiot Matematyka 
  Wtedy zobaczę ostatnio wstawione oceny
 
```
### US-04: Sprawdzenie oceny przez rodzica/opiekun

**Jako** Rodzic/opiekun **chcę ** sprawdzić oceny swojego dziecka w dzienniku, kontrolując jego postępy w nauce.

- Wymaganie: WF-04· Priorytet: M · Szacunek: [punkty / S-M-L]

```gherkin
Scenariusz: Sprawdzenie oceny 
  Zakładając że jestem zalogowanym rodzicem/opiekunem, 
  I chcę sprawdzić oceny swojego dziecka 
  Gdy wybiorę przedmiot Biologia 
  Wtedy zobaczę ostatnio wstawione oceny
  
Scenariusz: Nieudane sprawdzenie oceny 
  Zakładając że jestem zalogowanym rodzicem/opiekunem, 
  I chcę sprawdzić oceny swojego dziecka 
  Gdy wybiorę przedmiot Biologia 
 I wyświetli mi się komunikat o braku dostępu do bazy ocen
 Wtedy nie zobaczę ostatniej oceny
  
```
### US-05: Wstawienie frekwencji ucznia z danego przedmiotu

**Jako** Nauczyciel **muszę**  wstawiać do dziennika frekwencję uczniów z przypisanych do mnie przedmiotów.

- Wymaganie: WF-05· Priorytet: M · Szacunek: [punkty / S-M-L]

```gherkin
Scenariusz: Udane dodanie frekwencji
  Zakładając że jestem zalogowanym Nauczycielem, 
  I prowadzę zajęcia w klasie 5A , przedmiot Język polski 
  Wtedy sprawdzam obecność uczniów
  I wstawiam odpowiednio obecność/nieobecność/spóźnienie uczniowi
  Wtedy zatwierdzam frekwencję i jest ona widoczna w systemie
  
Scenariusz: Nieudane dodanie frekwencji 
  Zakładając że jestem zalogowanym Nauczycielem,, 
  I jestem przypisany do klasy 6B, ale nie prowadzę przedmiotu Biologia 
 Kiedy próbuję wstawić uczniowi obecność itp
 Wtedy  wyświetli mi się komunikat o braku uprawnień do wstawienia frekwencji
 I dana obecność lub nieobecność nie zostanie uwzględniona w systemie
  
```  
### US-06: Sprawdzenie swojej frekwencji przez ucznia z danego przedmiotu

**Jako** Uczeń  **chcę ** sprawdzić , czy nauczyciel z pierwszego przedmiotu wstawił mi obecność czy spóźnienie

- Wymaganie: WF-06· Priorytet: M · Szacunek: [punkty / S-M-L]

```gherkin
Scenariusz: Sprawdzenie obecności
  Zakładając że jestem zalogowanym uczniem
  I jestem przypisany do klasy 5A 
  Gdy wybiorę przedmiot Matematyka 
  Wtedy zobaczę obecność lub spóźnienie
  I mogę o tym porozmawiać z nauczycielem.
```
### US-07: Sprawdzenie  frekwencji ucznia z danego przedmiotu przez rodzica/opiekuna

**Jako** Rodzic/Opiekun  **chcę ** sprawdzić , czy moje dziecko było obecne/nieobecne/spóźnione na lekcję.

- Wymaganie: WF-07· Priorytet: M · Szacunek: [punkty / S-M-L]

```gherkin
Scenariusz: Sprawdzenie obecności 
  Zakładając że jestem zalogowanym rodzicem/opiekunem, 
  I chcę sprawdzić obecność swojego dziecka na zajęciach
  Gdy wybiorę konkretny dzień z kalendarza
  Wtedy wyświetli mi się plan lekcji z danego dnia
  I obecność zaznaczona na zielono oznacza, że dziecko było na zajęciach
  
Scenariusz: brak obecności
  Zakładając że jestem zalogowanym rodzicem/opiekunem, 
  I chcę sprawdzić obecność swojego dziecka na zajęciach
  Gdy wybiorę przedmiot Biologia 
  Wtedy okazuje się, że ten przedmiot prowadził nauczyciel na zastępstwo
  I nie ma on uprawnień do wstawienia obecności/nieobecności  itp
  Wtedy nie zobaczę , czy dziecko było obecne na zajęciach
 ```
### US-08: Komunikacja elektroniczna z rodzice/opiekunem ucznia

**Jako** Nauczyciel/Wychowawca **muszę**  przekazać rodzicom/opiekunom ważne informacje na temat np. nadchodzących wydarzeń w szkole,  swoje wnioski i uwagi, prośby, przypomnienia itp. 

- Wymaganie: WF-08 · Priorytet: M · Szacunek: [punkty / S-M-L]

```gherkin
Scenariusz: Udane wysłanie wiadomości
  Zakładając że jestem zalogowanym Nauczycielem
  I muszę wysłać do rodziców/opiekunów informacje np. na temat najbliższych wolnych dni
  Gdy wybieram funkcję wysłania wiadomości
  Wtedy wyświetli mi się lista uczniów przypisanych do mojej klasy
  I do uczniów przypisani są rodzice/opiekunowie
  Wtedy umieszczam rodziców/opiekunów jako adresatów wiadomości
  I wpisuję jej treść
  Gdy wyślę wiadomość
  Wtedy mam pewność, że dotrze ona do adresatów
  
Scenariusz: Nieudane wysłanie wiadomości
  Zakładając że jestem zalogowanym Nauczycielem
  I muszę wysłać do rodziców/opiekunów informacje np. na temat najbliższych wolnych dni
  Gdy wybieram funkcję wysłania wiadomości
  Wtedy wyświetli mi się lista uczniów przypisanych do mojej klasy
  I do uczniów przypisani są rodzice/opiekunowie
  Wtedy zauważam, że nie wszyscy rodzice/opiekunowie są ujęci na liście
  I wiadomość może nie dotrzeć do wszystkich zainteresowanych.
 ```
### US-09: Zarządzanie danymi klas i uczniów.

**Jako** Pracownik szkoły **muszę**  zarządzać danymi klas i uczniów.

- Wymaganie: WF-10 · Priorytet: M · Szacunek: [punkty / S-M-L]

```gherkin
Scenariusz: Udana aktualizacja danych ucznia
  Zakładając, że jestem zalogowanym Pracownikiem szkoły 
  I muszę zaktualizować dane ucznia z 3B
  Wtedy w dzienniku wybieram klasę 3B
  I wskazuję tego konkretnego ucznia
  Wtedy wpisuję mu nowy adres zamieszkania, podany przez Rodzica/Opiekunaa
  I zatwierdzam zmianę
  Wtedy nowy adres zamieszkania jest przypisany do danego ucznia.
  
Scenariusz: Nieudana edycja danych ucznia
  Zakładając, że jestem zalogowanym Pracownikiem szkoły 
  I muszę zaktualizować dane ucznia z 4B
  Wtedy w dzienniku wybieram klasę 3B
  I z niewyjaśnionych przyczyn nie widać ucznia wśród pozostałych w tej klasie
  Wtedy muszę wnioskować do Administratora o sprawdzenie lub utworzenie konta dla ucznia
 ```
### US-10: Zarządzanie kontami użytkowników

**Jako** Administrator **muszę**  zarządzać kontami użytkowników, resetować hasła, dopisywać/usuwać uprawnienia

- Wymaganie: WF-11 · Priorytet: M · Szacunek: [punkty / S-M-L]

```gherkin
Scenariusz: Dodanie nowego konta użytkownika
  Zakładając, że jestem zalogowanym Administratorem
  I muszę dodać nowe konto użytkownika do systemu
  Gdy jest to np. konto nowego nauczyciela
  Wtedy sprawdzam, jakie przedmioty ma mieć przypisane
  I do których klas i uczniów powinien mieć dostęp
  Gdy dodaję nowe konto
  I zatwierdzam dodanie go do systemu
  Wtedy nowemu użytkownikowi przekazuję dane do zalogowania 
  
Scenariusz: Nieudane dodanie nowego użytkownika
  Zakładając, że jestem zalogowanym Administratorem
  I muszę dodać nowe konto użytkownika do systemu
  Gdy jest to np. uczeń przenoszony z innej szkoły
  Wtedy próbuję utworzyć mu konto w systemie
  I pokazuje się komunikat, że nie można dodać użytkownika
  Wtedy sprawdzam wszystkie okoliczności, dlaczego wyświetlił się taki błąd 
  I ponawiam próbę
 ```
## 3.4. Reguły biznesowe

| ID | Reguła |
|---|---|
| RB-01 | Każdy użytkownik musi posiadać indywidualne konto umożliwiające identyfikację jego roli w systemie. |
|RB-02 |Uczeń może przeglądać wyłącznie własne oceny i informacje dotyczące frekwencji.|
|RB-03 |Rodzic lub opiekun może przeglądać oceny i frekwencję wyłącznie przypisanego do niego dziecka.|
|RB-04 |Nauczyciel może wystawiać i edytować oceny wyłącznie uczniom z klas i przedmiotów, do których jest przypisany.|
|RB-05 |Każda ocena musi być przypisana do konkretnego ucznia, przedmiotu i nauczyciela.|
|RB-06 |Każdy wpis dotyczący frekwencji musi odnosić się do konkretnego ucznia i zajęć w określonym terminie.|
|RB-07 |Usprawiedliwienie nieobecności ucznia wymaga zatwierdzenia przez uprawnionego pracownika szkoły lub nauczyciela.|
|RB-08 |Użytkownik może wykonywać wyłącznie operacje dozwolone dla przypisanej mu roli|
|RB-09 |Konto użytkownika musi mieć określony status, np. aktywne lub nieaktywne.|
