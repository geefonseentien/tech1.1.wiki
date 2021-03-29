## Onderzoek

Voordat ik met mijn topic aan de slag ging heb ik wat onderzoek gedaan naar wat pre- en post processors zijn en dan specifiek SASS.

### Pre processors en Post Processors

Pre processors en post processors heb je niet perse nodig maar deze maken CSS schrijven makkelijker, overzichtelijker en sneller. Hoewel pre- en post processors op elkaar lijken doen ze allebei wat anders in het proces van CSS schrijven.

**Pre processors** 

Pre processors gebruik je wanneer je de CSS wil gaan schrijven, deze helpt je snel ‘schone’ CSS te schrijven. Het is een applicatie die meestal op de development machine draait

**Post processors**

Post processors hebben net als pre processors invloed op de web ontwikkeling workflow, maar deze werken aan de andere kant van de CSS-ontwikkeling. Nadat je de gewone CSS hebt gemaakt kan je deze uitbreiden door automatisering, doormiddel van post processors dus. 

De twee grootste CSS-preprocessors zijn _‘Less’_ en _‘Sass’_, beide zijn hele goede pre-processors. Wij hebben besloten om met de pre-processor _SASS_ te gaan werken in ons project.

### SASS

Om met SASS te gaan werken moet je deze eerst in je code editor installeren, dit is heel simpel. Je gaat naar je code editor, bijvoorbeeld VSCode, dan ga je naar extensies en installeer je _‘Live Sass Compilar’_. Vervolgens moet je je code editor opnieuw opstarten en staat onderaan je scherm _‘watch Sass’_.

![](https://i.imgur.com/Nw9nbhO.png)

Nu is het eigenlijk niet zo heel erg anders dan gewone CSS, je maakt een mapje _‘styles’_ aan, maar in plaats van dat je het bestand _‘style.css’_ noemt noem je het nu _‘style.scss’_. Hierin kan je gewoon je CSS schrijven maar omdat de server Sass niet kan lezen moet de code weer omgebouwd worden naar normale CSS. Dit doet je code editor automatisch voor je, wanneer je op _‘watch Sass’_ klikt onderaan je scherm wordt er een bestandje genaamd style.css aangemaakt. Hierin komt de CSS te staan die je in het SASS bestand hebt geschreven maar dan op een manier hoe de server het wel kan lezen. In je HTML bestand link je ook naar de normale style.css pagina.

### Wat kan je doen met SASS?

Met SASS kan je een aantal hele handige dingen doen, ik zal ze hieronder allemaal uitleggen;

**Variabelen**

Met Sass kan je variabelen gebruiken, hiermee kan je eigenschappen die je vaak gebruikt een naam geven zodat je deze in je hele code kan hergebruiken. Je maakt een variabele aan door middel van dit teken `$`, achter dit teken kan je een zelf gekozen naam zetten. Vervolgens zet je daar weer de eigenschap achter die je wilt dat de variabele heeft. Bijvoorbeeld; 

![](https://i.imgur.com/IR92HkJ.png)

Dit doet nu nog niks, net als in javascript moet je de variabelen eerst nog aanroepen. Wanneer je bijvoorbeeld de kleur van meerder buttons wilt instellen zou je dat normaal doen als in het eerste voorbeeld hieronder. Maar stel je hebt heel veel buttons in de zelfde kleur en je zou deze kleur willen aanpassen, moet je de kleur van al deze buttons stuk voor stuk veranderen. Hier worden de variabelen handig, in plaats van de kleur schrijf je nu de naam van de variabelen op. Zoals in het tweede voorbeeld hieronder.

![](https://i.imgur.com/3dZ9VMi.png)
![](https://i.imgur.com/0JacgTO.png)

Wanneer je nu de kleur van de buttons zou willen veranderen, hoef je alleen maar naar je variabelen te gaan en daar de kleur te veranderen. Alle buttons zullen nu in één keer van kleur veranderen. Dit kan je natuurlijk op alles gebruiken, niet alleen buttons en niet alleen met kleur.

**Nesten** 

In CSS zou het eerste voorbeeld zijn hoe je normaal CSS zou schrijven, wanneer je de button in de header wilt stijlen schrijf je;  `header button {}`. Met Sass kan dit in elkaar _‘nesten’_, je schrijft in de header, waar je normaal een eigenschap zou schrijven, `button {}`. Dit kan je met alles doen, je kan `p {}` erin zetten, `h1{}`, classes en ga zo maar door. Door dit te doen schrijf je minder regels code en heb je meer overzicht, alles wat bij elkaar hoort staat nu immers bij elkaar.

![](https://i.imgur.com/XIaobfg.png)

Wanneer je bijvoorbeeld een `hover` aan je button wil toevoegen kan  je dit doen door middel van het teken `&`. Je plaatst dit ook op de plek van de properties en schrijft daarna hoe je normaal een `hover` zou schrijven, ziet het voorbeeld hieronder. Je kan dit met alles doen, `:focus`, `::after`, `::before`, etc.

![](https://i.imgur.com/c4Oh4Rx.png)


**Je code scheiden:**

Je CSS code kan naar mate je verder bent met je pagina stijlen erg lang en onoverzichtelijk worden. Met Sass kan je je stukjes code onderverdelen over verschillende Sass bestanden, je kan dus bijvoorbeeld een apart bestandje aanmaken om je header te stijlen. Je doet dit door gewoon in je _styles map_ nog een SCSS bestand aan te maken, zorg wel dat je de naam begint met een laag streepje. De naam van het bestand zal er dus ongeveer zo moeten uitzien; __header.sccs_ , op de plek van ‘header’ kan je elke naam neerzetten die je wilt. Wel moet je het bestandje nog importeren in je _style.sccs_ bestand, dit doe je door de volgende regel in je code te zetten; `@import “./header”;` .

![](https://i.imgur.com/07aIS2I.png)

Nu kan je de code die je voor je header had geschreven in het bestand __header.scss_ zetten, er zal niks veranderen aan de styling. Doe dit met meerdere stukken CSS en je code zal veel overzichtelijker worden. Ook handig is om een apart bestandje met al je variabelen aan te maken!

**Mixins** 

Mixin werkt een beetje hetzelfde als een functie in JavaScript, je maakt iets aan wat je verder in je code de hele tijd kan gebruiken. Als je bijvoorbeeld een aantal regels CSS hebt die je vaak gebruikt zoals; `display: flex;` , `justify-content: center;` , `align-items: center;` en `flex-direction: row;` , wil je deze natuurlijk niet 100 keer opnieuw schrijven. Dan kan je _mixin_ gebruiken, bovenaan de pagina schrijf je `@mixin`, vervolgens schrijf je een naam, bijvoorbeeld ‘`flexCenter`’ en voeg je `{}` toe. Hierin kan je dus de regels schrijven die je vaak gebruikt, zie voorbeeld hieronder. 

![](https://i.imgur.com/BxA7Zng.png)

In plaats van al die regels nu elke keer te schrijven hoef je alleen maar de _mixin_ toe te voegen op de plek dat je die wilt hebben, dat doe je doormiddel van `@include flexCenter ();`.

Wanneer je die code wilt overnemen maar je eigenlijk één eigenschap anders wilt hebben kan je weer gebruik maken van variabelen. Stel je wilt op het ene element `flex-direction: row` hebben maar op een andere wil je `flex-direction: column;` gebruiken. Je voegt dan tussen de haakjes achter de _mixin_ een variabele toe; `@mixin flexCenter($direction)`. In plaats van row of column schrijf je dan achter `flex-direction` de variabele die je benoemd hebt, dus; `flex-direction: $direction;`. 

Vervolgens zet je tussen de haakjes achter `@include` welke _direction_ je hem wilt mee geven, in de ene doe je dus ‘column’ en in de andere schrijf je ‘row’. Je kan dit met meerdere eigenschappen doen, wanneer je de kleur wilt veranderen voeg je een extra variabele toe achter de _mixin_; `@mixin flexCenter($direction, $color)`. Vervolgens doe je hetzelfde bij _include_; `@include flexCenter(row, red);` 





**Extenties**

Als je de CSS code op een element wilt overnemen op een ander element kan je deze volledig overtypen maar je kan ook gebruik maken van extenties. Je schrijft dan gewoon `@extend` en de naam van het element waar je de CSS van wilt overnemen. Bijvoorbeeld;


Wanneer je toch iets aan deze styling wilt veranderen kan je dat gewoon op de regels onder` @extend` schrijven, de pagina wordt immers van boven naar beneden gelezen.


**Voorkomen dat sommige eigenschappen niet ondersteund worden**

Sommige browsers ondersteunen bijvoorbeeld geen flexbox, dus wanneer je `display: flex` in je normale CSS zou gebruiken kan het zijn dat dit in een aantal browsers niet werkt. Wanneer je in SASS `display flex` gebruikt, schrijft het in je CSS bestand het volgende, hierdoor blijft bijvoorbeeld alles in het midden staan ondanks dat `flexbox` niet ondersteund zou worden.

![](https://i.imgur.com/m32KA4e.png)
![](https://i.imgur.com/DifVyvF.png)



## Toepassing SASS

Voor het project heb ik als eerst de extensie SASS geïnstalleerd in Visual Studio Code. Vervolgens heb ik een run script aangemaakt in het `package.json` bestand. Wanneer dit script in de terminal gerund wordt, wordt de SASS automatisch omgezet in CSS en kan je de veranderingen ook zien. 

![](https://i.imgur.com/gl4FWTC.png)

![](https://i.imgur.com/XmTm57m.png)

Ik heb verschillende bestandjes aangemaakt met variabelen en mixins zodat deze door het hele project gebruikt kunnen worden.





