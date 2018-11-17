# Image Changer (Ogólny opis)


![](https://raw.githubusercontent.com/Patrycja20/ImageChanger/master/screens/mainPage01.png)

**Image Changer** to program graficzny, służący do edycji istniejących obrazów i tworzenia nowych. Składa się z trzech modułów opartych o _React_, _Redux_ i _HTML5 Canvas_:

- **Change Parameters** służy do szybkiej modyfikacji parametrów wybranego przez nas zdjęcia.
- **Filters** nakłada gotowe filtry na wybrane przez nas zdjęcie i tworzy z nich galerię.
- **Drawing** umożliwia tworzenie swoich własnych grafik przy użyciu udostępnionego przybornika.

Szczegółowy opis działania każdego z modułów znajduje się niżej.

## Instalacja i uruchomienie

Ostatnią wersję aplikacji możemy uruchomić pobierając najnowsze wydanie (_release_). Wypakowujemy archiwum i uruchamiamy w przeglądarce plik `index.html`.

**Wymagania** - przeglądarka Firefox 63 (lub nowsza), Chrome 69 (lub nowszy). Na innych przeglądarkach program nie był testowany, więc nie jest gwarantowane jego stabilne działanie.


Do instalacji i uruchomienia aplikacji z kodu źródłowego potrzebujemy _Node.js_ z _npm_ i _yarn_.

1. Aby zainstalować globalnie yarna wystarczy użyć komendy `npm install -g yarn`.
2. Jeśli mamy już zainstalowanego yarna to klonujemy projekt (`git clone ...`).
3. Za pomocą polecenia `yarn install` instalujemy zależności.
4. Po wszystkim przez komendę `yarn start` uruchamiamy projekt Image Changer.
5. Serwer odpala się na `localhost:3000`.

Do testowania modułów Change Parameters i Filters polecamy używać zdjęć z katalogu `/preview_images/`.