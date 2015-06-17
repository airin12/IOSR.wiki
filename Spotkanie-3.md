- przygotowanie proxy na nginx do OpenTSDB (brak obsługi api/remote w starszej wersji OpenTSDB)  
- połączenie grafany z OpenTSDB
- odczyt danych i wyświetlenie za pomocą Grafany
- analizy możliwości integracji Apache Spark z OpenTSDB oraz Grafaną  

Podczas tego spotkania zespołowi udało się zinegrować OpenTSDB z Grafaną co było krokiem w kierunku zrozumienia jak będzie wyglądała komunikacja w całym systemie (razem z Apache Sparkiem). Przy pomocy Grafany udało się wyświetlić prosty wykres dla jednej metryki. Została również przeanalizowana możliwość odpowiedniego rozszerzenia Apache Sparka o możliwość pobierania danych z OpenTSDB. Zespół zastanawiał się nad różnymi możliwościami stworzenia RDD (m.in. rozszerzenie funkcjonalności Sparka lub odpowiednio spreparowany job).