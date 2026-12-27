# Chwytak robotyczny – projekt CAD/CAM

Kinga Siwoń | AGH | Systemy CAD/CAM

## 1. Opis zadania

Celem projektu było zaprojektowanie mechanicznego chwytaka dwuszczękowego do chwytania pionka. Jako napęd zastosowano serwomechanizm MG996R.

### Pionek i założenia dotyczące chwytu

<img src="PIONEK.png" width="300">


Przyjęto chwyt obustronny. Szczęki mają wyprofilowane końcówki z wycięciami w kształcie V, które umożliwiają podparcie chwytanego przedmiotu po obu stronach.

<!-- Uzupełnić zdjęcie pionka, jego rzeczywiste wymiary i założenia dotyczące chwytu. -->

### Schemat kinematyczny

Wybrano schemat kinematyczny nr 9 ze slajdu 10 prezentacji. Zapewnia on symetryczny ruch obu szczęk poprzez przesunięcie suwaka połączonego z nimi za pomocą cięgien.

## 2. Chwytak

### Obliczenia analityczne i założenia projektowe

Zastosowano serwomechanizm MG996R. Według [danych producenta](https://towerpro.com.tw/product/mg996R/) jego moment blokujący przy napięciu 6 V wynosi 11 kgf·cm, czyli 1078,73 N·mm.

Do oszacowania sił przyjęto przybliżone wymiary mechanizmu w położeniu odniesienia:

| Parametr | Wartość |
| --- | ---: |
| Promień roboczy orczyka r | 8 mm |
| Ramię cięgna względem osi szczęki a | 18 mm |
| Ramię siły chwytu b | 42 mm |

Graniczną siłę styczną na orczyku oszacowano ze wzoru:

$$F = \frac{M}{r} = \frac{1078{,}73}{8} \approx 134{,}84\ \mathrm{N}$$

Po uwzględnieniu geometrii cięgien i ramion szczęk oszacowano siłę chwytu jednej szczęki na około 38,53 N. Jest to wartość teoretyczna przy momencie blokującym serwa, a nie rzeczywista siła robocza. Szczegółowe obliczenia obciążenia przedstawiono w punkcie 3.2.

Założenia konstrukcyjne:
- symetryczne otwieranie i zamykanie obu szczęk,
- profil szczęk w kształcie V, dopasowany do chwytania pionka,
- prześwit 0,5 mm między cięgnami oraz między cięgnem a szczęką,
- prześwit 0,4 mm między szczękami a wspornikami,
- przygotowanie części do druku 3D z PLA i montażu za pomocą elementów złącznych.

Wymiary gabarytowe z rysunku złożeniowego: długość 143,69 mm, szerokość 59,2 mm, wysokość 61,8 mm.

<!-- Miejsce na zrzut z Fusion z wymiarami r, a i b: <img src="WYMIARY_CHWYTAKA.png" width="700"> -->

### Model CAD

Model złożeniowy wykonano w Autodesk Fusion. Główne elementy chwytaka:

- serwomechanizm z orczykiem,
- korbowód, suwak napędowy i prowadnica,
- szczęka górna i dolna,
- cięgno górne i dolne,
- wsporniki osi szczęk i mocowanie prowadnicy do serwa,
- śruby, nakrętki i elementy dystansowe.

<img src="MODEL_CAD.png" width="700">

*Rys. Model złożeniowy chwytaka.*

Pliki modelu CAD:
- [Model złożeniowy Autodesk Fusion (F3Z)](CHWYTAK%20MODEL%20F3Z.f3z)
- [Model złożeniowy STEP](CHWYTAK%20MODEL%20STEP.step)

### Rysunek złożeniowy

Rysunek złożeniowy przedstawia widoki chwytaka, wymiary gabarytowe, oznaczenia części oraz sposób ich montażu.

[Rysunek złożeniowy (PDF)](Chwytak_rysunek_zlozeniowy.pdf)

<!-- Opcjonalnie: <img src="RYSUNEK_ZLOZENIOWY.png" width="900"> -->

### BOM – wykaz części

Wykaz części (BOM) znajduje się po prawej stronie rysunku złożeniowego. Zawiera numery pozycji, ilości oraz nazwy elementów, zgodnie z oznaczeniami na rysunku.

[Wykaz części BOM (w rysunku złożeniowym PDF)](Chwytak_rysunek_zlozeniowy.pdf)

<!-- Opcjonalnie: <img src="BOM.png" width="700"> -->

## 3. Analiza

### 3.1. Analiza ruchu

W modelu zastosowano połączenia obrotowe w przegubach mechanizmu oraz połączenie przesuwne pomiędzy suwakiem a prowadnicą (`Suwak 17`). Połączenia nieruchomych elementów wykonano jako sztywne.

<img src="WIAZANIA%20.png" width="850">

*Rys. Wiązania mechanizmu w Autodesk Fusion.*

Ruchem chwytaka sterowano za pomocą połączenia obrotowego orczyka (`Obrót 20`). Sprawdzono dwa położenia dla kątów −50° i 15°, co odpowiada zakresowi obrotu 65° pomiędzy przedstawionymi położeniami.

**Położenie −50° – szczęki rozwarte**

<img src="POZYCJA%20-50%20STOPNI.png" width="850">

**Położenie 15° – szczęki zbliżone do siebie**

<img src="POZYCJA%2015%20STOPNI.png" width="850">

Na zrzutach widać, że obrót orczyka powoduje przesunięcie suwaka, a następnie symetryczny ruch obu szczęk za pośrednictwem cięgien. Przedstawione położenia dotyczą symulacji ruchu mechanizmu bez modelu pionka.

<!-- Opcjonalnie dodać zrzut chwytaka z pionkiem pomiędzy szczękami. -->

### 3.2. Analiza MES

Do analizy wybrano dolną szczękę (`06_szczeka_dolna`), ponieważ przenosi obciążenie od chwytanego przedmiotu oraz siły w przegubach. Obliczenia wykonano w module Symulacja programu Autodesk Fusion jako dwa badania naprężenia statycznego.

#### Oszacowanie obciążenia

Do uproszczonego oszacowania siły przyjęto:

| Parametr | Wartość |
| --- | ---: |
| Moment blokujący serwa przy 6 V | 1078,73 N·mm |
| Promień orczyka r | 8 mm |
| Ramię cięgna a | 18 mm |
| Ramię siły chwytu b | 42 mm |
| cos α / sin α | 0,6 / 0,8 |

Wartości geometryczne odpowiadają przybliżonemu położeniu odniesienia modelu STEP.

Siłę na suwaku oszacowano, przyjmując idealne przeniesienie siły z orczyka:

$$F_s \approx \frac{M}{r} = \frac{1078{,}73}{8} = 134{,}84\ \mathrm{N}$$

Dla symetrycznego układu cięgien:

$$F_c \approx \frac{F_s}{2\cos\alpha} = 112{,}37\ \mathrm{N}$$

Z równowagi momentów jednej szczęki:

$$F_{ch} \approx \frac{F_c\sin\alpha\cdot a}{b} = \frac{112{,}37\cdot0{,}8\cdot18}{42} \approx 38{,}53\ \mathrm{N}$$

Obliczenie jest szacunkiem referencyjnym przy momencie blokującym, bez uwzględnienia tarcia i zmian przełożenia w całym zakresie ruchu. Nie jest to zmierzona siła robocza.

Efektywne pole rzutu powierzchni chwytowych wynosi w przybliżeniu 40 mm² (dwie powierzchnie po 28,28 mm², nachylone pod kątem 45°). Ciśnienie obliczono ze wzoru:

$$p = \frac{F}{A_{ef}}$$

- Badanie 1: 38,53 N / 40 mm² ≈ **0,963 MPa** – przypadek referencyjny.
- Badanie 2: 10 N / 40 mm² = **0,250 MPa** – przykładowe niższe obciążenie.

Suma składowych reakcji osi Z w raporcie drugiego badania wynosi 13,333 − 23,333 = −10,000 N, co potwierdza wypadkowe obciążenie 10 N.

#### Warunki symulacji

| Parametr | Wartość |
| --- | ---: |
| Materiał | ABS |
| Moduł Younga | 2240 MPa |
| Współczynnik Poissona | 0,38 |
| Granica plastyczności | 20 MPa |
| Średni rozmiar elementu siatki | 1 mm |
| Liczba elementów | 11 057 |
| Liczba węzłów | 18 102 |

W dwóch otworach szczęki zastosowano wiązania typu Przypnij: zablokowano przemieszczenia promieniowe i osiowe, pozostawiając swobodę styczną. Na powierzchniach chwytowych zadano ciśnienie.

#### Wyniki

| Parametr | Badanie 1 | Badanie 2 |
| --- | ---: | ---: |
| Ciśnienie [MPa] | 0,963 | 0,250 |
| Maks. naprężenie von Misesa [MPa] | 33,195 | 8,618 |
| Maks. przemieszczenie [mm] | 1,885 | 0,489 |
| Min. współczynnik bezpieczeństwa | 0,603 | 2,321 |

W pierwszym badaniu naprężenie przekroczyło przyjętą granicę plastyczności ABS. W drugim badaniu naprężenie było niższe od tej granicy, a minimalny współczynnik bezpieczeństwa wyniósł 2,321. Zmniejszenie obciążenia spowodowało spadek naprężeń i przemieszczeń o około 74%.

Wyniki odnoszą się do modelu materiałowego ABS i przyjętych warunków brzegowych. Nie potwierdzają bezpośrednio wytrzymałości części wydrukowanej z PLA.

#### Raporty z analizy MES

- [Raport z badania 1 – obciążenie 0,963 MPa (PDF)](Raport%20z%20badania%201.pdf)
- [Raport z badania 2 – obciążenie 0,250 MPa (PDF)](Raport%20z%20badania%202.pdf)

## 4. CAM

### Przygotowanie do druku 3D

Części wyeksportowano z Autodesk Fusion do plików STL, a następnie rozmieszczono na jednej płycie w programie Bambu Studio. Do oszacowania zużycia materiału wykorzystano profil PLA; wariant ABS przygotowano porównawczo.

| Parametr | Wartość |
| --- | ---: |
| Drukarka | Bambu Lab P1S |
| Średnica dyszy | 0,4 mm |
| Wysokość warstwy | 0,20 mm |
| Liczba obrysów ściany | 4 |
| Wypełnienie | 100%, prostoliniowe |
| Brim | zewnętrzny, 5 mm |

| Wynik cięcia | PLA | ABS |
| --- | ---: | ---: |
| Masa filamentu z podporami | 31,00 g | 25,21 g |
| Długość filamentu | 10,39 m | 10,08 m |
| Szacowany czas druku z przygotowaniem | 1 h 3 min 28 s | 1 h 4 min 53 s |
| Koszt zużytego filamentu | 5,16 zł | 1,26 zł |

Dla wybranego PLA przyjęto cenę 49,90 zł za 300 g, zgodnie z kalkulacją kosztorysową. Koszt materiału obliczono jako 31/300 × 49,90 ≈ 5,16 zł. Czas i masa stanowią wyniki szacowania w slicerze, a nie pomiar rzeczywistego wydruku.

<!-- Dodać zrzuty z slicera oraz pliki STL i 3MF po wgraniu plików. -->

### Wycena zlecenia wydruku

<!-- Uzupełnić wycenę zewnętrznego wykonawcy. -->

## 5. Dokumentacja

### Rysunki złożeniowe i wykonawcze

<!-- Podłączyć PDF rysunku złożeniowego z BOM i PDF rysunków wykonawczych. -->

### Zestawienie kosztów

Orientacyjny koszt wykonania jednego chwytaka (PLA, zakładany zakup serwa i orczyka):

| Pozycja | Koszt |
| --- | ---: |
| Części kupowane bez zapasu | 43,61 zł |
| Zużyty filament | 5,16 zł |
| Energia | 0,13 zł |
| Eksploatacja drukarki | 3,17 zł |
| **Razem bez robocizny** | **52,07 zł** |
| Opcjonalna obsługa i montaż | 7,50 zł |
| **Razem z robocizną** | **59,57 zł** |

Koszty energii, eksploatacji i montażu przyjęto szacunkowo. Kalkulacja obejmuje części z listy zakupowej; nie uwzględnia niepotwierdzonych zamienników, dostawy i ewentualnych powtórek druku.

<!-- Podłączyć arkusz kosztorysu oraz ewentualną instrukcję montażu po wgraniu plików. -->

> Dokumentacja w trakcie uzupełniania – pliki źródłowe, przedstawienie ruchu, zdjęcie pionka i wycena zlecenia wydruku zostaną dodane po skompletowaniu.
