Hashing is het versleutelen van een string die je bijvoorbeeld wilt opslaan naar een database. Dit word vaak gedaan voor het versleutelen van wachtwoorden zodat deze privé blijven en tijdens een hack niet vrij komen.

## Bcrypt

Ik heb voor het hashen het NPM-package **Bcrypt** gebruikt. 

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
