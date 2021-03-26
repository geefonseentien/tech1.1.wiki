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