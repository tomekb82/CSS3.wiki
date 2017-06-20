- konfiguracja w css3generator.com

- modyfikacja list ul/li:

        float:left;
        list-style-type:none; -- usuniecie kropek

- wyciaganie atrybutu z linku 'a'

        ul a:after {
            content: attr(title);
        }

- dodanie losowego obrotu : tranformacje z rotate oraz z wykorzystaniem  :nth-child(4n)

- przykrywanie zdjec: position:relative; z-index:10;

- fajna animacja rotacji pionowej ikony:

        img{
            transform:rotateY(0deg);
            transition: all 3s ease-in-out;
        }
        img:hover{
            transform: rotateY(180deg);
        }



