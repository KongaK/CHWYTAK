# Chwytak robotyczny – projekt CAD/CAM

Kinga Siwoń | AGH | Systemy CAD/CAM

## 1. Opis zadania

Celem projektu było zaprojektowanie mechanicznego chwytaka dwuszczękowego do chwytania pionka. Jako napęd zastosowano serwomechanizm MG996R.

### Pionek i założenia dotyczące chwytu

<img src="SCREENSHOTY/PIONEK.png" width="300">

Przyjęto chwyt obustronny. Szczęki mają wyprofilowane końcówki z wycięciami w kształcie V, które umożliwiają podparcie chwytanego przedmiotu po obu stronach.

### Schemat kinematyczny

Zrealizowany mechanizm jest zbliżony do schematu nr 8 ze slajdu 10 prezentacji. Oba cięgna łączą się z suwakiem we wspólnym przegubie, co umożliwia symetryczny ruch szczęk.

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

Przy uproszczonym przeniesieniu siły z orczyka na suwak oraz przyjęciu cos α = 0,6 i sin α = 0,8 dla kąta cięgna oszacowano siłę chwytu jednej szczęki:

$$F_{ch} = \frac{F}{2\cos\alpha}\cdot\frac{a\sin\alpha}{b} \approx 38{,}53\ \mathrm{N}$$

Jest to wartość teoretyczna przy momencie blokującym serwa, przyjęta do pierwszego badania MES.

Założenia konstrukcyjne:
- symetryczne otwieranie i zamykanie obu szczęk,
- profil szczęk w kształcie V, dopasowany do chwytania pionka,
- prześwit 0,5 mm między cięgnami oraz między cięgnem a szczęką,
- prześwit 0,4 mm między szczękami a wspornikami,
- przygotowanie części do druku 3D z PLA i montażu za pomocą elementów złącznych.

Wymiary gabarytowe z rysunku złożeniowego: długość 143,69 mm, szerokość 59,2 mm, wysokość 61,8 mm.

### Model CAD

Model złożeniowy wykonano w Autodesk Fusion. Główne elementy chwytaka:

- serwomechanizm z orczykiem,
- korbowód, suwak napędowy i prowadnica,
- szczęka górna i dolna,
- cięgno górne i dolne,
- wsporniki osi szczęk i mocowanie prowadnicy do serwa,
- śruby, nakrętki i elementy dystansowe.

<img src="SCREENSHOTY/MODEL_CAD.png" width="700">

*Rys. Model złożeniowy chwytaka.*

Pliki modelu CAD:
- [Model złożeniowy Autodesk Fusion (F3Z)](CHWYTAK%20MODEL%20F3Z.f3z)
- [Model złożeniowy STEP](CHWYTAK%20MODEL%20STEP.step)

### Rysunek złożeniowy i BOM

Rysunek złożeniowy zawiera widoki chwytaka, wymiary gabarytowe, oznaczenia elementów oraz wykaz części (BOM) z numerami pozycji i ilościami.

[Rysunek złożeniowy z BOM (PDF)](Chwytak_rysunek_zlozeniowy.pdf)

## 3. Analiza

### 3.1. Analiza ruchu

W modelu zastosowano połączenia obrotowe w przegubach mechanizmu oraz połączenie przesuwne pomiędzy suwakiem a prowadnicą (`Suwak 17`). Połączenia nieruchomych elementów wykonano jako sztywne.

<img src="SCREENSHOTY/WIAZANIA%20.png" width="850">

*Rys. Wiązania mechanizmu w Autodesk Fusion.*

Ruchem chwytaka sterowano za pomocą połączenia obrotowego orczyka (`Obrót 20`). Sprawdzono dwa położenia dla kątów −50° i 15°, co odpowiada zakresowi obrotu 65° pomiędzy przedstawionymi położeniami.

**Położenie −50° – szczęki rozwarte**

<img src="SCREENSHOTY/POZYCJA%20-50%20STOPNI.png" width="850">

**Położenie 15° – szczęki zbliżone do siebie**

<img src="SCREENSHOTY/POZYCJA%2015%20STOPNI.png" width="850">

Na zrzutach widać, że obrót orczyka powoduje przesunięcie suwaka, a następnie symetryczny ruch obu szczęk za pośrednictwem cięgien. Przedstawione położenia dotyczą symulacji ruchu mechanizmu bez modelu pionka.

### 3.2. Analiza MES

Analizę naprężeń statycznych przeprowadzono w Autodesk Fusion dla dolnej szczęki chwytaka, ponieważ przenosi ona obciążenia od chwytanego przedmiotu i cięgien.

#### Warunki symulacji

Przyjęto materiał ABS o granicy plastyczności 20 MPa oraz siatkę o średnim rozmiarze elementu 1 mm. W dwóch otworach szczęki zastosowano wiązania typu Przypnij, a na powierzchniach chwytowych zadano ciśnienie.

Porównano dwa przypadki obciążenia: teoretyczną siłę chwytu oszacowaną na podstawie momentu blokującego serwa (38,53 N) oraz mniejsze obciążenie 10 N. Przy założonym efektywnym polu powierzchni 40 mm² odpowiadają one ciśnieniom podanym w tabeli.

#### Wyniki

| Parametr | Badanie 1 | Badanie 2 |
| --- | ---: | ---: |
| Siła [N] | 38,53 | 10 |
| Ciśnienie [MPa] | 0,963 | 0,250 |
| Maks. naprężenie von Misesa [MPa] | 33,195 | 8,618 |
| Maks. przemieszczenie [mm] | 1,885 | 0,489 |
| Min. współczynnik bezpieczeństwa | 0,603 | 2,321 |

W pierwszym badaniu przekroczono granicę plastyczności ABS. Przy mniejszym obciążeniu naprężenia nie przekroczyły granicy plastyczności, a minimalny współczynnik bezpieczeństwa wyniósł 2,321. Wyniki dotyczą przyjętego modelu materiałowego ABS, a nie rzeczywistej wytrzymałości wydruku z PLA.

#### Raporty z analizy MES

- [Raport z badania 1 (PDF)](Raport%20z%20badania%201.pdf)
- [Raport z badania 2 (PDF)](Raport%20z%20badania%202.pdf)

## 4. CAM

### Przygotowanie do druku 3D

Części wyeksportowano z Autodesk Fusion do plików STL i rozmieszczono na jednej płycie w programie Bambu Studio. Do wykonania chwytaka wybrano PLA.

| Parametr | Wartość |
| --- | ---: |
| Drukarka | Bambu Lab P1S |
| Materiał | PLA |
| Średnica dyszy | 0,4 mm |
| Wysokość warstwy | 0,20 mm |
| Liczba obrysów ściany | 4 |
| Wypełnienie | 100%, prostoliniowe |
| Brim | zewnętrzny, 5 mm |

<img src="SCREENSHOTY/CAD%20BAMBU%20WIDOK%20GORA.png" width="850">

*Rys. Rozmieszczenie części na płycie roboczej – widok z góry.*

<img src="SCREENSHOTY/CAD%20BAMBU%20WIDOK%20IZO.png" width="850">

*Rys. Podgląd części po cięciu – widok izometryczny.*

### Wyniki cięcia

Według Bambu Studio komplet części wymaga 31,00 g filamentu (łącznie z podporami), a szacowany czas druku wynosi 1 h 3 min. Przy cenie 49,90 zł za 300 g PLA koszt filamentu wynosi **5,16 zł**.

<img src="SCREENSHOTY/WYNIKI%20CIECIA%20BAMBU.png" width="600">

*Rys. Wyniki cięcia w Bambu Studio.*

### Pliki wykonawcze CAM

- [Pliki STL – 10 części do druku 3D](chwytak%20STL/)
- [Projekt druku PLA w Bambu Studio (3MF)](chwytak%20STL/Cwytak_druk_3D_pla.3mf)

### Wycena zlecenia wydruku

W internetowym kalkulatorze zewnętrznego wykonawcy uzyskano wycenę wydruków w wysokości **31,10 zł** (bez dostawy i rabatu za pierwsze zamówienie).

<img src="SCREENSHOTY/WYCENA_DRUKU.png" width="700">

*Rys. Wycena zlecenia druku 3D – 27.12.2026.*

## 5. Dokumentacja

### Rysunki techniczne

- [Rysunek złożeniowy z BOM (PDF)](Chwytak_rysunek_zlozeniowy.pdf)
- [Rysunki wykonawcze części (PDF)](Chwytak_rysunki_wykonawcze.pdf)

### Proponowana kolejność montażu

1. Zamocować prowadnicę do serwomechanizmu za pomocą elementu mocującego i umieścić w niej suwak.
2. Zamontować wsporniki oraz szczęki, zapewniając swobodę obrotu w przegubach.
3. Połączyć szczęki z suwakiem za pomocą cięgien, a suwak z orczykiem za pomocą korbowodu.
4. Sprawdzić swobodę ruchu mechanizmu przed uruchomieniem serwomechanizmu.

### Zestawienie kosztów

| Pozycja | Koszt [zł] |
| --- | ---: |
| Elementy kupowane | 43,61 |
| Filament PLA | 5,16 |
| Energia elektryczna | 0,13 |
| Eksploatacja drukarki | 3,17 |
| **Razem bez montażu** | **52,07** |
| Montaż (szacunkowo) | 7,50 |
| **Razem z montażem** | **59,57** |

Kosztorys opiera się na liście zakupowej i oszacowaniu kosztów druku własnego. Nie obejmuje dostawy ani ewentualnych dodatkowych elementów spoza tej listy.

[Kosztorys chwytaka (XLSX)](Kosztorys_chwytaka_pr.xlsx)
