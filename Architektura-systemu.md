### Diagram architektury

[[iosr4.png]]

## 1. Grafana

Grafana jest głównym elementem, z którym komunikuje się użytkownik. 
Umożliwi ona stworzenie Data Source'a dla Apache Sparka i wysyłanie zapytań w celu pobrania danych i wyświetlenia ich na wykresie. Za odpowiednie wyświetlanie danych i pobieranie ich ze sparka będzie odpowiadało rozszerzenie "Apache Spark Client". Komunikowało się ono będzie z odpowiednim REST service'm i wysyłało zapytanie w formacie JSON.

Wiadomość wysyłana do Apache Spark Client będzie zawierało parametry zapytania OpenTSDB oraz ewentualnie zapytanie SparkSQL.

Wymagane parametry zapytania OpenTSDB:
- metryka
- agregator
- data początkowa

Dodatkowo można podawać takie parametry jak:
- tagi
- data końcowa
- downsampling

Wiadomość wysyłana do Apache Spark Client może również zawierać zapytanie w języku SparkSQL.

## 2. Grafana REST Service

Będzie to moduł pośredniczący w komunikacji pomiędzy Grafaną a Apache Spark. Będzie on odpowiadał za odpowiednie przekazanie zapytania z Grafany do Sparka, a także za odbiór wyników i przesłanie ich do Grafany w odpowiednim formacie.


