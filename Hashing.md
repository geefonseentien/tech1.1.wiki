Hashing is het versleutelen van een string die je bijvoorbeeld wilt opslaan naar een database. Dit word vaak gedaan voor het versleutelen van wachtwoorden zodat deze privé blijven en niet ingezien kunnen worden. Naast een "hash" is er ook vaak sprake van een "salt" dit is een stukje gegenereerde cijfers en of letters voor een hash die eigenlijk niks met het wachtwoord te maken heeft maar het wel een stuk moeilijker maakt om het te ontcijferen. 

## Bcrypt

Ik heb voor het hashen het NPM-package **Bcrypt** gebruikt. Ik heb voor Bcrypt gekozen omdat deze het meeste documentatie verstrekt en al wat langer bestaat. Door Bcrypt te gebruiken was ik redelijk snel klaar, ik heb de documentatie gelezen en voor de rest enige videos bekeken van hoe mensen dit implementeren met bijvoorbeeld mongoDB.

Uiteraard waren er ook nog andere NPM-packages zoals package-hash en crypto-hash. Het kan misschien aan mij liggen maar ik vond deze twee gewoon echt een stuk moeilijker te begrijpen. Dit komt mede omdat de documentatie van crypto-hash een beetje vaag was en er was ook nog niet heel veel support voor is. Package-hash heeft daarentegen de meeste wekelijkse downloads maar heeft zijn laatste update meer dan twee jaar geleden gehad.

```
const bcrypt = require('bcrypt')
```

Hieronder zie je de code die er voor zorgt dat de hash word toegepast wanneer er data naar de database gestuurd word. De data die vanuit het formulier word verzonden word eerst gehashed en gesalt, dit is de waarde na de "," dus 10(staat voor salt rondes).

```
 const hash = bcrypt.hashSync(req.body.password, 10);
    const userInfo = {
        userID: ObjectID().toString(),
        name: req.body.name,
        email: req.body.email,
        age: req.body.age,
        password: hash
    }
```

## Bronnen

codota. (2019, 18 maart). Codota. codota.com. https://www.codota.com/code/javascript/modules/bcryptjs

NPM. (z.d.). npm: bcrypt. https://www.npmjs.com/package/bcrypt
