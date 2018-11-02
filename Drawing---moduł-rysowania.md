## Drawing
Ostatnim modułem w aplikacji jest moduł rysowania (drawing). Całość zbudowana jest w oparciu o _Canvas_ z HTML5, który znajduje się w centralnej części okna.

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


Linia się rysuje, gdy myszka została naciśnięta, a następnie przesunięta po canvasie. Każde przesunięcie jest od razu nakaładane jako króciutka linia.

Całość zajęło 650 linii kodu.

