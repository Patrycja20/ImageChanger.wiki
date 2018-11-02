## Drawing
Ostatnim modułem w aplikacji jest moduł rysowania (drawing). Całość zbudowana jest w oparciu o _Canvas_ z HTML5, który znajduje się w centralnej części okna. Wielkość całego modułu to 650 linii kodu.

[ obrazek 01]

Na samej górze okna znajdziemy pasek z narzędziami:

[obrazek 02]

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

[ obrazek 03 ]


### Technikalia
Moduł ten, tak jak i pozostałe w aplikacji, został oparty o komponenty Reacta. Znajdziemy go w folderze `src/components/Drawing`. 

Głównym plikiem jest komponent `Drawing`. Nie robi on w zasadzie nic ciekawego. Definiuje szkielet modułu i wyświetla dwa pozostałe komponenty: `DrawingButtons` oraz `DrawingCanvas`.

Przyciski przybornika znajdują się w komponencie `DrawingButtons`. 

Każdy komponent posiada własne style css. Znajdują się one w plikach nazwanych tak samo, jak komponent do którego one należą (rzecz jasna, są z rozszerzeniem `*.css`).





