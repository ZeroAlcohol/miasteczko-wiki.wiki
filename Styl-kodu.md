### Nazewnictwo
* p_ - przed nazwami parametrów funkcji 
* m_ - przed memberami klas 
* l_ - przed zmiennymi lokalnymi 
* consty - SCREAMING_SNAKE_CASE
* nazwy funkcji - camelCase
* nazwy klas i innych własnych typów - PascalCase
* I - przed interfejsem
* nazwy plików - według przykładu: game-loader.class.hpp, app-state.enum.hpp, igame-object.interface.hpp

### Formatowanie
* bloki kodu umieszczamy w klamrach, nawet gdy jest to tylko jedna linijka, jak w przykładzie poniżej:  
   ````
   if(warunek)
   {
       ...
   }
   ````
* linijka przerwy między funkcjami
* każda linijka kodu powinna być w całości widoczna na ekranie (bez przewijania), tym krótsza tym lepiej 

### Styl i dobre praktyki
* korzystaj z nowych funkcji języka C++ (patrz artykuł w bazie wiedzy)
* Jeśli funkcja zwraca jakąś wartość, powinna ją zwracać tylko w jednym miejscu - na końcu funkcji. Wyjątkiem jest wstępne sprawdzenie czy przesłane argumenty są poprawne.
* Nie wymyślaj koła na nowo, korzystaj z funkcji dostępnych w bibliotece standardowej i znalezionych w sieci.
* DRY (Don't Repeat Yourself)
* KISS (Keep It Simple, Stupid)
* SOLID S - SPR (Single responsibility principle), O - OCP (Open/closed principle), L - LSP (Liskov substitution principle), I - ISP (Interface segregation principle), D - DIP (Dependency inversion principle)
* TDD (Test-driven development)

Ogólne porady:
[google style guide](https://google.github.io/styleguide/cppguide.html)

Być może w przyszłości skorzystamy z cpplint.py