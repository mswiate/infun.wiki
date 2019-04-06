# Wstęp
Celem projektu jest dodanie nowej gry do istniejącego projektu infun, oraz poprawa jednej istniejącej już gry. Infun jest systemem umożliwiającym rywalizację pomiędzy osobami poprzez jednoosobowe gry przeglądarkowe. Nową grą będzie gra w stylu Ant Smasher (z ograniczoną szatą graficzną). Istniejącą grą będzie Snake.

# Opis użytkownika i współpracujących systemów

Użytkownikiem jest gracz który zdobywa punkty. Ważną cechą gracza jest jego wiek (poziom gier jest od niego uzależniony). Projekt będzie częścią systemu infun, który przesyła gry do graczy i prowadzi ranking.

# Ant Smasher
Gry w stylu Ant Smasher polegają na zgniataniu owadów poruszających się z góry ekranu na dół. Zazwyczaj występują dwa rodzaje owadów- mrówki, które należy zgniatać, oraz osy, których zgniecenie powoduje utratę życia (w konsekwencji koniec gry). Gra zazwyczaj kończy się po osiągnięciu progu zgniecionych mrówek (wygrana), po nie zgnieceniu określonej liczby mrówek (przegrana), lub po zgnieceniu określonej liczby os (przgrana).

## Wymagania funkcjonalne
1. Mrówki i osy przesuwają się zygzakiem z góry ekranu na dół.
2. Mrówki są reprezentowane jako zielone koła.
3. Osy są reprezentowane jako czerwone koła.
4. Prędkość owadów jest uzależniona od wieku gracza.
5. zgniecenie osy powoduje koniec gry.
6. pominięcie mrówki powoduje koniec gry.
7. Wygrana następuje po zgnieceniu 10 mrówek.
8. użytkownik kończy grę z punktacją, która stanowi liczbę zgnieconych mrówek.
9. Wynik gry ma być zwrócony do serwera i być znormalizowany (z przedziału : [0, 1])
## Wymagania niefunkcjonalne
1. Białe tło.
2. krótka instrukcja na górze strony.
3. brak zależności w internecie.
4. gra powinna być przystosowana do ekranów mobilnych.
5. responsywność

# Snake
Naszym celem jest wykonanie następujących poprawek w grze snake:
1. zmiana koloru planszy na biały.
2. dodanie złego jedzenie, które powoduje śmierć węża.
3. zmiana lub poprawa algorytmu trudności od wieku- przy niskim wieku gracza gra traci wszelką grywalność z powodu  małej prędkości węża 
4. usunięcie strzałek- dodanie swipe'a dla szystkich przeglądarek

# Alternatywne gry
* duckhunt
* flappy bird
* pacman
