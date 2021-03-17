# Wat spreken wij af?


## De Code standaarden
Voor dit project gebruiken wij verschillende talen en modules. Om duidelijkheid te creëren binnen het team, hebben wij afspraken gemaakt over wat wij in onze code gebruiken.

### ES6
ECMAScript (of ES) is een general-purpose programming language, gestandaardiseerd door Ecma International. Het is een JavaScript standaard die bedoeld is om de interoperabiliteit van webpagina's in verschillende webbrowsers te garanderen. ECMAScript wordt vaak gebruikt voor client-side scripting op het World Wide Web (www), het wordt steeds vaker gebruikt voor het schrijven van server-toepassingen en diensten met behulp Node.js.

ECMAScript 6 was de tweede grote herziening van JavaScript. ECMAScript 6 is ook bekend als ES6 en ECMAScript 2015. Dit is de standaard die wij hebben gekozen.

#### Const en let

Met het let keyword kan je een variabele met block scope declareren. Met het const keyword kan je een JavaScript-variabele met een constante waarde declareren. Constanten zijn vergelijkbaar met het variabelen let, behalve dat de waarde niet kan worden gewijzigd.

#### Arrow functions

Arrow functions maken een korte syntaxis mogelijk voor het schrijven van functie-uitdrukkingen. Je hebt het function keyword niet meer nodig.

Hieronder zie je een voorbeeld van een normale functie tegenover een arrow function:

```
// ES5
var x = function(x, y) {
   return x * y;
}

// ES6
const x = (x, y) => x * y;
```

### EJS

EJS is een eenvoudige templating-engine waarmee je HTML markup kunt genereren met gewoon JavaScript. Je hoeft dmv EJS geen hele nieuwe taal te leren, het is gewoon JavaScript.

Het voorbeeld hieronder geeft meer duidelijkheid over de werking van EJS:

```
<% if (user) { %>
  <h2><%= user.name %></h2>
<% } %>
```

### SASS

### Mongoose

### Node/Express

### Nodemon

### Bronnen

Wikipedia contributors. (2021, 16 maart). ECMAScript. Wikipedia. https://en.wikipedia.org/wiki/ECMAScript
W3schools. (z.d.). JavaScript ES6. w3schools.com. Geraadpleegd op 17 maart 2021, van https://www.w3schools.com/js/js_es6.asp
