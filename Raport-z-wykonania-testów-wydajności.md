## Przypadek testowy pierwszy
Test polegał na wykonaniu zapytania do Grafana REST Service'u i sprawdzeniu jak szybko zostanie utworzony RDD w zależności od ilości slave'ów. Czas był mierzony na zdalnym hoście więc nie uwzględnia przesyłania przez sieć. Zakres danych to 6 lub 3 godziny. W każdym zakresów w bazie był zapisany jeden wiersz danych na daną sekundę.  


[[t1.png]]

## Przypadek testowy drugi
Test polegał na zmierzeniu czasu od wysłania zapytania do Grafana REST Service do otrzymania odpowiedzi. Testowane były dwa różne zapytania SQL oraz różna ilośc hostów.  
[[t2.png]]
## Przypadek testowy trzeci
Test polegał na uruchomieniu dwóch wątków. Jeden z nich dodawał dane do systemu, a drugi pobierał je (wykonywał job'a typu count) aby sprawdzić, jak szybko będą widoczne. Na wykresie na osi X zaznaczony jest upływ czasu od rozpoczęcia testu. Na osi Y znajduje się zaznaczona liczba rekordów jaką aktualnie zliczył wątek. Wątek generatora po każdym requeście dodającym dane inkrementuje licznik. Wątek czytajacy ustawia licznik na wartość otrzymaną z wykonanego job'a. Punkt na wykresie o współrzędnych x=1000,y=10 oznacza, że wątek po 1000 ms od rozpoczęcia testu ma wartość licznika ustawioną na 10. Wątek generatora ma gładką linię wykresu, gdyż odpowiedź na request przychodzi szybko i licznik jest zwiększany o 1. Wątek czytający zwiększa licznik o wiele wartości jednocześnie, ponieważ w czasie jednego zapytania do Grafana REST Service dodanych może być kilka/kilkanaście nowych danych w OpenTSDB (przez to wykres ma postać schodków). Aby zobaczyć różnicę czasu propagacji dla danej ilości danych należy porównać wartości na osi X przy tej samej wartości Y na obu liniach wykresu. Test był przeprowadzony dla różnego natężenia strumienia danych. Pomiędzy kolejnymi requestami wątek generatora czekał odpowiednio 1000, 500 lub 100 ms.      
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