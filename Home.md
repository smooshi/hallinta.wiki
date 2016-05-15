<h2>Käyttötarkoitus:</h2>

Hallintajärjestelmä kaverille, tarkoituksena on korvata paisunutta Excel taulukkoa tälläisellä nettijärjestelmällä. Kaveri on juuri aloittanut ravintola-alan kassajärjestelmien myynnin ja haluaa koota asiakas- ja laitetietoja yhteen paikkaan. Juteltiin ja juonittiin millasia tauluja suurinpiirtein tarvittaisiin ja koodasin tälläisen.

<h2>Datamalli:</h2>

![](https://github.com/smooshi/hallinta/blob/master/hallinta_db.png?raw=true)

Isompi kuva jos avaa kuvan eri ikkunaan!

Kaikilla isommilla asioilla on "tyyppejä" kaverin toiveesta, esim. Ravintoloilla on tyyppi, joka on nimi ja kuvaus. Kaikki ravintolat ovat jotain tyyppiä. CompanyType, RestaurantType, DeviceType, etc.

Yrityksillä on ravintoloita, koska joskus ravintoloita ei laskuteta vaan laskutetaan useita ravintoloita omistavia yrityksiä. "Customer" on tällä hetkellä vähän epävarma taulu, joka olisi ehkä parempi poistaa/miettiä "agreement" tauluun sopivaksi. Sen on tarkoitus kuvata tämän hetkisiä ravintoloita jotka ovat asiakkaita ja näyttää asiakkuuden keston.

Agreement on tietokannan isoin hässäkkä. Agreement, tästä eteenpäin Sopimus, on yhden ravintolan kanssa tehtävä asiakkuussopimus johon liittyy joko ohjelmiston myynti (esim. kassa- tai varastojärjestelmä) tai jonkinlaista laitteistoa (tabletteja, servereitä...). Laitteisto tarvitsee identifiereitä, jotta tiedetään mikä serveri on missäkin jne. 

<h2>Testausperiaate:</h2>

Testaus ei onnistu ihan sillai kun toivoisi. Testaus on lähinnä capybaran selainseikkailu + controllerien rspec-standarditestit ja vähän model testausta. Tietokoneella sain lopulta jonkun järkevän testikattavuuden monien ongelmien jälkeen. Nyt ne riippuvat siitä että db:reset/db:seedaus tehdään testissä ja, että aloituskieli on suomi (koska siellä on click_on("Muokkaa") yms.). Travisilla tämä ei tietenkään toimi koska valmiiksi generoituja testejä on paljon ja monet feilaavat ja lisäksi jotain selainseikkailussa hajoaa + jotain muuta. Travis siis näyttää failurea.