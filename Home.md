## Do zrobienia
* Komponent ChangeParameters
    * [ ] Przycisk Reset do resetowania sliderów, inputów, wszystkiego
    * [ ] Gdy wczytujemy nowy obrazek, trzeba zrobić reset suwków
    * [ ] Na dwukrotne kliknięcie nazwy efektu (np 'saturation'), ma się wrócić domyślna wartość (0, itp)
    * [ ] Optymalizacja -> 1 krok - pętla do danego efektu ma się wykonać tylko wtedy, gdy został on zmieniony. 2 krok -> jedna pętla na wszystkie efekty
    * [ ] Zablokowanie przycisków do momentu, gdy nie ma wczytanego obrazka (inputów, sliderów).




_________

_________

_________


Przesuwajka: https://codepen.io/ElJefe/pen/XJdpEP


# Font Awesome
Dodałem ikonki z font awesome. Instrukcja z korzystania: https://fontawesome.com/how-to-use/on-the-web/using-with/react

W skrócie: w komponencie, w którym chcemy uzywać ikonek importujemy takie rzeczy:

```javascript
import { library } from '@fortawesome/fontawesome-svg-core'
import { FontAwesomeIcon } from '@fortawesome/react-fontawesome'
import { faPencilAlt, faMinus, } from '@fortawesome/free-solid-svg-icons'
```

Następnie `faPencilAlt` oraz  `faMinus` to ikonki, jakie chcemy użyć. Poniżej importów (ale przed deklaracją komponentu) dodajemy te ikonki do biblioteki:

```javascript
library.add(faPencilAlt);
library.add(faMinus);
```

Teraz możemy użyć je w kodzie, w taki sposób: (metoda render)

```javascript
<FontAwesomeIcon icon="pencil-alt"/>
<FontAwesomeIcon icon="minus"/>
```

Listę dostępnych ikonek można znaleźć tutaj: https://fontawesome.com/icons?d=gallery&m=free