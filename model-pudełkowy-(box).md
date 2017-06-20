
uwaga: wazne jest dodawanie odpowiednich prefiksow dla roznych przegladarek bo to moze byc powod niedzialania

uwaga: warto jeszcze poczekac z ustabilizowaniem modelu pudełkowego przed stosowaniem na produkcji

### chronologia rozwoju layoutowania:

1. w oparciu o tabelki

2. stosowanie opływania (float'ów)

3. clear-fixy

4. nowy model pudełkowy(box)


### box-sizing

- margines, padding, obramowanie - dodaje do kontera pewien narzut

- box-sizing: border-box;  - nie wlicza powyższych wartości, wartosc width jest kluczowa, bez wzgledu jaki mamy border,margines, użyteczne przy np.float=left


### wykorzystanie box modelu

- display: box;  (flexbox) - przygotowanie sekcji nadrzendej do modelu pudelkowego 

- box-flex: 1; - nadana elementom dzieci mowi ze ma byc zastosowany model pudelkowy, okreslaja relacje w rozmiarach
kontenerow dzieci

- zmiana orientacji: box-orient: vertical/horizontal; - można zmieniać przez media queries dla wersji mobile/tablet

### inne przydatne funkcje

box-ordinal-group: 4; - zmiana oryginalnego miejsca sekcji na inne niż zdefiniowane w kodzie

box-align: end/center; - przesuniecie sekcji na doł/na srodek kontenera


### tekst

- jezeli mamy ustalony rozmiar kontenera (np.width) i ustawimy:

white-space: nowrap; - brak zawijania tekstu, tekst w jednej linii, NIE POZWALA zmniejszyć kontenera poniżej
kiedy tekst się nie mieści (można też zrobić to samo przez min-width)

overflow: hidden; - tekst zostanie przyciety do szerokosci kontenera

text-overflow: ellipsis; - zostaną dodane "..." jeżeli tekst się nie mieści