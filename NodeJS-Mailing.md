## Email Modules
Voor Nodejs zijn er verschillende modules te downloaden waarmee je e-mails kan verzenden. De meeste bekende is Nodemailer met wel 1 miljoen downloads per week. Minder bekende en gebruikte modules zijn Sendmail, Postmark, Imap en Emailjs. Deze hebben rond 30 tot 80 duizend downloads per week. Deze modules geven de mogelijkheid om met Nodejs alleen een email te verzenden vanaf je eigen server.
<br>
<br>
<br>

## Wat Gebruiken Wij?
<img src="http://nodemailer.com/nm_logo_200x136.png" width="100">
<br>
<br>
Voor dit project gebruiken wij Nodemailer omdat dit het de best gedocumenteerde module is van allemaal. Met wel 1 miljoen downloads per week, veel informatie en erg gebruiksvriendelijk is dit de beste optie. 
<br>
<br>
<br>

## Hoe Werkt Nodemailer?
### Transporter
Allereerst ga je een transporter aanmaken. Een transporter is eigenlijk het email account waarmee je de email vanaf gaat sturen. In het voorbeeld hieronder is Ethereal de email transporter.

```js
let transporter = nodemailer.createTransport({
    host: "smtp.ethereal.email",
    port: 587,
    secure: false,
    auth: {
      user: Gebruiker,
      pass: Wachtwoord,
    }
})
```
### Email Structuur
Daarna maak je een object aan met daarin de email opties. Bijvoorbeeld **from** is de is de emailgebruiker waarvan de email moet komen. **to** is de emailgebruiker waar de email heen gestuurd moet worden. **subject** is het onderwerp van de mail. Daarna heb je **text** en **html** sommige emailservices ondersteunen geen HTML als progressive enhancement word de text apart een keer meegegeven als HTML niet beschikbaar is.
```js
const emailStructure = {
   from: '"Fred Foo 👻" <foo@example.com>',
   to: "bar@example.com, baz@example.com",
   subject: "Hello ✔",
   text: "Hello world?",
   html: "<b>Hello world?</b>",
}
```

### Email Verzenden
Als laatst verzend je de email structuur via de transporter.
```js
transporter.sendMail(emailStructure)
```
<br>
<br>

## Hoe gebruiken wij Nodemailer?
Voor de transporter gebruiken wij de google gmail API. Hiervoor hebben wij een extra module nodig [googleapis](https://www.npmjs.com/package/googleapis).
Allereerst moet je je eigen google api keys en token als variabelen opslaan om te gebruiken in je oAuth2 authenticatie. De oAuth2 verifieerd je google account en maakt mogelijk om bijvoorbeeld een accestoken te genereren. 
```js
//google api keys en tokens
const clientId = JOUW_GOOGLE_CLIENT_ID
const clientSecret = JOUW_GOOGLE_CLIENT_SECRET
const redirectUrl = 'https://developers.google.com/oauthplayground'
const refreshToken = JOUW_GOOGLE_REFRESH_TOKEN

//oauth2 authenticatie
const oAuth2Client = new google.auth.OAuth2(clientId, clientSecret, redirectUrl)

oAuth2Client.setCredentials({refresh_token: refreshToken})
```
### Transporter
Daarna genereren wij een accestoken via de oAuth2Client en maken wij een transporter aan met daarin de gmail api credenties.
```js
let accessToken = await oAuth2Client.getAccessToken()

let transport = nodemailer.createTransport({
   service: 'gmail',
   auth: {
      type: 'OAuth2',
      user: 'JOUW_GMAIL_GEBRUIKER',
      clientId: clientId,
      clientSecret: clientSecret,
      refreshToken: refreshToken,
      accessToken: accessToken
   }
})            
```
### Email Structuur
In onze app worden de variabelen **fromMail**, **toMail** & **personalMsg** uit de router.post gehaald.
```js
let mailOptions = {
   form: fromMail,
   to: toMail,
   subject: 'Hallo vanaf gmail',
   text: personalMsg,
   html: '<h1>' + personalMsg + '</h1>',
}
```

### Email Verzenden
als laatst verzenden wij de **mailOptions** via de onze transporter, in dit geval de gmail api transporter. 
```js
let result = await transport.sendMail(mailOptions)
```
<br>
<br>

## Bronnen
**Openbase.** 10 Best Node.js Email API Libraries. (z.d.). Openbase.
https://openbase.com/categories/js/best-nodejs-email-api-libraries?orderBy=RECOMMENDED&
<br>
**Nodemailer** NODEMAILER. (z.d.) Nodemailer.
https://nodemailer.com/about/
