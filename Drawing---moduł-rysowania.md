## Drawing
Ostatnim modułem w aplikacji jest moduł rysowania (drawing). Całość zbudowana jest w oparciu o _Canvas_ z HTML5, który znajduje się w centralnej części okna. Wielkość całego modułu to 650 linii kodu.

![](https://raw.githubusercontent.com/Patrycja20/ImageChanger/master/screens/drawing01.png)

Na samej górze okna znajdziemy pasek z narzędziami:

![](https://raw.githubusercontent.com/Patrycja20/ImageChanger/master/screens/drawing02.png)

1. Kontrolka do wyboru grubości linii. Po prawej wyświetla się aktualnie wybrana wartość
2. Wybór koloru.
3. Przełącznik trybu rysowania kształtów. Aktualnie będziemy rysować tylko kontury kształtów. Po zmianie trybu, kształty będą wypełniane kolorem.
4. Pierwszy z trybów rysowania - mazak.
5. Tryby rysowania kształtów: linia
6. Prostokąt
7. Okrąg
8. Trójkąt prostokątny
9. Przycisk umożliwiający zapisanie obrazka jako plik _*.jpg_.

Rysowanie odbywa się w sposób intuicyjny. Wybieramy grubość linii, kolor oraz narzędzie. Następnie, trzymając wciśnięty LPM, przesuwamy kursorem myszy po płótnie (canvasie).

![](https://raw.githubusercontent.com/Patrycja20/ImageChanger/master/screens/drawing03.png)


### Technikalia
Moduł ten, tak jak i pozostałe w aplikacji, został oparty o komponenty Reacta. Znajdziemy go w folderze `src/components/Drawing`. 

Głównym plikiem jest komponent `Drawing`. Nie robi on w zasadzie nic ciekawego. Definiuje szkielet modułu i wyświetla dwa pozostałe komponenty: `DrawingButtons` oraz `DrawingCanvas`.

Przyciski przybornika znajdują się w komponencie `DrawingButtons`. Informacje o wybranych parametrach są zapisywane w _state_ aplikacji (via _Redux_). Domyślny stan znajdziemy w pliku `src/store.js`, a wygląda on tak:

```javascript
drawing: {
  drawMode: DRAW,
  paintSize: 10,
  color: '#6edb31',
  canvasRef: null,
  isFill: false,
},
```
Wyjaśnienia mogą wymagać dwa ostatnie rekordy. `canvasRef` przetrzymuje referencję (odwołanie) do _canvasa_. Natomiast flaga `isFill` jest ustawiana w zależności od przycisku _nr 3_ (patrz obrazek nr 2). Sama referencja do _canvasa_ jest ustawiana w komponencie `DrawingCanvas`, dzięki czemu mamy dostęp do niego z każdego miejsca w module. Wykorzystuje to przycisk _Save as *.jpg_, który odwołuje się do _canvasa_ i przetwarza go na obraz JPG. Korzysta on z metody `canvasDownloadPopup()` z pliku `drawingHelpers.js`. To właśnie ta metoda zamienia _canvas_ na obrazek JPG i wyświetla okno pobierania pliku.

Ostatnim komponentem (i najważniejszym) jest `DrawingCanvas`. To on wyświetla _canvas_ i przetwarza akcje myszki na odpowiednie kształty. Podczas montowania komponentu obliczane i ustawiane są marginesy (_paddings_), canvas jest wypełniany białym kolorem, ustawiane są domyślne wartości malowania (kolor, grubość kreski), oraz ustawiana jest referencja do canvasa w modelu. Informacje o kolorze, grubości i narzędziu są ustawiane za każdym razem, gdy zmieni się model.


_Reduxowe_ akcje znajdziemy w pliku `src/actions/index.js`. Stałe oraz `reducer` obsługujący te akcje znajdziemy w pliku `src/reducers/drawingReducer.js`

Każdy komponent posiada własne style css. Znajdują się one w plikach nazwanych tak samo, jak komponent do którego one należą (rzecz jasna, są z rozszerzeniem `*.css`).





