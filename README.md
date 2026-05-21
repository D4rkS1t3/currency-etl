# Currency ETL

Skrypt realizuje automatyczny proces ETL (Extract, Transform, Load) pobierający na żywo aktualne oraz archiwalne kursy walut z oficjalnego API Narodowego Banku Pospolitego (NBP) w formacie JSON. Program wykorzystuje bibliotekę Pandas do spłaszczania struktur obiektowych, filtrowania kluczowych walut (USD, EUR, GBP) oraz obliczania dobowej zmiany procentowej wartości kursów, zapisując finalny raport do pliku CSV.

## Podgląd działania programu w Google Colab

![Wynik działania programu](1.png)
