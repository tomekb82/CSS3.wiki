- dają więcej możliwości od tranzycji

### właściwości animacji

- animation-name
- animation-duration
- animation-direction
- animation-timing-function
- animation-iteration-count

### przykłady

konfiguracja klatek kluczowych (breakpointy)

        @-webkit-keyframes logo {
        from{
            -webkit-transofrm: scale(1) rotate(0deg);
        }
        to{
            -webkit-transofrm: scale(0.5) rotate(-30deg);
        }
        }

        img {
            -webkit-animation-name: logo;
            -webkit-animation-duration: 2s;
            -webkit-animation-timing-function: ease-in;
            -webkit-animation-iteration-count: infinite; -- aplikacja dziala w nieskonczonosc
            -webkit-adnimation-direction: alternate; --animacja w jedna i druga strone 
        }




