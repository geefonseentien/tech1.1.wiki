Wat het is?
wat doet het?
Hoe je het toegepast?

## Wat is Nodemailer?
Closure is een Javascript feature waarbij geneste functies de variabele van de parent functie onthoud. Wanneer er vanuit de geneste functie een parent variabele word opgevraagd. hij heeft hier toegang tot, ook al bestaat de variabele niet meer in de parent functie. De geneste functie slaat dus de variabele van de parent op ookal is de functie niet meer actief.
<br>
<br>
<br>
Hieronder is een voorbeeld **closure** te zien.
<br>
<br>
Wanneer ``var X = outer();`` word aangeroepen, word de variabele ``b = 10`` aangemaakt. Wanneer de functie outer klaar is met draaien bestaat de variabele ``b = 10`` eigenlijk niet meer. Toch wanneer ``X();`` word uitgevoerd heeft de functie inner wel toegang tot de variabele b, ondanks dat hij eigenlijk niet bestaat. Dit komt doordat de functie inner, de variabele van de outer functie heeft opgeslagen.

```js
function outer() {

var b = 10;

   function inner() {
        
         var a = 20; 
         console.log(a + b);
    }
   return inner;
}

var X = outer();

X(); //Output: 30
```

## Bronnen
**WebDevSimplified.** Learn Closures In 7 Minutes. (2019, 3 dec). [Video]. YouTube.
https://www.youtube.com/watch?v=3a0I8ICR1Vg&ab_channel=WebDevSimplified
<br>
**Prashant Ram.** (2018, 16 jan). A simple guide to help you understand closures in JavaScript. Medium.
https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4
