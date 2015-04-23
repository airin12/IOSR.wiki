# Funkcjonalności udostępniane przez system

## 1. Możliwość wyświetlania wykresów przy pomocy narzędzia Grafana

Użytkownik będzie mógł uruchomić narzędzie Grafana poprzez przeglądarkę internetową. Webowy interfejs zostanie rozszerzony o możliwość utworzenia Data Source dla Apache Sparka. W menu tworzenia nowego grafu użytkownik będzie mógł wybrać utworzony wcześniej Data Source, a następnie zdefiniować parametry zapytania, na podstawie których zostanie utworzony wykres.

Aplikacja będzie wymagała podania parametrów specyficznych dla OpenTSDB (w celu odpowiedniego pobrania danych). 
Dodatkowo użytkownik będzie mógł podać zapytanie w języku SparkSQL na pobranych danych w celu modyfikacji zbioru wynikowego. Aplikacja będzie udostępniać pełną funkcjonalność języka SparkSQL.

## 2. Możliwość uruchomienia programu, który będzie generował dane typu time series i zapisywał je w bazie danych.

Użytkownik będzie miał możliwość uruchomienia osobnego programu do generowania danych testowych. Program będzie miał możliwość zdefiniowania następujących parametrów:
- metryka dla OpenTSDB
- odstęp pomiędzy wysyłaniem do bazy kolejnych próbek danych
- tagi
- zakres generowanych danych
- adres serwera OpenTSDB

## 3. Możliwość uruchomienia  programu, który wczyta dane z pliku a następnie zapisze je w bazie danych.