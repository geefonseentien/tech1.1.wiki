Om het inloggen en het registreren zo soepel mogelijk te laten verlopen is het wenselijk dat als er wat mis gaat je dit op een normale wijze kunt zien in plaats van een error met veel code. Daarom heb ik ook nog een derde topic gekozen, error handling.

Hier komt niet per se een NPM-package bij kijken, er zijn packages die wat meer opties geven maar daar heb ik uiteindelijk niet voor gekozen omdat het niet echt nodig bleek te zijn. Zo heeft passport een aantal opties die je mogelijkheden geven zoals flash messages. Deze heb ik zo goed mogelijk proberen na te maken zonder passport.

Het ging dan ook vooral om, wat als dit e-mailadres bestaat? Wat als het wachtwoord niet lang genoeg is, wat laat ik dan zien? Hieronder heb ik een aantal features neergezet die ik heb gemaakt om duidelijkheid te geven aan de gebruiker dat er iets mis is.

<img src="https://user-images.githubusercontent.com/15923433/112822288-0e039580-9088-11eb-88ee-f98899502588.png" width="50%">

<img src="https://user-images.githubusercontent.com/15923433/112822291-1065ef80-9088-11eb-8b8f-9911851ce282.png" width="50%">

```
passwordLength.addEventListener('keyup', () => {
    const passwordLength = document.getElementById('passwordLength')
    const message = document.getElementById('error-nwl')
    const freezeButton = document.getElementById('freezeButton')
    const errorColor = '#ed2924'
    const succesColor = '#00ab66'

    if(passwordLength.value.length > 7) {
        message.style.color = succesColor
        message.style.borderColor = succesColor
        message.innerHTML = 'Uw wachtwoord voldoet aan de eisen'
        freezeButton.classList.remove('disabled')
    } else {
        message.style.display = 'block'
        message.style.color = errorColor
        message.style.borderColor = errorColor
        message.innerHTML = 'Uw wachtwoord heeft minimaal 8 tekens nodig'
        freezeButton.classList.add('disabled')
    }
})
```

<img src="https://user-images.githubusercontent.com/15923433/112822295-11971c80-9088-11eb-97d3-3d36e25df2af.png" width="50%">

```
if (!user) {
   db.collection('users').insertOne(userInfo, async () => {
     console.log(userInfo.name, 'toegevoegd')
   })
   res.render('pages/account', { userInfo: userInfo })
} else {
   console.log('e-mailadres al in gebruik')
   err_msg = 'e-mailadres al in gebruik.'
   return res.render('pages/register', { err_msg: err_msg } )
}
```

<img src="https://user-images.githubusercontent.com/15923433/112822299-12c84980-9088-11eb-84ba-e0fd9369d3a0.png" width="50%">

```
if (result) {
   console.log('gebruiker is ingelogd')
   req.session.userID = user.userID
   return res.redirect('/dashboard')
} else {
   console.log('Wachtwoord komt niet overeen met het e-mailadres.')
   err_msg = 'Wachtwoord komt niet overeen met het e-mailadres.'
   return res.render('pages/login', { err_msg: err_msg } )
}
```

<img src="https://user-images.githubusercontent.com/15923433/112822301-1360e000-9088-11eb-82a9-ded459cc3c90.png" width="50%">

```
if (!user) {
   console.log('Geen gebruiker gevonden met dit e-mailadres')
   err_msg = 'Geen gebruiker gevonden met dit e-mailadres'
   return res.render('pages/login', { err_msg: err_msg } )
}
```

## Bronnen

nodejs.dev. (z.d.). Error handling in Node.js. Geraadpleegd op 29 maart 2021, van https://nodejs.dev/learn/error-handling-in-nodejs

npm: express-flash-message. (2021, 25 maart). Npm. https://www.npmjs.com/package/express-flash-message

developer.mozilla. (z.d.). try...catch - JavaScript | MDN. Developer.Mozilla.Org. Geraadpleegd op 29 maart 2021, van https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/try...catch

JavaScript : Password validation. (2020, 26 februari). w3resource. https://www.w3resource.com/javascript/form/password-validation.php