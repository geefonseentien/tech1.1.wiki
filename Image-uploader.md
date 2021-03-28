Aangezien het hashen niet langer heeft geduurd dan een avondje heb ik ervoor gekozen nog een topic te kiezen. Ook omdat zo mijn feature een flink stuk uitgebreider word.

## Multer

Voor het uploaden van een profielfoto heb ik ervoor gekozen het NPM-package Multer te gebruiken. Multer werd meerdere keren aangeraden door verschillende leraren en dit is dan ook waarom ik voor Multer gekozen heb.

## Hoe en wat?

```
const multer = require('multer')
```

Uiteraard roepen we eerst het pakketje aan zodat we aan de slag kunnen.

### Set storage

```
const storage = multer.diskStorage({
    // Locatie aanwijzen
    destination: (req, file, callback) => {
        callback(null, './static/public/uploads/images')
    },
    // Naam van de file opmaken
    filename: (req, file, callback) => {
        callback(null, Date.now() + '-' + file.originalname)
    }
  })
```

Hierboven wijzen we de locatie van de afbeeldingen toe en creëren we een naam template voor alle geuploade afbeeldingen.

```
const upload = multer({ 
    storage: storage,
    limits:{
        fieldSize:1024*1024*3
    }
})
```

Hier geven we aan dat de grootte van een afbeelding niet groter dan 1024 bij 1024 mag zijn en niet groter dan 3mb.

```
img: req.file && req.file.filename
```

Tijdens het updaten voegen we dit toe in de `const userInfo` zodat we vanuit de html uploader de afbeeldingen naar de database kunnen pushen.

```
<label for="file">profiel foto</label>
<input type="file" name="picture" accept="image/*" />
```

In de HTML voegen we de volgende regels toe. Uiteraard vergeten we niet `enctype="multipart/form-data"` toe te voegen aan het formulier, zo kunnen we ook files meesturen.

## Bronnen

npm: multer. (2019, 16 juli). Npm. https://www.npmjs.com/package/multer