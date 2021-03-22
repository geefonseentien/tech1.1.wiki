# Pre processors and Post Processors

Pre processors en post processors heb je niet perse nodig maar deze maken CSS schrijven makkelijker, overzichtelijker en sneller. Hoewel pre- en post processors op elkaar lijken doen ze allebei wat anders in het proces van CSS schrijven.

**Pre processors** gebruik je wanneer je de CSS wil gaan schrijven, deze helpt je snel ‘schone’ CSS te schrijven. Het is een applicatie die meestal op de development machine draait

**Post processors** hebben net als pre processors invloed op de web ontwikkeling workflow, maar deze werken aan de andere kant van de css-ontwikkeling. Nadat je de gewone CSS hebt gemaakt kan je deze uitbreiden door automatisering, doormiddel van post processors dus. 

De twee grootste css-preprocesoors zijn _‘Less’_ en _‘Sass’_, beide zijn hele goede preprocessors, het verschil is dat Les eenvoudiger is om te installeren maar Sass ... Wij  hebben besloten om met de preprocessor Sass te gaan werken in ons project.

Om met Sass te gaan werken moet je deze eerst in je code editor installeren, dit is heel simpel. Je gaat naar je code editor, bijvoorbeeld VSCode, dan ga je naar extensies en installeer je ‘Live Sass Compilar’. Vervolgens moet je je code editor opnieuw opstarten en staan onderaan je scherm ‘watch Sass’.
Nu is het eigenlijk niet zo heel erg anders dan gewone CSS, je maakt een mapje ‘styles’ aan, maar in plaats van dat je het bestand ‘style.css’ noemt noem je het nu ‘style.scss’. Hierin kan je gewoon je CSS schrijven maar omdat de server Sass niet kan lezen moet de code weer omgebouwd worden naar normale CSS.  Dit doet je code editor automatisch voor je, wanneer je op ‘watch Sass’ klikt onderaan je scherm wordt er een bestandje genaamd style.css aangemaakt. Hierin komt de CSS te staan die je in het Sass bestand hebt geschreven maar dan op een manier hoe de server het wel kan lezen. In je HTML bestand link je ook naar de normale style.css pagina.

**Handige dingen die je met Sass kan doen zijn:**

Flexbox; sommige browsers ondersteunen geen flexbox, dus wanneer je display: flex in je normale css zou gebruiken kan het zijn dat dit in een aantal browsers niet werkt. Wanneer je in Sass display flex gebruikt, schrijft het in je CSS bestand het volgende, hierdoor blijft bijvoorbeeld alles in het midden staan ondank dat flexbox niet ondersteund zou worden.

Met Sass kan je variabelen gebruiken, dit 
Je maakt een variabele aan door middel van dit teken ‘$’, achter dit teken kan je een zelf gekozen naam zetten. Vervolgens zet je daar weer de eigenschap achter die je wilt dat de variabele heeft. Bijvoorbeeld; 

Dit doet nu nog niks, net als in javascript moet je de variabelen eerst nog aanroepen natuurlijk. Wanneer je bijvoorbeeld de kleur van meerder buttons wilt instellen zou je dat normaal doen als in het eerste voorbeeld hieronder. Maar stel je hebt heel veel buttons in de zelfde kleur en je zou deze kleur willen aanpassen, moet je de kleur van al deze buttons stuk voor stuk veranderen. Hier worden de variabelen handig, in plaats van de kleur schrijf je nu de naam van de variabelen op. Zoals in het tweede voorbeeld hieronder.

Wanneer je nu de kleur van de buttons zou willen veranderen, hoef je alleen maar naar je variabele te gaan en daar de kleur te veranderen. Alle buttons zullen nu in één keer van kleur veranderen. Dit kan je natuurlijk op alles gebruiken, niet alleen buttons.

Nesten: 
In CSS zou het volgende voorbeeld zijn hoe je normaal CSS zou schrijven, wanneer je de button in de header wilt stijlen schrijf je;  header `button {}`. Met Sass kan dit in elkaar ‘nesten’, je schrijft in de header, waar je normaal een eigenschap zou schrijven, `button {}`. Dit kan je met alles doen, je kan `p {}` erin zetten, `h1{}`, classes en ga zo maar door. Door dit te doen schrijf je minder regels code en heb je meer overzicht, alles wat bij elkaar hoort staat nu immers bij elkaar.

Wanneer je bijvoorbeeld een hover aan je button wil toevoegen kan  je dit doen door middel van het teken ‘`&`’. Je plaatst dit ook op de plek van de properties en schrijft daarna hoe je normaal een `hover` zou schrijven, ziet het voorbeeld hieronder. Je kan dit met alles doen, `:focus`, `::after`, `::before`, etc.

**Je code scheiden:**

Je Css code kan naar mate je verder bent met je pagina stijlen erg lang en onoverzichtelijk worden. Met Sass kan je je stukjes code onderverdelen over verschillende Sass bestanden, je kan dus bijvoorbeeld een apart bestandje aanmaken om je header te stijlen. Je doet dit door gewoon in je styles map nog een scss bestand aan te maken, zorg wel dat je de naam begint met een laag streepje. De naam van het bestand zal er dus ongeveer zo moeten uitzien; __header.sccs_ , op de plek van ‘header’ kan je elke naam neerzetten die je wilt. Wel moet je het bestandje nog importeren in je _style.sccs_ bestand, dit doe je door de volgende regel in je code te zetten; `@import “./header”;` .

Nu kan je de code die je voor je header had geschreven in het bestand __header.scss_ zetten, er zal niks veranderen aan de styling. Doe dit met meerdere stukken CSS en je code zal veel overzichtelijker worden. Ook handig is om een apart bestandje met al je variabelen aan te maken!

**Mixin** 

Mixin is een beetje hetzelfde als een functie in JavaScript, je maakt iets aan wat je verder in je code de hele tijd kan gebruiken. Als je bijvoorbeeld een aantal regels CSS hebt die je vaak gebruikt zoals; `display: flex;` , `justify-content: center;` , `align-items: center;` en `flex-derection: row;` , wil je deze natuurlijk niet 100 keer opnieuw schrijven. Dan kan je mixin gebruiken, bovenaan de pagina schrijf je `@mixin`, vervolgens schrijf je een naam, bijvoorbeeld ‘`flexCenter`’ en voeg je {} toe. Hierin kan je dus de regels schrijven die je vaak gebruikt, zie voorbeeld hieronder. 

In plaats van al die regels nu elke keer te schrijven hoef je alleen maar de mixin toe te voegen op de plek dat je die wilt hebben, dat doe je doormiddel van` @include flexCenter ();`.

Wanneer je die code wilt overnemen maar je eigenlijk één eigenschap anders wilt hebben kan je weer gebruik maken van variabelen. Stel je wilt op het ene element flex-direction: row hebben maar op een andere wil je `flex-direction: column;` gebruiken. Je voegt dan tussen de haakjes achter de mixin een variable toe; `@mixin flexCenter($direction)`. In plaats van row of column schrijf je dan achter flex-direction de variabele die je benoemd hebt, dus; `flex-direction: $direction;`. 

Vervolgens zet je tussen de haakjes achter @include welke direction je hem wilt mee geven, in de ene doe je dus ‘column’ en in de andere schrijf je ‘row’. Je kan dit met meerdere eigenschappen doen, wanneer je de kleur wilt veranderen voeg je een extra variabele toe achter de mixin; `@mixin flexCenter($direction, $color)`.  Vervolgens doe je hetzelfde bij include; `@include flexCenter(row, red);` 

Extenties:
Als je de CSS code op een element wil overnemen op een ander element kan je deze volledig overtypen maar je kan ook gebruik maken van extenties. Je schrijft dan gewoon `@extend` en de naam van het element waar je de CSS van wilt overnemen. Bijvoorbeeld;
Wanneer je toch iets aan deze styling wilt veranderen kan je dat gewoon op de regels onder` @extend` schrijven, de pagina wordt immers van boven naar beneden gelezen.


![](https://github.com/geefonseentien/tech1.1/blob/SASS/sassimages/Code_WH5H3eFdhl.png)

![](https://github.com/geefonseentien/tech1.1/blob/SASS/sassimages/chrome_1Is9ZkRZdC.png)

![](https://github.com/geefonseentien/tech1.1/blob/SASS/sassimages/chrome_1UU3bjUO8s.png)

![](https://github.com/geefonseentien/tech1.1/blob/SASS/sassimages/chrome_6zYohAfyvR.png)

![](https://github.com/geefonseentien/tech1.1/blob/SASS/sassimages/chrome_DVtL9ark6k.png)

![](https://github.com/geefonseentien/tech1.1/blob/SASS/sassimages/chrome_EEqKABCUzv.png)

![](https://github.com/geefonseentien/tech1.1/blob/SASS/sassimages/chrome_EHIqCe0ySy.png)

![](https://github.com/geefonseentien/tech1.1/blob/SASS/sassimages/chrome_QwmAcoidss.png)

![](https://github.com/geefonseentien/tech1.1/blob/SASS/sassimages/chrome_cUQfAHdaT4.png)

![](https://github.com/geefonseentien/tech1.1/blob/SASS/sassimages/chrome_eHOCu5ARRp.png)

![](https://github.com/geefonseentien/tech1.1/blob/SASS/sassimages/chrome_faWnP5UeZP.png)

![](https://github.com/geefonseentien/tech1.1/blob/SASS/sassimages/chrome_lmW8P25Z8P.png)

![](https://github.com/geefonseentien/tech1.1/blob/SASS/sassimages/chrome_mguw1SbK5n.png)

![](https://github.com/geefonseentien/tech1.1/blob/SASS/sassimages/chrome_pB76cHz5yo.png)

![](https://github.com/geefonseentien/tech1.1/blob/SASS/sassimages/chrome_qOAvbeOc5D.png)

![](https://github.com/geefonseentien/tech1.1/blob/SASS/sassimages/chrome_s3ufSUGIiI.png)

![](https://github.com/geefonseentien/tech1.1/blob/SASS/sassimages/chrome_zTFAr5vW2X.png)