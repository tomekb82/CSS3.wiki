
### selektory potomków:

- zaznacza wszystkie akapity ALE tylko **bezpośrednie** dzieci sekcji

        section > p   

- zaznacza wszystkie **bezpośrednie** dzieci i tylko **pierwszy** element 

        section + p
 
- zaznacza wszystkie elementy które są **rodzeństwem** i występuja **po sekcji**

        section ~p  


### selektory atrybutów:

- np. img[alt] - wszystkie obrazki posiadajace atrybut alt

- img[alt="abc"], img[alt^="abc"], img[alt$="abc"], img[alt*="abc"], img[alt|="abc"], img[alt~="abc"]

- img[src]

- a[href^="http://"]

- img[src$=".jpg"]

- img:not(.aaa) - obrazek nieposiadajacy klasy aaa

- a:not([href^="http://"])

- 