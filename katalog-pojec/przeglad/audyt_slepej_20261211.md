# Audyt rozbieżności ślepej próby S009

Data: 2026-12-12. Zakres: porównanie wyniku ślepej próby 400 kandydatów z końcowym
`katalog.csv`, a następnie merytoryczna ocena rozbieżności według `PRZEGLAD.md`.

## Wyniki porównania

Końcowy katalog i ślepy przegląd różnią się w 57 z 400 wpisów: w 32 statusie i w 57
klasie roli. Zgodność wynosi:

| Miara | Zgodność |
| --- | ---: |
| status | 92,0% (368/400) |
| czy wpis wskazuje typ | 94,25% (377/400) |
| klasa roli | 85,75% (343/400) |

19 z 400 pozycji było objętych korektami po zrobieniu ślepej próby. Po wyłączeniu tych
pozycji — żeby nie traktować zmian po próbie jako niezależnego testu — zgodność na 381
pozostałych wpisach wynosi: status 92,65%, typ 94,23%, klasa roli 86,35%.

To nadal **zgodność dwóch ocen**, a nie pomiar poprawności względem złotego standardu.
Nie daje podstaw do stwierdzenia, że katalog ma 95% poprawności. Ocena poniżej to
niezależna adjudykacja modelowa, nie weryfikacja prawnika ani złoty standard.

Pełna lista wszystkich 57 rozbieżności, obu decyzji, przykładów i adresów jest w
[`audyt_slepej_20261211_rozbieznosci.csv`](audyt_slepej_20261211_rozbieznosci.csv).

## Mocne kandydatury na błędne decyzje końcowego katalogu

To pozycje, w których etykieta w katalogu jest słabo zgodna z regułą S009 lub z
przykładem. „Proponowana rola” wymagałaby zatwierdzenia przez ponowne scalenie
korekty; tutaj katalogu nie zmieniono.

| ID | Wzorzec | Decyzja katalogu | Co wydaje się błędne |
| --- | --- | --- | --- |
| W1-04409 | `w szczególności na podstawie` | `skladnik:odesłanie` | Przykład odsyła do badań, nie do przepisu ani aktu. Rozważyć odrzucenie lub zawęzić rolę odesłania do źródeł prawnych. |
| W4-00555 | `być + zlokalizowana` | `skladnik:warunek` | Przykład opisuje położenie („na których jest zlokalizowana”), nie przesłankę zastosowania; pasuje raczej `typ:cecha` albo odrzucenie. |
| W4-01505 | `być + nadzorowana` | `skladnik:warunek` | Przykład opisuje stan produkcji; brak warunku w samej konstrukcji. Prawdopodobnie `typ:cecha`. |
| W5-00263 | `zwróci się` | odrzucony | W przykładzie niezwrócenie się strony jest przesłanką uznania żądania za wycofane. Prawdopodobnie `skladnik:warunek`. |
| W5-00897 | `zarejestrował się` | odrzucony | Brak rejestracji operatora jest przesłanką kary. Prawdopodobnie `skladnik:warunek`. |
| W7-02604 | `które zostało` | odrzucony | „Które zostało zajęte lub skonfiskowane” określa kwalifikującą okoliczność. Prawdopodobnie `skladnik:warunek`. |
| W9-00276 | `czyny określone w` | `typ:sankcja;skladnik:odesłanie` | Wzorzec wskazuje czyny przez odesłanie; sankcję niesie szersze zdanie („tej samej karze… podlega”), a nie ten zwrot. Prawdopodobnie samo `skladnik:odesłanie`. |
| W9-00452 | `technicznymi wydanymi na podstawie` | odrzucony | Przykład zawiera jawne odesłanie do art. 7 ust. 4 rozporządzenia. Prawdopodobnie `skladnik:odesłanie`. |
| W9-00684 | `podlegająca podziałowi zgodnie z` | odrzucony | „Zgodnie z ust. 1” jest jawnym odesłaniem. Prawdopodobnie `skladnik:odesłanie`. |
| W11-00065 | `następujące dane` | odrzucony | Przykład „zawiera następujące dane:” wprowadza wymagany zakres treści. Prawdopodobnie `typ:obowiązek`. |
| W11-00138 | `pod uwagę` | `typ:obowiązek;typ:delegacja` | „Organ bierze pod uwagę:” wylicza kryteria decyzji; nie jest delegacją do wydania aktu. Usunąć `typ:delegacja`. |
| W11-00244 | `polegające na` | odrzucony | W przykładzie wylicza, na czym polega określone pojęcie. Prawdopodobnie `typ:definicja`. |
| W11-00567 | `stosuje się w przypadku gdy` | `typ:zakres;typ:odesłanie;skladnik:warunek` | „Nie stosuje się przepisu … gdy” wyznacza zakres i warunek; samo wyłączenie stosowania nie musi być `typ:odesłanie`. Usunąć tę rolę albo uzasadnić ją osobno. |
| W11-01102 | `osoby która` | odrzucony | Dwukropek wprowadza kwalifikacje osoby, czyli warunki. Prawdopodobnie `skladnik:warunek`. |
| W11-02643 | `postępowanie dyscyplinarne umarza się jeżeli` | `typ:obowiązek;skladnik:warunek` | Umorzenie jest skutkiem prawnym po spełnieniu przesłanek, nie obowiązkiem podmiotu. Prawdopodobnie `typ:skutek;skladnik:warunek`. |

## Rozbieżności nierozstrzygnięte

Przykłady takie jak `W4-01586` („nie jest dofinansowana”), `W6-00759` („nie zaliczają
do kosztów”), `W11-01457` („mogą być przeznaczone na”) i `W12-00132` („Rejestr”)
zależą od tego, czy traktujemy je jako warunek, cechę, zakaz, wartość albo typ
ustrojowy. Nie uznaję ich za potwierdzone błędy bez osobnego rozstrzygnięcia reguły.

