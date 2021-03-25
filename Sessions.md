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

**Bronnen:**
* https://codeforgeek.com/manage-session-using-node-js-express-4/
* https://github.com/expressjs/session
* https://stormpath.com/blog/everything-you-ever-wanted-to-know-about-node-dot-js-sessions
