## 1.Testowanie wydajności pobierania danych
**Opis:**  
Scenariusz ma na celu sprawdzenie jak wydajne jest pobieranie danych przez slave node'y Apache Sparka. W tym celu powinien zostać stworzony specjalny job, który będzie polegał wyłącznie na pobraniu danych z HBase'a. Test powinien zostać przeprowadzony z użyciem jednego slave'a oraz z większą ilością slave'ów (np, trzech). Następnie będzie można sprawdzić jak dokładanie kolejnych slave'ów będzie zwiększać szybkość.

**Wymagania:**  
Co najmniej 4 hosty.   
Trzy z nich będą miały uruchomione:
* HDFS Datanode
* HBase regionserver  

Jeden z nich będzie miał uruchomione:  
* HDFS Namenode
* HBase master  

Co najmniej na jednym hoście musi być uruchomione OpenTSDB.  

**Opis scenariusza:**  
1. Uruchomienie generatorów, aby zapełnić bazę. Sposób uruchamiania nie ma znaczenia, gdyż ten test się na tym nie skupia. Danych powinno być odpowiednio dużo (np. wartości dla każdej sekundy w przedziale kilku godzin).  
2. Uruchomienie jednego slave'a i kilkukrotne sprawdzenie szybkości wykonania joba testowego.  
3. Uruchomienie dodatkowych dwóch slave'ów i kilkukrotne sprawdzenie szybkości wykonania joba testowego.  

## 2. Testowanie wydajności całego systemu 
**Opis:**  
Scenariusz ma na celu sprawdzenie wydajność całego systemu. W tym celu będziemy sprawdzać jak dużo czasu mija od wysłania zapytania HTTP do Grafana REST Service do otrzymania wiadomości. Środowisko powinno mieć co najmniej 4 hosty. Powinny zostać przetestowane różne rodzaje zapytań Spark SQL, a także różne zakresy dat (np kilka godzin, cały dzień). Do pomiarów można użyć własnej aplikacji albo gotowego narzędzia.

**Wymagania:**  
Co najmniej 4 hosty.   
Trzy z nich będą miały uruchomione:
* HDFS Datanode
* HBase regionserver  

Jeden z nich będzie miał uruchomione:  
* HDFS Namenode
* HBase master  

Co najmniej na jednym hoście musi być uruchomione OpenTSDB.  

**Opis scenariusza:**  
1. Uruchomienie generatorów, aby zapełnić bazę. Sposób uruchamiania nie ma znaczenia, gdyż ten test się na tym nie skupia. Danych powinno być odpowiednio dużo (np. wartości dla każdej sekundy w przedziale kilku godzin).  
2. Uruchomienie jednego slave'a i wykonanie pomiarów czasu dla jednego slave'a. Pomiary powinny objąc różne zapytania SQL (np. select * from, select * from where ..). Powinny zostać przetestowane różne zakresy dat (np. kilka godzin, dane z całego dnia).
3. Uruchomienie dodatkowych dwóch slave'ów i ponowne wykonanie testów opisanych w punkcie 2 w celu porównania szybkości działania.