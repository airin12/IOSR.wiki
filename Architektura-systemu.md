### Diagram architektury

[[iosr4.png]]

## 1. Grafana

Grafana jest głównym elementem, z którym komunikuje się użytkownik. 
Umożliwi ona stworzenie Data Source'a dla Apache Sparka i wysyłanie zapytań w celu pobrania danych i wyświetlenia ich na wykresie. Za odpowiednie wyświetlanie danych i pobieranie ich ze Sparka będzie odpowiadało rozszerzenie "Apache Spark Client". Komunikowało się ono będzie z odpowiednim REST service'm i wysyłało zapytanie w formacie JSON.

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

Będzie to moduł pośredniczący w komunikacji pomiędzy Grafaną a Apache Spark. Będzie on odpowiadał za konwersję zapytania z Grafany do Sparka, a także za odbiór wyników i przesłanie ich do Grafany w odpowiednim formacie.

## 3. Apache Spark

W systemie będzie znajdował się klaster Sparka z Cluster Managerem i jednym Workerem. 
Konieczne będzie utworzenie dodatkowego modułu "OpenTSDB Client", aby umożliwić pobranie danych. Następnnie dane te zostaną zapisane w RDD i odpowiednio zmapowane na tablice co pozwoli wykonywać na nich operacje SparkSQL. Do komunikacji z bazą zostaną użyte odpowiednie biblioteki OpenTSDB.
OpenTSDB Client będzie tworzył odpowiednie zapytanie używając danych otrzymanych z Grafana REST Service.  

Wymagane parametry zapytania OpenTSDB:
- metryka
- agregator
- data początkowa

Dodatkowo można podawać takie parametry jak:
- tagi
- data końcowa
- downsampling

Jeśli dodatkowo podane zostało zapytanie SparkSQL zostanie ono wykonane po wczytaniu danych do RDD. Następnie dane zostaną przekazane do Grafany.

## 4. OpenTSDB

Baza danych typu timeseries. Udostępnia interfejs REST do zapisywania danych. Korzystają z niego generatory oraz program do wczytywania danych z pliku. Wszystkie dane są zapisywane w bazie HBase. Do zapisu używane jest odpowiednie API HBase. 

Wymagane parametry zapytań podane są powyżej.

W systemie będzie uruchomiona jedna instancja OpenTSDB.

## 5. HBase

Rozproszona baza danych, z której korzysta OpenTSDB do zapisywania danych. W systemie będzie uruchomiony HBase master oraz jeden HBase regionserver.



## Skalowanie systemu

W celu skalowania systemu w przypadku znaczącego zwiększenia się ilości danych można dołożyć dodatkowe do hosty i uruchomić na nich dodatkowe instancje poszczególnych elementów systemów.  

W celu lepszej skalowalności można:
- uruchomić dodatkowe DataNode'y HDFS'a 
- uruchomić dodatkowe HBase regionservery
- uruchomić dodatkowe Apache Spark Workery
- uruchomić dodatkowe instancje OpenTSDB

Niestety OpenTSDB nie może utworzyć klastra. Wszystkie instancje są niezależne, więc zapytania musiały by być kierowane pod różne adresy.