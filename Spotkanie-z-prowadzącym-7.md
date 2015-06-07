Na spotkaniu został przekazany dotychczasowy postęp. Udało się dodać wymagane testy jednostkowe jak również połączyć Grafanę ze Sparkiem co zostało zademonstrowane. Upewniono się, że nody sparkowe odwołują się bezpośrednio do region serverów.
Uwagi prowadzącego:
* należy uzupełnić szczegółowo minutki ze spotkań
* timestampy używane w obecnej formie w Grafanie są niewygodne, należałoby to zmienić
* należy dodać walidację do TSDBQueryParametrization ("Co jeśli użytkownik wpisze 'Ala ma kota' jako timestamp?")
* należy wrzucić kod Grafany na repo.

Omówione zostały zaproponowane przez nas przypadki testowe:
Pierwszy z zaproponowanych został zaaprobowany przez prowadzącego, przy czym chciałby, aby wykonać testy przy liczbie slavów od 1 do 4 i stałej ilości danych.
Drugi test powinien mieć dwie zmienne: jedną wielkość infrastruktury (ilość slavów, wielkość środowiska), drugi wymiar - ilość danych podlegających zapytaniu (np. zakres 1h, 2h, 4h..).
Trzeci test powinien sprawdzać jak zmienia się czas reakcji w zależności od strumienia danych napływających. W tym celu konieczny jest generator z regulowanymi odstępami pomiędzy kolejnymi zapytaniami. Po jego uruchomieniu uruchomić drugiego demona testowego, który będzie w tym samym czasie wykonywał zapytania restowe i sprawdzał jak zmienia się opóźnienie, zbadać różnice pomiędzy czasem dodania danej testowej do czasu pojawienia się jej w wynikach zapytań.
Na spotkaniu 12.06 powinniśmy przedstawić wyniki testów obciążeniowych i raport z pokrycia testami jednostkowymi.
Należy do tego czasu:
- uzupełnić implementację Grafany (obsługa wielu metryk na raz, agregaty, rysowanie wartości pojedynczej jako linii)
Ostatnie spotkanie odbędzie się 19.06 do tego czasu należy uzupełnić dokumentację (minutki, diagramy powinny być aktualne itp.