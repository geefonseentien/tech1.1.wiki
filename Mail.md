Wat het is?
wat doet het?
Hoe je het toegepast?

## Email modules
Voor Nodejs zijn er verschillende modules te downloaden waarmee je e-mails kan verzenden. De meeste bekende is Nodemailer met wel 1 miljoen downloads per week. Minder bekende en gebruikte modules zijn Sendmail, Postmark, Imap en Emailjs. Deze hebben rond 30 tot 80 duizend downloads per week. Deze modules geven de mogelijkheid om met Nodejs alleen een email te verzenden vanaf je eigen server.
<br>
<br>
<br>
<br>
<img src="http://nodemailer.com/nm_logo_200x136.png" width="100">
## Wat gebruiken wij?

Voor dit project gebruiken wij Nodemailer omdat dit het de best gedocumenteerde module is van allemaal. 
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
**Openbase.** 10 Best Node.js Email API Libraries. (z.d.). Openbase.
https://openbase.com/categories/js/best-nodejs-email-api-libraries?orderBy=RECOMMENDED&
<br>
**Prashant Ram.** (2018, 16 jan). A simple guide to help you understand closures in JavaScript. Medium.
https://medium.com/@prashantramnyc/javascript-closures-simplified-d0d23fa06ba4
