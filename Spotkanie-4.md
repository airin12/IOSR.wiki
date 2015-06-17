- [deprecated] propozycja użycia [spark-jobserver](https://github.com/spark-jobserver/spark-jobserver) w celu uzyskania RESTful interface for apache spark dla grafany  
- propozycja stworzenia własnego serwera przekazującego zapytania do sparka
- sprawdzenie możliwości dodania interfejsu dla Sparka w OpenTSDB
  
Na tym spotkaniu poruszane były głównie kwestie związane z komunikacją pomiędzy Garafną i Sparkiem. Początkowo zespół chciał użyć gotowego narzędzia do uploadowania jobów sparka poprzez REST service, ale okazała się ona niemożliwa. Ostatecznie zespół ustalił, że prawdopodobnie najlepszym rozwiązaniem będzie stworzenie własnego REST Service'u i w ten sposób submitowanie jobów do Sparka. REST Service odpowiadał by za odpowiednie przygotowanie wiadomości zwrotnej.