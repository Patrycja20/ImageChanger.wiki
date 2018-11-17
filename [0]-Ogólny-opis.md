# Image Changer (Ogólny opis)


![](https://raw.githubusercontent.com/Patrycja20/ImageChanger/master/screens/mainPage01.png)

**Image Changer** to program graficzny, służący do edycji istniejących obrazów i tworzenia nowych. Składają się na niego 3 moduły oparte o React, Redux i Canvas:
- **Change Parameters** służy do szybkiej modyfikacji parametrów wybranego przez nas zdjęcia.
- **Filters** tworzy galerię z wybranego przez nas zdjęcia z nałożonymi gotowymi filtrami.
- **Drawing** umożliwia tworzenie swoich własnych grafik przy użyciu udostępnionego przybornika.
Szczegółowy opis działania każdego z modułów znajduje się niżej.

## Instalacja i uruchomienie

Do instalacji i uruchomienia aplikacji potrzebujemy _Node.js_ z _npm_ i _yarn_.

1. Aby zainstalować globalnie yarna wystarczy użyć komendy `npm install -g yarn`.
2. Jeśli mamy już zainstalowanego yarna to klonujemy projekt (`git clone ...`).
3. Za pomocą polecenia `yarn install` instalujemy zależności.
4. Po wszystkim przez komendę `yarn start` uruchamiamy projekt Image Changer.

Do testowania modułów Change Parameters i Filters polecamy używać zdjęć z katalogu `preview_images`.