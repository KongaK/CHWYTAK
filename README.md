# Chwytak robotyczny – projekt CAD/CAM

Kinga Siwoń | AGH | Systemy CAD/CAM

## 1. Opis zadania

Celem projektu było zaprojektowanie mechanicznego chwytaka dwuszczękowego do chwytania pionka. Jako napęd zastosowano serwomechanizm MG996R.

### Pionek i założenia dotyczące chwytu

![Uploading Zrzut ekranu 2026-12-24 o 16.47.47.png…]()


Przyjęto chwyt obustronny. Szczęki mają wyprofilowane końcówki z wycięciami w kształcie V, które umożliwiają podparcie chwytanego przedmiotu po obu stronach.

<!-- Uzupełnić zdjęcie pionka, jego rzeczywiste wymiary i założenia dotyczące chwytu. -->

### Schemat kinematyczny

Wybrano mechanizm korbowo-suwakowy połączony z dwiema szczękami za pomocą cięgien. Obrót orczyka serwomechanizmu powoduje przesunięcie suwaka w prowadnicy. Suwak poprzez cięgna wprawia szczęki w ruch obrotowy.

`Serwo → orczyk → korbowód → suwak → cięgna → szczęki`

## 2. Chwytak

### Obliczenia analityczne i założenia projektowe

Zastosowano serwomechanizm MG996R. Według [danych producenta](https://towerpro.com.tw/product/mg996R/) moment blokujący przy napięciu 6 V wynosi 11 kgf·cm, czyli około 1,079 N·m. Oszacowanie siły działającej na szczękę przedstawiono w punkcie 3.2.

Mechanizm zaprojektowano z uwzględnieniem wykonania części w technologii druku 3D i montażu za pomocą śrub, nakrętek i elementów dystansowych.

### Model CAD

Model złożeniowy wykonano w Autodesk Fusion. W jego skład wchodzą m.in.:

- suwak napędowy i prowadnica,
- korbowód,
- szczęka górna i dolna,
- cięgno górne i dolne,
- wsporniki osi szczęk,
- mocowanie prowadnicy do serwa,
- serwomechanizm i orczyk,
- elementy złączne.

<!-- Podłączyć końcowy plik Fusion, STEP, zdjęcie złożenia i rysunek z BOM po wgraniu plików. -->

## 3. Analiza

### 3.1. Analiza ruchu

W modelu zastosowano połączenia obrotowe w przegubach mechanizmu oraz połączenie przesuwne pomiędzy suwakiem a prowadnicą. Połączenia nieruchomych elementów wykonano jako sztywne.

<!-- Dodać zrzuty kluczowych pozycji chwytaka (otwarty, pośredni, zamknięty na pionku) z końcowego modelu. -->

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

<!-- Podłączyć raporty PDF i zrzuty wyników z Fusion po wgraniu plików. -->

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
