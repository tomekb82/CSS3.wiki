
CSS3 

### www

beta.theexpressiveweb.com

developer.mozilla.org

### start

#### automatyzacja generacji prefiksów: prefixr.com

#### przycisk wygenerowany przez CSS3

    <button type="button" class="przycisk"> Wciśnij mnie</button>

    .przycisk {
       font-size: 14px;
       color: #ffffff;
       padding: 10px 20px;
       background: -moz-linear-gradient(
         top,
         #ff2819 0%,
         #ab0000);
       background: -webkit-gradient(
           linear,left top, left bottom,
           from(#ff2819),
           to(#ab0000));
       -moz-border-radius: 0px;
       -webkit-border-radius: 10px;
       border-radius: 10px;
       border: 1px solid #7d0000
       -moz-box-shadow:
           0px 1px 3px rgba(000,000,000,0.5),
           inset 0px 0px 2px rgba(255,255,255,0.7);
       box-shadow:
           0px 1px 3px rgba(000,000,000,0.5),
           inset 0px 0px 2px rgba(255,255,255,0.7);  
       -webkit-box-shadow:
           0px 1px 3px rgba(000,000,000,0.5),
           inset 0px 0px 2px rgba(255,255,255,0.7);  
       text-shadow:
           0px -1px 0px rgba(000,000,000,0.4),
           0px 1px 0px rgba(000,000,000,0.3);
    }


#### kompatybilnosc wsteczna - narzędzia:

- ecsstender.org - mała biblioteka, pobieramy, dodajemy plik .js biblioteki + extendery

na początku ładujemy biblitekę a póżniej dodatki

- modernizr.com - pobieramy .js i dołączamy

pozwala na sprawdzenie które moduły są załadowane

- reset CSS: html5doctor.com 

