# 02. Słownik pojęć dziedziny

<!--
Zasady:
- Jedno pojęcie, jedna nazwa. Synonimy wpisujemy w osobnej kolumnie i NIE używamy ich w dokumentacji.
- Definicja w języku klienta, bez żargonu technicznego.
- Nazwa angielska posłuży w cz. 2 jako nazwa klasy/tabeli.
- Kolejność alfabetyczna.
-->

| Pojęcie | Nazwa ang. (dla kodu) | Definicja | Synonimy (niezalecane) | Przykład | Powiązane pojęcia |
|---|---|---|---|---|---|
|Dziennik elektroniczny| Electronic School Register | System informatyczny służący do rejestrowania i udostępniania informacji dotyczących przebiegu nauczania uczniów.
|Użytkownik |User| Osoba posiadająca konto umożliwiające korzystanie z systemu.
|Aktor| Actor | Osoba lub system zewnętrzny wchodzący w interakcję z projektowanym systemem.
|Interesariusz|Stakeholder |Osoba lub podmiot zainteresowany projektem, jego rezultatami lub mający wpływ na jego realizację.
|Rola użytkownika|User Role|Zestaw uprawnień określający zakres czynności dostępnych dla użytkownika.
|Ocena| Grade| Informacja określająca poziom osiągnięć edukacyjnych ucznia.
|Frekwencja|Attendance |Ewidencja obecności ucznia na zajęciach szkolnych.
|Nieobecność|Absence| Brak obecności ucznia na określonych zajęciach.
|Spóźnienie|Lateness|Przybycie ucznia na zajęcia po ich planowanym rozpoczęciu.
|Wiadomość|Message|Informacja tekstowa przekazywana pomiędzy użytkownikami systemu.
|Ogłoszenie| Announcement|Informacja przeznaczona do udostępnienia określonej grupie użytkowników.
|Klasa|Class|Grupa uczniów przypisana do określonego oddziału szkolnego.
|Przedmiot|School Subject|Dziedzina nauczania realizowana w ramach zajęć szkolnych.
|Nauczyciel|Teacher|Użytkownik odpowiedzialny za prowadzenie zajęć i dokumentowanie postępów uczniów.
|Uwierzytelnianie|Authentication|Użytkownik odpowiedzialny za prowadzenie zajęć i dokumentowanie postępów uczniów.
|Autoryzacja|Authorization|Proces sprawdzania, czy użytkownik posiada uprawnienia do wykonania określonej czynności.
|Konta użytkowników|Users Account|Zestaw danych identyfikujących użytkownika i umożliwiających mu dostęp do systemu.

## Wartości wyliczeniowe

<!-- Słowniki wartości: statusy, typy, kategorie. Przydadzą się w modelu danych. -->


### Status frekwencji

| Wartość | Nazwa angielska|Znaczenie |
|---|---|---|
| OBECNY| PRESENT|Uczeń uczestniczy w zajęciach.|
| NIEOBECNY |ABSENT| Uczeń nie uczestniczy w zajęciach.|
| SPÓŹNIONY |LATE|Uczeń spóźnił się na zajęcia |
| NIEOBECNOŚĆ USPRAWIEDLIWIONA |EXCUSED |Nieobecność ucznia została usprawiedliwiona.|
| NIEOBECNOŚĆ NIEUSPRAWIEDLIWIONA |UNEXCUSED|Nieobecność ucznia nie została usprawiedliwiona. |

### Status konta

| Wartość |Nazwa angielska |Znaczenie |
|---|---|--|
| AKTYWNE|ACTIVE |Konto umożliwia korzystanie z systemu|
| NIEAKTYWNE|INACTIVE | Konto czasowo lub trwale wyłączone|
| ZABLOKOWANE |BLOCKED|Konto zablokowane |

### Role użytkowników
| Wartość | Nazwa angielska|Znaczenie |
|---|---|---|
| NAUCZYCIEL| TEACHER|Użytkownik odpowiedzialny za prowadzenie zajęć i dokumentowanie wyników nauczania|
| UCZEŃ |STUDENT| Użytkownik pobierający naukę.|
| RODZIC |PARENT| Użytkownik monitorujący postępy edukacyjne dziecka|
| PRACOWNIK SZKOŁY |SCHOOL STAFF |Upoważniony pracownik administracyjny szkoły|
| ADMINISTRATOR |ADMINISTRATOR|Użytkownik zarządzający kontami, uprawnieniami i konfiguracją systemu. |
