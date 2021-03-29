# Sessions

Wanneer een gebruiker inlogt kan er gebruik gemaakt worden van sessions. Een session zorgt er namelijk voor dat je gebruiker ingelogd blijft, ook wanneer de pagina gerefresht wordt. Bij sessions komen ook **cookies**. Met cookies kan de informatie van een gebruiker in een bestand in de browser worden opgeslagen. De browser heeft dus toegang tot deze informatie en stuurt deze informatie terug bij elk verzoek. Hierdoor hoeft de gebruiker niet bij elk verzoek dus opnieuw zijn/haar gebruikersnaam en wachtwoord in te vullen.
Wanneer de gebruiker uitlogt, zal de sessie worden geëindigd en moet er dus weer opnieuw ingelogd worden. Om sessions te kunnen gebruiken moet express-session geïnstalleerd worden en dat doe je door npm install express-session uit te voeren in de terminal. En ```const session = require('express-session')``` toe te voegen aan je routes.js file.

```js
router.use(
    session({
        secret: process.env.SESSION_SECRET,
        name: process.env.SESSION_NAME,
        resave: false,
        saveUninitialized: false,
        cookie: {
            originalmaxAge: process.env.SESSION_LIFETIME,
            samesite: true,
            secure: false
        }
}),
)
```
Er zijn verschillende keys die mee worden gegeven:
- **secret:** de secret is een key die als het ware gebruikt wordt voor het versleutelen van de cookies die ingesteld zijn voor de applicatie om de sessie status dan in stand te houden. Met de secret key kan je voorkomen dat een willekeurig persoon zich als administrator kan voordoen en daarmee dan toegang zou krijgen tot je applicatie als beheerder.
- **name:** de sessie naam verwijst naar de naam van de sessie, die dan weer gebruikt in de cookies.
- **resave:** als je resave op true zet dan dwing je af dat de sessie teruggezet zal worden naar de session opslag, ook als de sessie ongewijzigd blijft. Dit is bij onze applicatie niet nodig en daarom heb ik deze op false gezet.
- **saveUnitialized:** wanneer saveUnitialized op false wordt gezet wordt voorkomen dat er lege session objecten in de session 'store' worden opgeslagen. Hiermee voorkom je dus dat er een hoop onnodige data wordt opgeslagen.
- **cookie:**  bij elke sessie hoort een cookie-object die voor elke gebruiker uniek is.
   - originalmaxAge: met originalmaxAge zet je de lifetime van een sessie op een bepaalde tijd.
   - samesite: met samesite: true zorg je ervoor dat de reikwijdte van een cookie alleen aan verzoeken toegevoegd wordt die plaatsvinden op dezelfde site.
   - secure: secure kan je alleen op true zetten wanneer je een https website hebt. Wij hebben dat niet en daarom staat secure op false.

Er gaat nu gekeken worden of er al een **req.session.userID** is aangemaakt, oftewel of de gebruiker al is ingelogd of niet. Wanneer de gebruiker nog niet is ingelogd dan wordt de gebruiker geredirect naar de login pagina. Wanneer de gebruiker wel al is ingelogd, wordt de gebruiker geredirect naar de dashboard pagina.
```js
const redirectToLogin = (req, res, next) => {
    if(!req.session.userID) {
        res.redirect('/login')
    } else {
        next()
    }
}

const redirectToLike = (req, res, next) => {
    if(req.session.userID) {
        res.redirect('/dashboard')
    } else {
        next()
    }
}
```
Als de gebruiker nog niet is ingelogd dan wordt deze naar de login pagina verwezen en zal er eerst ingelogd moeten worden. 
De gebruiker vult het emailadres en wachtwoord in en klikt dan op inloggen.
```js
router.post('/login', urlencodedParser, async (req, res) => {
    const db = client.db(dbName)
    let emailadres = req.body.email
    let passwordPost = req.body.password
    if (emailadres && passwordPost) {
        try {
            const user = await db.collection('users').findOne({
                email: emailadres
            }, async (err, user) => {
                if (!user) {
                    console.log('Geen gebruiker gevonden')
                    res.send({ errorMsg: 'Geen user gevonden' })
                } else {
                    await bcrypt.compare(passwordPost, user.password, (err, result) => {
                        if (result) {
                            console.log('gebruiker is ingelogd')
                            req.session.userID = user.userID
                            return res.redirect('/dashboard')
                          } else {
                            console.log('wachtwoord klopt niet')
                            res.send({ errorMsg: 'User gevonden maar wachtwoord incorrect' })
                          }
                    })
                }
            })
        } catch (error) {
            console.log(error)
        }
    }
})
```
Wanneer er een emailadres en wachtwoord ingevuld is, wordt als eerst gekeken of het emailadres dat ingevuld is ook in de database voorkomt. Wanneer dit niet het geval is, wordt de errorMessage: 'geen gebruiker gevonden' naar de gebruiker gestuurd. Wanneer het emailadres wel in de database voorkomt, wordt er gekeken of het opgegeven wachtwoord hetzelfde is als het wachtwoord uit de database. Wanneer deze overeen komen, wordt er een req.session.userID aangemaakt. En de gebruiker wordt dan geredirect naar de dashboard pagina en kan beginnen met het liken van mensen. Als het wachtwoord niet overeen komt, wordt er weer een errorMessage naar de gebruiker gestuurd.

Dan gaan we kijken naar het uitloggen:

```js
router.post('/logout', async (req, res) => {
    req.session.destroy(error => {
        if (error) {
            return res.redirect('/dashboard')
        }
        res.clearCookie(process.env.SESSION_NAME)
        res.redirect('/')
    })
})
``` 
Wanneer de gebruiker op de knop uitloggen klikt, wordt de session destroyed en met res.clearCookie() wordt de cookie gewist. Daarna wordt de gebruiker weer naar de homepagina gestuurd.

**Bronnen:**
* S. (2020, 10 oktober). How to Manage Session using Node.js and Express - Codeforgeek. Geraadpleegd van https://codeforgeek.com/manage-session-using-node-js-express-4/
* Expressjs/session. (z.d.). Geraadpleegd van https://github.com/expressjs/session
* Jensen, B. (2016, 1 november). All You Ever Wanted to Know About Node.js Sessions| Stormpath. Geraadpleegd van https://stormpath.com/blog/everything-you-ever-wanted-to-know-about-node-dot-js-sessions
* Singleton, J. (2017, 3 april). One Line of Code that Compromises Your Server. Geraadpleegd van https://martinfowler.com/articles/session-secret.html
* Express. (z.d.). Express session middleware. Geraadpleegd van https://expressjs.com/en/resources/middleware/session.html
