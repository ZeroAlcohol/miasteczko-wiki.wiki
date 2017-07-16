Krótkie przypomnienie:  
### Zapis do repozytorium lokalnego
* git status - wyświetl aktualny stan repo, pliki na czerwono niedodane do indexu, na zielono dodane  
* git add nazwa pliku - dodaj plik do indexu (naciśnij tab aby automatycznie dokończyć wpisywanie nazwy pliku)  
* git commit -m "opis zmian" - dodanie plików w indexie do lokalnego repozytorium  

### Zapis do repozytorium zdalnego
* git stash - "schowaj" rzeczy które nie chcesz jeszcze commitować (czyli te na czerwono przy git status), jeśli git status nie wyświetla żadnych plików to nie musisz z tego korzystać  
* git pull -r - pobierz najnowszą wersję repozytorium, jeśli pojawią się konflikty, czytaj uważnie komunikaty gita i postępuj według wskazówek  
* git push - wyślij swoje zmiany do repozytorium zdalnego  
* git stash apply - jeśli wcześniej użyłeś git stash, przywraca odłożone wcześniej zmiany  

### Commmit message
* język angielski
* tryb rozkazujący
* pierwsza linijka najlepiej do 50 znaków, z dużej litery, bez kropki, poprzedzona numerem taska jeśli istnieje
* [więcej](https://github.com/erlang/otp/wiki/Writing-good-commit-messages)
