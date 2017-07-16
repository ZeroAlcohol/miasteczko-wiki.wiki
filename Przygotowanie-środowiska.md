### Windows - MS Visual Studio 2015 (64bit)
1. Pobierz i zainstaluj Visual Studio 2015
2. Upewnij się, że masz zainstalowaną obsługę C++.
3. Pobierz sfml [https://www.sfml-dev.org/files/SFML-2.4.2-windows-vc14-64-bit.zip](https://www.sfml-dev.org/files/SFML-2.4.2-windows-vc14-64-bit.zip) i wypakuj do dowolnego folderu.
4. Otwórz VS2015, wybierz File -> New -> Project... -> Templates -> Visual C++ -> General -> Empty Project, wpisz dowolną nazwę projektu i zatwierdź
5. Skopiuj pliki naszego projektu (miasteczko) pobrane z repozytorium gita do utworzonego projektu VS2015 (domyślnie do C:\Users\Nazwa_użytkownika\Documents\Visual Studio 2015\Projects\Nazwa_projektu\Nazwa_projektu, nazwa projektu występuje dwukrotnie gdyż jest taka sama jak nazwa solucji, oczywiście nazwa solucji może być inna jeśli tak ustalimy przy tworzeniu projektu)   
5. Wróć do VS2015, dodaj wszystkie pliki z folderów src i include do projektu (Solution Explorer -> Nazwa_Projektu -> add -> Existing Item...)
6. Wciśnij Alt + enter, zobaczysz okienko konfiguracji projektu (jeśli się nie otworzy, musisz wyklikać)
7. Kliknij "Configuration Manager..." i usuń platformę x86, unikniesz pomyłek w dalszej części konfiguracji
8. Wróć do okna konfiguracji projektu
   * upewnij się że masz wybrane: Configurations: All configurations, Platform: x64
   * wybierz Configuration Properties -> C/C++ -> General -> Additional Include Directories -> edit
   * dodaj sfml (można wyklikać): lokalizacja_sfml\SFML-2.4.2\include
   * dodaj folder include naszego projektu (domyślnie C:\Users\Nazwa_użytkownika\Documents\Visual Studio 2015\Projects\Nazwa_projektu\Nazwa_projektu\include)
9. Przejdź do Configuration Properties -> Linker -> General -> Additional Library Directories -> edit
dodaj sfml (można wyklikać): lokalizacja_sfml\SFML-2.4.2\lib
10. Przejdź do Configuration Properties -> Linker -> Input -> Additional Dependencies -> edit
    * Dla konfiguracji Debug
      > sfml-graphics-d.lib   
        sfml-window-d.lib  
        sfml-system-d.lib  
        sfml-audio-d.lib
    * Dla konfiguracji Release
      > sfml-graphics.lib  
        sfml-window.lib  
        sfml-system.lib  
        sfml-audio.lib

11. Projekt powinien się już budować, wypróbuj dla konfiguracji Debug oraz Release
12. Aby uruchomić projekt musisz skopiować biblioteki dynamiczne do folderu zawierającego zbudowane pliki .exe.  
Biblioteki te znajdziesz w lokalizacja_sfml\SFML-2.4.2\bin.   
Wszystkie pliki z końcówką -d-2.dll skopiuj do folderu, powstałego z kompilacji w trybie debug (domyślnie C:\Users\Nazwa_użytkownika\Documents\Visual Studio 2015\Projects\Nazwa_projektu\x64\Debug)   
Analogicznie dla konfiguracji Release, tyle że kopiujemy biblioteki bez końcówki -d-2.
13. Spróbuj uruchomić skompilowane pliki .exe, możliwe, że wyświetli się komunikat o brakującej bibliotece, w takim przypadku należy ją dodać

### Znane problemy

1. Gdy uruchamiam plik wynikowy .exe wszystko działa poprawnie, ale gdy korzystam z debugera aplikacja zawiesza się.     
   
   Możliwym powodem jest niepoprawne ustawienie pola "Working Directory" w ustawieniach projektu i aplikacja nie może załadować potrzebnych plików (np. jakaś tekstura). Przejdź do konfiguracji projektu, w Configuration Properties znajdź zakładkę Debugging i edytuj pole "Working Directory", podana ścieżka powinna być taka sama jak lokalizacja pliku .exe. U Mnie jest to $(ProjectDir)..\x64\Debug.
