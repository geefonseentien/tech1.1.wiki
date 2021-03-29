Op de pagina geliked krijgt de gebruiker een lijst te zien met mensen die hij/zij geliked heeft. Dit was erg lastig om voor elkaar te krijgen, maar met de hulp van Christiaan is het uiteindelijk gelukt. Het lastige was op de userID's die in de liked waren opgeslagen er weer uit te krijgen en daarbij dan het juiste profiel van de juiste gebruiker te tonen op de pagina. We hebben het uiteindelijk op de volgende manier gedaan:
```js
router.get('/geliked', redirectToLogin, (req, res) => {

    const db = client.db(dbName)


    db.collection('users').findOne({userID: req.session.userID}, (err, doc) => {
        let likedArray = []
        for (i=0; i<doc.liked.length; i++) {
            likedArray.push(doc.liked[i])
        }
        db.collection('users').aggregate([{$match: {userID: {$in: likedArray}}}]).toArray ((err, doc) => {
            if(doc){
                res.render('pages/geliked', { users: doc, userID: req.session.userID})
                console.log(doc)
            }else {
            console.log(err)
            }
        })
    })
    
})
```
Wat er hier gebeurt is het volgende: uit de database wordt de gebruiker gezocht waarvan de userID gelijk is aan de req.session.userID. Dan wordt er een variabele aangemaakt likedArray, wat voor dan nog een lege array is. Dan maken we gebruik van een for die steeds de userID die uit de liked gehaald wordt in de likedArray variabele stopt. Dan maken we gebruik van aggregate, aggregate kan in combinatie met de $match de gebruikers vinden van de userID's die zijn opgeslagen in de likedArray. Deze gebruikers kan je dan dus tonen op de geliked pagina en deze is dus uniek voor elke gebruiker. Als Jan zou inloggen zou hij waarschijnlijk andere mensen liken als wanneer Sanne inlogt en nu zorg je ervoor dat degene die is ingelogd de gebruikers te zien krijgt de hij/zij heeft geliked. De gelikete personen worden door deze code op de pagina getoond:
```ejs
<main class="background_img">
        <div class="overlay"></div>
        <section class="active_users">
            <h3>Deze mensen heb je geliked!</h3>
            <% users.forEach((users, index) => { %>
                <li>
                    <% if(users.img){ %>
                        <img src="../../uploads/images/<%= users.img %>" alt="user image">
                        <p><%= users.name %></p>
                    <% } else{ %>  
                        <img src="../../img/no-user.png" alt="no user image">
                        <p><%= users.name %></p>
                    <% } %>
                    
                </li>
            <% }) %>
        </section>
    </main>
```

**Bronnen:**
- mongoDB. (z.d.). Db.collection.aggregate() — MongoDB Manual. Geraadpleegd van https://docs.mongodb.com/manual/reference/method/db.collection.aggregate/
- mongoDB. (z.d.-a). $match (aggregation) — MongoDB Manual. Geraadpleegd van https://docs.mongodb.com/manual/reference/operator/aggregation/match/