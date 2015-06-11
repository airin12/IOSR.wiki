# Raport z pokrycia testami jednostkowymi
## Grafana Rest Service
Dla modułu Grafana Rest Service znajdującego się na branchu grafana-rest-service udało się osiągnąć pokrycie testami jednostkowymi na poziomie:
* 70 procent linii kodu
* 71 procent metod

Pokrycie testami jednostkowymi w rozbiciu na poszczególne pakiety prezentuje się następująco:
* pl.edu.agh.model - 70% linii / 50% metod
* pl.edu.agh.spark - 64% linii / 54% metod
* pl.edu.agh.rest - 72% linii / 75% metod
* pl.edu.agh.util - 83% linii / 100% metod

Najwyższe pokrycie testami jednostkowymi udało się uzyskać dla kluczowych z punktu widzenia projektu pakietów pl.edu.agh.rest i pl.edu.agh.util. Zawierają one klasy takie jak konwertery pomiędzy różnymi formatami danych jak i interfejs webowy udostępniany do Grafany. Pokrycie w przypadku tych pakietów wynosi odpowiednio 72% i 83%. Klasy zawarte w tych pakietach są klasami, na których kształt mieliśmy największy wpływ (byliśmy w znacznie mniejszym stopniu ograniczeni przez interfejs klas zewnętrznych niż w klasach pakietu pl.edu.agh.spark). Poświadcza to o fakcie, że klasy pisane przez nas samych są napisane w na tyle elastyczny sposób, że łatwo można mockować zależności (loose coupling).
Stosunkowo niskie pokrycie testami w pakiecie pl.edu.agh.spark wynika z trudności w mockowaniu klas OpenTSDB i Apache Sparka, z których korzystaliśmy w naszym projekcie. Bardzo często były to niskopoziomowe klasy tych frameworków, często klasy finalne i wiele metod statycznych (w obu przypadkach problemy z mockowaniem zależności dla testów jednostkowych). Warto jednak podkreślić, że logika klas z pakietu pl.edu.agh.spark jest stosunkowa prosta w stosunku do innych pakietów - najczęściej jest to oddelegowanie pewnych zadań do wykonania do frameworków. Ich poprawność łatwo zweryfikować poprzez testy manualne.

Wartości pokrycia testami jednostkowymi zostaływ wygenerowane za pomocą IntelliJa ("Run all tests with coverage" z menu kontekstowego struktury projektu). Poniżej screen:

![](http://oi61.tinypic.com/21mdf2u.jpg)

## Generator
Dla modułu Generator znajdującego się na branchu generator udało się osiągnąć pokrycie testami jednostkowymi na poziomie:
* 55 procent linii kodu
* 65 procent metod

Pokrycie testami jednostkowymi w rozbiciu na poszczególne pakiety prezentuje się następująco:
* pl.edu.agh.iosr.config - 96% linii / 96% metod
* pl.edu.agh.iosr.data - 35% linii / 34% metod
* pl.edu.agh.iosr.generator - 100% linii / 30% metod
* pl.edu.agh.iosr.http - 85% linii / 56% metod
* pl.edu.agh.iosr.worker - 56% linii / 39% metod

Wartości pokrycia testami jednostkowymi zostaływ wygenerowane za pomocą IntelliJa ("Run all tests with coverage" z menu kontekstowego struktury projektu). Poniżej screen:

![](http://oi62.tinypic.com/2le6om0.jpg)