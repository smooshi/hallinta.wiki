<h2>Käyttötarkoitus:</h2>

Hallintajärjestelmä kaverille, tarkoituksena on korvata paisunutta Excel taulukkoa tälläisellä nettijärjestelmällä. Kaveri on juuri aloittanut ravintola-alan kassajärjestelmien myynnin ja haluaa koota asiakas- ja laitetietoja yhteen paikkaan. Juteltiin ja juonittiin millasia tauluja suurinpiirtein tarvittaisiin ja koodasin tälläisen.

<h2>Datamalli:</h2>

![](https://github.com/smooshi/hallinta/blob/master/hallinta_db.png?raw=true)

Kaikilla isommilla asioilla on "tyyppejä" kaverin toiveesta, esim. Ravintoloilla on tyyppi, joka on nimi ja kuvaus. Kaikki ravintolat ovat jotain tyyppiä. CompanyType, RestaurantType, DeviceType, etc.

<h2>Testausperiaate:</h2>

Testaus ei onnistu ihan sillai kun toivoisi. Testaus on lähinnä capybaran selainseikkailu + controllerien rspec-standarditestit ja vähän model testausta. Tietokoneella sain lopulta testikattavuuden ~93% monien ongelmien jälkeen. Nyt ne riippuvat siitä että db:reset/db:seedaus tehdään testissä ja, että aloituskieli on suomi (koska siellä on click_on("Muokkaa") yms.). Travisilla tämä ei tietenkään toimi ollenkaan syystä ??? ja siksi travisin coverage on matala ja se ei toki myöskään ole Passing.