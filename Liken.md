Op de pagina dashboard krijgt de ingelogde gebruiker andere gebruikers van de applicatie te zien en krijgt de mogelijkheid om deze te liken. 
```js
router.get('/dashboard', redirectToLogin, async (req, res) => {

    const db = client.db(dbName)

    db.collection('users').find({ userID: {$ne: req.session.userID}}).toArray( (err, users) => {
        res.render('pages/dashboard', { users: users, userID: req.session.userID })
    })
})
```
Op de dashboard pagina willen we voorkomen dat de ingelogde gebruiker zichzelf ertussen zit staan. Dit hebben we gedaan met de $ne. Dit houdt in toon alle gebruikers die je vindt, behalve degene waarvan de userID gelijk is aan de req.session.userID. De req.session.userID is namelijk van degene die dus is ingelogd en daarom zal deze nu niet getoond gaan worden. 
```ejs
   <main class="background_img">
        <div class="overlay"></div>
        <section class="active_users">
            <h3>Vind nu je Apres Ski maatje</h3>
            <div>
                <article>
                    <% users.forEach((users, index) => { %>
                        <li>
                            <% if(users.img){ %>
                                <img src="../../uploads/images/<%= users.img %>" alt="user image">
                                <p><%= users.name %></p>
                            <form action="/like" method="POST">
                                <input type="hidden" name="userID" value="<%= users.userID %>">
                                <input type="submit" value="like">
                            </form>
                            <% } else{ %>  
                                <img src="../../img/no-user.png" alt="no user image">
                                <p><%= users.name %></p>
                            <form action="/like" method="POST">
                                <input type="hidden" name="userID" value="<%= users.userID %>">
                                <input type="submit" value="like">
                            </form>
                            <% } %>
                        </li>
                    <% }) %>
                </article>
            </div>
        </section>
    </main>
```
Om de gebruikers op de pagina te tonen, maak ik gebruik van een forEach. Dus voor elke gebruiker moet de afbeelding, de naam en het form voor het liken getoond worden op de pagina.

Wanneer de gebruiker dan op de like knop drukt, gebeurt er het volgende:
```js
router.post('/like', urlencodedParser, (req, res) => {
    const userInfo = {
        liked: req.body.userID
    }
    console.log(userInfo.liked)
    const db = client.db(dbName)

    db.collection('users').updateOne({ userID: req.session.userID }, { $push: {'liked': userInfo.liked}}, (error, succes) => {
        if (succes) {
            console.log(succes)
        } else {
            console.log(error)
        }
        console.log('toegevoegd')
    })
    res.redirect('/dashboard')
})
```
De userID van de gebruiker die geliked wordt, wordt meegestuurd met het formulier en opgeslagen in liked. Dan wordt de userID toegevoegd aan de liked van de gebruiker die is ingelogd. Dit gebeurt met een $push en niet met een $set. Met een $set zou de userID namelijk steeds overschreven worden op het moment dat er iemand geliked werd. Met $push wordt het niet overschreden, maar wordt het eraan toegevoegd. En zo krijg je dus in liked, in de database bij de gebruiker die is ingelogd, een array met de userID's van de mensen die geliked zijn. Dit laatste deel van de code heb ik samen met Christiaan en deels met Sam en Zara werkend gekregen.

**Bronnen:**
- mongoDB. (z.d.-b). $push — MongoDB Manual. Geraadpleegd van https://docs.mongodb.com/manual/reference/operator/update/push/
- mongoDB. (z.d.-c). $set — MongoDB Manual. Geraadpleegd van https://docs.mongodb.com/manual/reference/operator/update/set/