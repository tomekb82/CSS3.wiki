

- zaznacz pierwszy/ostatni element - np.edytowanie pogrubienia list
        
        first-child, last-child 

- wstaw jakiś element przed innym elementem

        ul li:before {
         
            content: "jakiś text";
        
         }


- ":" poprzedzamy przed pseudoklasą : 

        ul li:first-child


- root - oznacza korzeń naszego dokumentu

- empty - debugowanie, czy nie ma pustych znaczników, pozwala znaleźć puste znaczniki

- first-of-type/last-of-type - zaznaczanie obiektów danego typu (podobnie jak dla dzieci)

- only-child/only-of-type

- "::" - zaznacz ostatnie słowo, ostatnią literę w jakimś elemencie, ::first-letter, ::first-line

- hover

- linki (link,visited,hover,active) - istotna kolejność w pliku css

- nth-child, nth-last-child, nth-of-type, nth-last-of-type

        tr:nth-child(even)

