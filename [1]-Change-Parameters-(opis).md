## Change Parameters

Pierwszym modułem jest edytor obrazów, umożliwiający zmianę różnych parametrów (Change Parameters). Całość zbudowana jest w oparciu o _Canvas_ z HTML5. Wielkość modułu to 800 linii kodu.

![](https://raw.githubusercontent.com/Patrycja20/ImageChanger/master/screens/changeParameters01.png)

Po lewej stronie widzimy wyszarzone kontrolki do modyfikacji parametrów obrazka. Po prawej jest przycisk umożliwiający załadowanie zdjęcia. Poniżej widzimy pusty _Canvas_, na który zdjęcie zostanie załadowane.

![](https://raw.githubusercontent.com/Patrycja20/ImageChanger/master/screens/changeParameters02.png)

Po załadowaniu zdjęcia, _Canvas_ zmienia swoje proporcje by się do niego dostosować, a wszystkie kontrolki stają się aktywne. Na górnym pasku strony pojawia się przycisk umożliwiający zapis zdjęcia po modyfikacjach do pliku `*.jpg`. Obok nazwy aktualnie wybranego pliku wyświetla się jego rozmiar. Rozmiar zdjęcia nie powinien przekraczać 5 Mpix, ponieważ na dużych obrazkach operacje (obliczenia) wykonują się dłużej. Podczas próby załadowania dużego obrazka, wyświetla się ostrzeżenie o wolniejszym działaniu skryptu.

![](https://raw.githubusercontent.com/Patrycja20/ImageChanger/master/screens/changeParameters03.png)

Kontrolki zostały podzielone na 3 sekcje - pierwsza z nich zawiera checkboxy -> `r` , `g` i `b`, które domyślnie są zaznaczone.
Odznaczenie checkboxa powoduje usunięcie wybranej warstwy koloru ze zdjęcia, w powyższym screenie została usunięta warstwa `b`.

![](https://raw.githubusercontent.com/Patrycja20/ImageChanger/master/screens/changeParameters04.png)

Druga sekcja zawiera inputy typu 'range' określające zakres zmian parametrów zdjęcia:

- **`Brightness`** - umożliwia zmianę jasności.
- **`Contrast`** - podbija albo obniża kontrast.
- **`Saturation`** - zmiana nasycenia barw.
- **`Vignetting`** - tworzy efekt winiety.
- **`Number Of Shades`** - ilość odcieni szarości, które zostaną użyte na zdjęciu.

![](https://raw.githubusercontent.com/Patrycja20/ImageChanger/master/screens/changeParameters05.png)

Ostatnia sekcja to dwa checkboxy, których zaznaczenie:
- **`Black And White`** - zamienia obrazek na czarno-biały.
- **`Inverted Colors`** - dokonuje odwrócenia kolorów na zdjęciu.

Przycisk `Reset` umożliwia przywrócenie wszystkich wartości do stanu domyślnego. Mamy też możliwość resetowania pojedynczych kontrolek. Możemy to robić przez dwuklik na nazwę kontrolki.

### Technikalia

Po wczytaniu obrazek ładowany jest na _Canvas_. W miedzy czasie odczytywana jest szerokość i wysokość. Następnie skrypt oczekuje na działania użytkownika.

Gdy użytkownik zmieni jakąkolwiek kontrolkę, jest wysyłana akcja zmieniająca odpowiedni wycinek stanu aplikacji. Komponent z _canvasem_ nasłuchuje na jakąkolwiek zmianę, i reaguje dopiero wtedy, gdy użytkownik puści przycisk myszy. Wtedy są nakładane wszystkie zmiany. Dzieje się to w pętli, która iteruje po wszystkich pikselach obrazka. Tablica z pikselami ma postać `[r, g, b, alfa, r, g, b, alfa, r, g, b, alfa, ...]`. Dlatego indeks co iterację skacze w górę o cztery wartości. Pętla ta, oraz wszystkie obliczenia na pikselach są wykonywane w pliku `src/components/ChangeParameters/cpModifiers.js`. W pętli na każdy piksel są nakładane wszystkie efekty. Po każdej zmianie parametru przez użytkownika zmiany są nakładane na wejściowy obrazek od nowa. Skrypt też sprawdza, by żadna wartość składowej RGB nie wyszła poza zakres [0, 255]. Poszczególne efekty są robione następująco:

- `Brightness`- do każdej składowej RGB jest dodawana (bądź odejmowana) wartość z kontrolki.
- `Contrast` - wyliczany jest _współczynnik_, o który poźniej jest zmianiana każda składowa (`value` - wartość z kontrolki):

```javascript
  factor = (259 * (value + 255)) / (255 * (259 - value));
  r = factor * (r - 128) + 128;
  g = factor * (g - 128) + 128;
  b = factor * (b - 128) + 128;
````

- `Saturation` - wyliczany jest _współczynnik_, który jest odpowiednio dodawany i odejmowany od składowej (przemnożywszy wcześniej przez `value`, czyli wartość z kontrolki):

```javascript
  const Pr = 0.299;
  const Pg = 0.587;
  const Pb = 0.114;
  const P = Math.sqrt((r) * (r) * Pr + (g) * (g) * Pg + (b) * (b) * Pb);
  r = P + (r - P) * value;
  g = P + (g - P) * value;
  b = P + (b - P) * value;
``` 

- `Vignetting` - Winieta jest dodawana poprzez narysowanie dwóch kół. Środek pierwszego znajduje się w środku załadowanego obrazka, rozciągającego się do wierzchołków. Pierwsze koło ma czarny kolor z `alfa = 80%`. Drugie koło rozpościera się do wartości z filtra, odpowiednio przemnożonej przez współczynnik. Drugie koło jest w całości przeźroczyste.

- `Number Of Shades` - 8-bitowy zakres jest dzielony przez wartość z kontrolki. Następnie obliczana jest średnia ze składowych pikseli RGB. Później kolor każdej składowej jest wyliczany ze wzoru `(averageValue / conversionFactor) + 0.5) * conversionFactor`.

```javascript
  conversionFactor = 255 / value;
  averageValue = (r + g + b) / 3;
  r = g = b = parseInt((averageValue / conversionFactor) + 0.5) * conversionFactor;
```

- `Black and White` - Składowe są wymnażana przez odpowiednie współczniki: `r = g = b = (r * 0.2126 + g * 0.7152 + b * 0.0722);`

- `Inverted Color` - Każda składowa RGB jest odejmowana od `255`.

- `R`, `G`, `B` - Gdy `checkbox` jest odznaczony, do wartości danej składowej jest przypisywane `0`.

Po wszystkich przekształceniach z tablica pikseli jest rysowana na _canvasie_ jako obraz. Działanie skryptu zostaje zakończone i oczekuje on znowu na działania użytkownika

