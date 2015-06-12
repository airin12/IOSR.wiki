## Przypadek testowy pierwszy
Test polegał na wykonaniu zapytania do Grafana REST Service'u i sprawdzeniu jak szybko zostanie utworzony RDD w zależności od ilości slave'ów. Czas był mierzony na zdalnym hoście więc nie uwzględnia przesyłania przez sieć. Zakres danych to 6 lub 3 godziny. W każdym zakresów w bazie był zapisany jeden wiersz danych na daną sekundę.  


[[t1.png]]

## Przypadek testowy drugi
Test polegał na zmierzeniu czasu od wysłania zapytania do Grafana REST Service do otrzymania odpowiedzi. Testowane były dwa różne zapytania SQL oraz różna ilośc hostów.  
[[t2.png]]
## Przypadek testowy trzeci
### 1 slave
**1000 ms**  
[[t3_1.png]]  
**500 ms**  
[[t3_2.png]]  
**100 ms**  
[[t3_3.png]]  
### 4 slaves
**1000 ms**  
[[t3_4.png]]  
**500 ms**  
[[t3_5.png]]  
**100 ms**  
[[t3_6.png]]  