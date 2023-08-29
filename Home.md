# Node-asennus
Node.js asennetaan osoitteesta https://nodejs.org/en/download. Tuotantoympäristössä kannattaa käyttää uusinta LTS-versiota.
# Globaalit kirjastot
Sovelluskehityksen aikana kannattaa ajaa sovellus **nodemon**-komennon avulla. Se käynnistää palvelimen aina, kun sovelluskoodi tallennetaan. Asennus tehdään globaalisti, jolloin nodemon-komento on käytettävissä kaikissa projekteissa, eikä sitä tarvitse asentaa eriksenn jokaiseen projektiin. Asennus tehdään komennolla `npm install nodemon -g` 
# Uuden projektin alkutyöt
Github-repositorioon ei talleneta sovelluksen vaatimia asennettavia kirjastoja. Jotta muut voivat rakentaa sovelluksen oikeita kirjastoja hyödyntämällä luodaan tiedosto `package.json`, jossa on tarvittavat sovelluksen ja sen käyttämien kirjastojen tiedot. Se luodaan komennolla `npm init`. Komento kysyy käyttäjältä joitakin tietoja sovelluksesta, kunten versionumeron ja repositorien osoitteen. Kysymyksiin voi antaa haluamsa vastauksen tai hyväksyä oletusarvot `Enter`-näppäimellä.
Jos sovellus käyttää asennettavia (ulkoisia) kirjastoja, ne asennetaan **npm**-reporitoriosta komenolla `npm install kirjaston-nimi`. Install komennon voi lyhentää `i`-kirjaimella.
## Express ja Express handlebars
Harjoitukssa luodaan palvelin, joka käyttää **Express**-palvelinkirjastoa ja mallineiden moottorina toimii **Express Handlebars**-kirjastoa.
Ne asennetaan heti projektin alussa: 
`npm install express`
`npm install express-handlebars`

Projektia varten luodaan hakemistorakenne:
* `public`-hakemisto projektin (repositorion) juurihakemistoon
* `public`-hakemiston alle hakemistot: `css`, `javascript`, `images` ja `icons`
* `views`-hakemisto projektin juurihakemistoon
* `views`-hakemiston alle `layouts`-hakemisto

Jos käytetään kirjastoten oletusmäärityksiä, luodaan `layouts`-hakemistoon tiedosto `main.handlebars`, johon talletaan sivujen yhteiset ominaisuude (head). `Views`-hakemistoon luodaan varsinaiset sivut, joiden tiedostotyypiksi annetaan `handlebars`.
