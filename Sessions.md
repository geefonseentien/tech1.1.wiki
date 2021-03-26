# Sessions

Wanneer een gebruiker inlogt kan er gebruik gemaakt worden van sessions. Een session zorgt er namelijk voor dat je gebruiker ingelogd blijft, ook wanneer de pagina gerefresht wordt. Bij sessions komen ook **cookies**. Met cookies kan de informatie van een gebruiker in een bestand in de browser worden opgeslagen. De browser heeft dus toegang tot deze informatie en stuurt deze informatie terug bij elk verzoek. Hierdoor hoeft de gebruiker niet bij elk verzoek dus opnieuw zijn/haar gebruikersnaam en wachtwoord in te vullen.
Wanneer de gebruiker uitlogt, zal de sessie worden geëindigd en moet er dus weer opnieuw ingelogd worden.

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

**Bronnen:**
* https://codeforgeek.com/manage-session-using-node-js-express-4/
* https://github.com/expressjs/session
* https://stormpath.com/blog/everything-you-ever-wanted-to-know-about-node-dot-js-sessions
* https://martinfowler.com/articles/session-secret.html
* https://expressjs.com/en/resources/middleware/session.html
