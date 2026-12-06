# 05. Architektura systemu

## 5.1. Styl architektoniczny i uzasadnienie

<!-- np. monolit modularny / trójwarstwowa aplikacja web / SPA + REST API. Szczegółowe uzasadnienia w ADR. -->

## 5.2. Diagram kontekstu (C4, poziom 1)

```mermaid
C4Context
    title Diagram kontekstu – System dziennika elektronicznego
    Person(nauczyciel, "Nauczyciel", "Wpisuje oceny, frekwencję")
    Person(klient, "Dyrektor Szkoły", "Zarządza szkołą")
    Person(uczen, "Uczeń", "Pobiera naukę w szkole")
    Person(rodzic, "Rodzic/Opiekun", "Opiekuje się uczniem")
    Person(wychowawca, "Wychowawca", "Opiekuje się klasą w szkole")
    Person(admin, "Administrator", "Zarządza zasobami")
    Person(pracownik, "Pracownik szkoły", "Zarządza danymi uczniów")
    System(sys, "Dziennik elektroniczny", "Przechowuje informacje o ocenach, frekwencji")
    System_Ext(mail, "Serwer e-mail", "Wysyła powiadomienia")
    Rel(nauczyciel, sys, "Używa", "HTTPS")
    Rel(rodzic, sys, "Używa", "HTTPS")
    Rel(wychowawca, sys, "Używa", "HTTPS")
    Rel(uczen, sys, "Używa", "HTTPS")
    Rel(klient, sys, "Używa", "HTTPS")
    Rel(pracownik, sys, "Używa", "HTTPS")
    Rel(admin, sys, "Zarządza", "HTTPS")
    Rel(sys, mail, "Wysyła e-maile", "SMTP")
```

<!-- Jeśli C4Context nie renderuje się poprawnie, użyjcie flowchart z opisanymi węzłami. -->

## 5.3. Diagram kontenerów (C4, poziom 2)

```mermaid
flowchart LR
    U((Użytkownik)) -->|HTTPS| FE[Aplikacja SPA<br/>React]
    FE -->|REST/JSON| BE[Backend API<br/>np. Spring Boot / ASP.NET / Django]
    BE -->|SQL| DB[(Baza danych<br/>PostgreSQL)]
    BE -->|SMTP| MAIL[Serwer e-mail]
```

| Kontener | Technologia | Odpowiedzialność |
|---|---|---|
| | | |

## 5.4. Komponenty (C4, poziom 3) – dla backendu

<!-- Moduły/komponenty i ich zależności. -->

## 5.5. Projekt API

<!-- Lista endpointów (lub odnośnik do pliku OpenAPI w docs/api/openapi.yaml). -->

| Metoda | Ścieżka | Opis | Uprawnienia | UC/US |
|---|---|---|---|---|
| POST | /api/reservations | Utworzenie rezerwacji | Klient | UC-01 |

## 5.6. Stos technologiczny (propozycja dla cz. 2)

| Warstwa | Technologia | Uzasadnienie (ADR) |
|---|---|---|
| Frontend | | |
| Backend | | |
| Baza danych | | |
| Testy | | |

## 5.7. Decyzje architektoniczne

Lista ADR w katalogu [adr/](adr/):

| ADR | Tytuł | Status |
|---|---|---|
| [ADR-0000](adr/0000-wzor-adr.md) | Wzór (nie usuwać, kopiować) | wzór |
| ADR-0001 | [pierwsza decyzja zespołu] | |
