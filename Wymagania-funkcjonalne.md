# Funkcjonalności udostępniane przez system

## 1. Możliwość stworzenia DataSource dla Apache Spark w narzędziu Grafana.

Użytkownik będzie mógł uruchomić narzędzie Grafana poprzez przeglądarkę internetową. Webowy interfejs zostanie rozszerzony o możliwość utworzenia Data Source dla Apache Sparka. Użytkownik będzie mógł podać adres REST service'u, z którego będą pobierane dane.

## 2. Możliwość wyświetlania wykresów przy pomocy narzędzia Grafana

W menu tworzenia nowego grafu użytkownik będzie mógł wybrać utworzony wcześniej Data Source, a następnie zdefiniować parametry zapytania, na podstawie których zostanie utworzony wykres.

Aplikacja będzie wymagała podania parametrów specyficznych dla OpenTSDB (w celu odpowiedniego pobrania danych).  

Parametry wymagane:
- metryka
- agregator
- data (będą pobierane dane o dacie późniejszej niż podana)

Dane agregowane będą z użyciem Sparka. Dostępne agregatory to:
- min
- max
- sum
- dev
- avg
 
Dodatkowo użytkownik będzie mógł podać zapytanie w języku SparkSQL na pobranych danych w celu modyfikacji zbioru wynikowego. Aplikacja będzie udostępniać pełną funkcjonalność języka SparkSQL.

## 3. Możliwość uruchomienia programu, który będzie generował dane typu time series i zapisywał je w bazie danych.

Użytkownik będzie miał możliwość uruchomienia osobnego programu do generowania danych testowych.   
Program będzie miał możliwość zdefiniowania następujących parametrów:
- metryka dla OpenTSDB
- odstęp pomiędzy wysyłaniem do bazy kolejnych próbek danych
- ilość wysyłanych próbek
- tagi
- zakres generowanych danych
- adres serwera OpenTSDB

## 4. Możliwość uruchomienia  programu, który wczyta dane z pliku a następnie zapisze je w bazie danych.

Użytkownik będzie miał możliwość uruchomienia osobnego programu do pobierania danych z dysku oraz wysyłania ich do bazy danych. Użytkownik będzie musiał zdefiniować format pliku wejściowego: m.in. separator kolumn, numer kolumny, w której znajduje się pożądana wartość, numer kolumny, w której znajduje się odpowiedni tag.

Część danych będzie mogła być wczytana z pliku lub podana bezpośrednio jako argument programu.

Dane, które muszą być wczytane z pliku:
- wartość

Dane, które mogą być zdefiniowane w pliku lub podane jako argument wywołania:
- timestamp dla danej wartości (program może go ustawiać na moment wysłania próbki danych do serwera)
- tagi (jeśli będą zdefiniowane jako argument, będą one takie same dla wszystkich próbek)

Dane, które muszą być podane jako argument wywołania:
- metryka
- adres serwera