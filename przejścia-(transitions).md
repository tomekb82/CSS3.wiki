- proste animacje z uzyciem kodu css3(bez js)

### własciwości przejść

- transition-property - właściwości które chcemy modyfikować
- transtition-delay
- transition-duration - czas trwania animacji
- transtion-timing-function: linear/ease-in/ease-out (domyślnie linear)

### przykłady

        img {
            transition-property: scale;
            transtiton-duration: 5s;
            transition-timing-function: ease-in;
        }
        img:hover {
            transform: scale(0.5);
        }

skrócona notacja 

        transition: property duration timing ....

