MVC is een manier van Het structureren van je applicatie. Het doel van MVC is om je code leesbaarder te maken. En door gebruik te maken van MVC wordt het ook makkelijker om de code te bewerken.
Om MVC helder uit te kunnen leggen, doe ik dit aan de hand van een specifiek voorbeeld. Stel je voor dat een gebruiker 'corona maatregelen' via google opzoekt op zijn laptop. De gebruiker verzoekt de server om die gegevens op te halen. Vervolgens haalt de server de informatie uit een database en stuurt deze informatie terug naar de gebruiker. MVC staat voor Model View Controller. In dit geval staat de database voor model, view staat voor wat de gebruiker te zien krijgt (google) en de server is de controller.

Model zorgt ervoor dat je informatie uit een database kan halen en naar een database kan versturen. De Controller communiceert dus niet met de database, dit doet alleen de model. Model communiceert niet met de view.
Als je het hebt over view, spreek je alleen over het gene wat de gebruiker te zien krijgt. View is tevens ook het enige wat de gebruiker te zien krijgt. Denk aan html/css of client side javascript. De view luistert altijd naar de Controller en praat als het ware niet terug. De view volgt commando's op van de controller.
De controller zorgt er in principe voor dat alles werkt. De controller ontvangt een request van de gebruiker en praat vervolgens met de database (model). De controller ontvangt de de data uit de database (model) en stuurt deze data weer naar de view.

![](https://github.com/samclarkb/Blok-Tech-/blob/main/public/images/Schermafbeelding%202021-03-23%20om%2011.18.29.png)

### Hoe heb ik dit toegepast in onze code?
En nu denk je misschien, Hoe breng ik MVC nou in de praktijk? Dit doe je door een bepaalde mappenstructuur aan te maken. Alles wat te maken heeft met wat de gebruiker te zien krijgt stop je in een map genaamd 'views', de zogenaamde logica van de app stop je in de 'controller' map en in de 'models' map stop je alles rondom de verbinding met de database.

### Bronnen:
Traversy media. (2018, 26 april). What is MVC? Simple Explanation [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=pCvZtjoRq1I

Dani Krossing. (2019, 21 mei). 2: What Is The MVC Model | MVC Model Explained | Object Oriented PHP Tutorial For Beginners | mmtuts [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=3OKOe7CraGY

Codecademy. (z.d.). MVC: Model, View, Controller. Geraadpleegd op 23 maart 2021, van https://www.codecademy.com/articles/mvc  

DevMarketer. (2016, 19 januari). What is programming MVC? [Detailed Explanation] [Videobestand]. Geraadpleegd van https://www.youtube.com/watch?v=1IsL6g2ixak