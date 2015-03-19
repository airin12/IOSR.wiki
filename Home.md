# Spotkanie 1. (19.03.2015)

* Analiza struktury systemu.  
![](https://www.safaribooksonline.com/library/view/time-series-databases/9781491920909/images/tsdn_0402.png)
OpenTSDB  

![](http://opentsdb.net/img/tsdb-architecture.png)
* Instalacja bazy danych.  
* Zapoznanie z działaniem bazy typu TSDB (metryki, timestamps, mechanizmy put i query).
  
Użyte zapytania:
* tworzenie metryki
 - ./tsdb mkmetric agh.edu.pl
* telnet do OpenTSDB i dodanie rekordów
 -  put agh.edu.pl 1356998400 42.5 host=ja
* queries 
 - ./tsdb query 10y-ago sum agh.edu.pl host=ja
 - ./tsdb query 10y-ago max agh.edu.pl host=ja