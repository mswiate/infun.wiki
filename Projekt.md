# Ant Smasher

## Źródło
https://github.com/Kaelinator/AGAD/tree/master/Ant%20Smasher

## Licencja
GPLv3.0- możliwość zmiany na MIT.

## Zmiana trudność gry z wiekiem gracza

v- prędkość mrówek i os.

Ustalono 6 progów przedziałów z następującym pływem na prędkość owadów:
* poniżej 5 lat: v := 0.5 * v 
* od 5 do 11 lat: v := 0.75 * v
* od 11 do 16 lat: v := v
* od 16 do 35 lat: v := 1.3 * v
* od 35 do 65 lat: v := v
* powyżej 65 lat: v := 0.75 * v

## Obliczanie wyniku

Wynik obliczany jest w 3 przypadkach: 
* mrówka doszła do końca planszy
* zmiażdzono osę
* zmiażdzono dwudziestą mrówkę

A - liczba aktualnie zmiażdzonych mrówek
Wynik := A / 20

## Planowane zmiany  scenariuszu

* Dodanie maksymalnej liczby mrówek do zmiażdzenia
* przystosowanie gry na ekrany mobilne

## Planowane zmiany  grafice

* Dodania grafik dla mrówek i os
* zmiana koloru planszy na biały
* dodanie belek sygnalizujących początek i koniec planszy

## Instrukcja
Zmiażdż 20 mrówek; omijaj osy; nie omijaj mrówek.

# Snake

Zmiana w grafice- zmiana koloru planszy na biały.

Zmiany scenariuszu- dodanie złego jedzenia.

Zmiany  mechanice-  usunięcie strzałek

Nowy algorytm oblicznia wieku gracza:
* mniejszy wpływ wieku gracza na szybkość węża
* mniejsza długość węża potrzebna do wygrania dla młodszych graczy- pozoli to na spędzenie takej samej ilośći czasu na grze dla starszych i młodszych graczy