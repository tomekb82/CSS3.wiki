mobile

        @media all and (max-width: 480px){
        }

tablet

        @media all and (min-width: 481px) and (max-width: 768px){
        }

desktop

        @media all and (min-width: 769px){
        }


- dopasowanie/skalowanie zdjęcia w zależnosci od rozczielczosci

        background-size: cover

- zmiana orientacji w tablecie -> zmiana wyglądu strony

        @media all and (orientation:landscape){
        section {
            box-orient: horizontal;
        }

- ukrywanie elementów: display: block/none;

- centrowanie div'a w poziomie: margin: 0 auto;

- pozycjonowanie relatywne/absolutne

Jezeli chcemy cos wypozycjonowac wzgledem rodzica to musimy ustawic
na rodzicu position: relative a na dziecku position:absolute
i wtedy dziecko będzie pozycjonowane względem rodzica.


- dla tableta

wszystko skalujemy od lewej do prawej:  width:100%

- eliminacja floatów, kiedy np. guziki sa obok siebie: float:none;

