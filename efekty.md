
tylko Chrome:

- text-stroke: 3px red - obramowanie tekstu
- text-fill-color: transparent;

w FF: 

- symulujemy przez text-shadow: 
-1px -1px 0 #000,
1px -1px 0 #000,
-1px 1px 0 #000,
1px 1px 0 #000;

- efekt odbicia:

p.odbicie{

  -webkit-box-reflect: below -25px -webkit-radient(

linear,

left top, left bottom,

from(transparent),

color-stop(0.3, transparent),

to(rgba(255,255,255,0.3))

);

}

