Wat het is?
wat doet het?
Hoe je het toegepast?

## Email modules
Voor Nodejs zijn er verschillende modules te downloaden waarmee je e-mails kan verzenden. De meeste bekende is Nodemailer met wel 1 miljoen downloads per week. Minder bekende en gebruikte modules zijn Sendmail, Postmark, Imap en Emailjs. Deze hebben rond 30 tot 80 duizend downloads per week. Deze modules geven de mogelijkheid om met Nodejs alleen een email te verzenden vanaf je eigen server.
<br>
<br>
<br>
<br>
<img src="http://nodemailer.com/nm_logo_200x136.png" width="100">
## Wat gebruiken wij?
Voor dit project gebruiken wij Nodemailer omdat dit het de best gedocumenteerde module is van allemaal. Met wel 1 miljoen downloads per week, veel informatie en erg gebruiksvriendelijk is dit de beste optie. 
<br>
<br>
<br>
<br>
## Hoe werkt Nodemailer?
Hieronder is een voorbeeld te zien.

```js
let transporter = nodemailer.createTransport({
    host: "smtp.ethereal.email",
    port: 587,
    secure: false, // true for 465, false for other ports
    auth: {
      user: testAccount.user, // generated ethereal user
      pass: testAccount.pass, // generated ethereal password
    },
});
```

## Bronnen
**Openbase.** 10 Best Node.js Email API Libraries. (z.d.). Openbase.
https://openbase.com/categories/js/best-nodejs-email-api-libraries?orderBy=RECOMMENDED&
