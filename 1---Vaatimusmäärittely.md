# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](#johdatus)
* [Sidosryhmät ja profiilikuvaukset]()
* [Sidosryhmäkuva]()
* [Asiakaspolku](#asiakaspolku-customer-journey)
* [Yleinen käyttötapaus]()
* [Yleiset toiminnalliset vaatimukset](#tuotteen-yleisi%C3%A4-vaatimuksia-ja-rajoituksia-general-requirements-and-restrictions)
* [Yleiset ei-toiminnalliset vaatimukset]()
* [Palvelu MockUp]()
* [Tärkeimmät ominaisuudet]()
* [Julkaisun suunnitelma]()
* [Palvelun/ohjelmiston arkkitehtuuri]()
* [Testaus ja laadunvarmistus]()
* [Lähteet]()

## Johdatus 

Vaatimusmäärittelyn tekeminen ohjelmistosuunnittelu kurssia varten. 
Asiakas tilasi suunniteltavaksi arviointityökalun Ammattikorkeakoululle, joka pohjautuisi olemassa oleviin opinnäytetyö arviointikriteereihin. Siirtäen arviointimenetelmät tietokonejärjestelmään voidaan pakottaa kriteereiden käyttö. 

### Palvelukuvaus

Opinnäytetöiden arviointityökalu. Sovelluksen vaatimusmäärittelyn tekeminen joka mahdollistaisi yhtenäisemmän, nopeamman ja luotettavamman opinnäytetöiden arvioinnin siirtämällä kaiken mahdollisen sähköiseksi.

### Tilaaja

Tilaaja on Karo Saharinen 

### Toimittaja

Lauri Virtanen K8455


## Asiakastarina

Osmo Ohjaaja hyväksyy opiskelijan opinnäytetyön arviointivaiheeseen. Hän kirjautuu arviointityökalu nettisivulle, lisää opiskelijan nimen ja sähköpostin, opinnäytetyön/linkin työhön, sekä opiskelijan antamien henkilöiden sähköposti osoitteet ja nimet. Kun Osmo on lisännyt edellä mainitut henkilötiedot, arviointityökalu lähettää henkilökohtaisen nettiosoitteen sähköpostiin jokaiselle työn tuleville arvioijille(Opiskelija, vertaisopiskelija, Osmo Ohjaaja itse, vertaisohjaaja sekä tilaaja). Tämän jälkeen Osmo avaa sähköpostistaan linkin arviointiin ja hyväksyy arviointinsa jonka jälkeen hän ei voi palata arvioimaan samaa työtä uudestaan.

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)
--
![](http://i.imgur.com/5iWPxoB.png)

#[Profiilikuvaukset](https://github.com/laurivirtanen/ohjelmointisuunnittelu/wiki/Profiilikuvaukset)


--
## Asiakaspolku (Customer Journey)

Nasse Nalkuttaja on hyväksynyt opiskelijan opinnäytetyön arviointivaiheeseen ja ohjaaja Nasse lisää työn arviointityökaluun. Työ lisätään arviointityökalun tietokantaan, jonka jälkeen arviointityökalu lähettä kaikille työhön liitetyille arvioijille sähköpostin(myös ohjaaja Nasselle). Tämän jälkeen Nasse avaa sähköpostista linkin kyseisen työn arviointiin, antaa arvostelunsa ja palauttaa sen joka poistaa kyseisen linkin poissaolon. 

Kun kaikki 5 arvostelua on annettu arviointityökalu lähettää kyseisen työn arvostelulautakunnalle joka antaa viimeisen arvostelun työlle jonka jälkeen työ arvioineen lisätään työkalun tietokantaan

![](http://i.imgur.com/470biuh.png)

--

## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)


--

## Yleiset käyttötapaukset (General Use Cases)

--



## Palveluun liittyvät toiminnalliset vaatimukset (Functional Requirements)

--

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| GENREQ001 | Vaatimus | Opiskelijan pitää pystyä muokkaamaan arvioijien tietoja jälkikäteen | Kuka vastaa | 
| GENREQ002 | Vaatimus | Sivu pitää lähettää kaikille arvioijille samanaikaisesti | Kuka vastaa | 
| GENREQ003 | Vaatimus | Työnantajan arviointityökalu pitää olla yksinkertaisempi kuin muiden | Kuka vastaa | 
| GENREQ004 | Vaatimus | Opiskelijan ja opettajien arviointia ei voi lähettää, jos joku kenttä on jätetty tyhjäksi | Kuka vastaa | 
| GENREQ005 | Vaatimus | Opiskelijan on annettava arvioijien tiedot | Opiskelija | 
| GENREQ006 | Vaatimus | Opiskelijoiden ja opettajien tiedot on löydyttävä koulun tietokannasta | Opiskelija | 
| GENREQ007 | Vaatimus | Työn pitää olla luettavissa arviointityökalussa | Kuka vastaa | 
| GENREQ008 | Vaatimus | Arviointityökalu ei voi ottaa kuin 5 arviointia(Opiskelija, vertaisopiskelija, 1. opettaja vertaisope ja työnantaja) | Kuka vastaa | 
| GENREQ009 | Vaatimus | Täytyy olla nähtävissä että on tehty ja palautettu arviointi kyseiseen työhön | Kuka vastaa | 
| GENREQ010 | Vaatimus | Työnantajan arviointityökalu pitää olla yksinkertaisempi kuin muiden | Kuka vastaa | 
| GENREQ011 | Vaatimus | Arvosana merkataan opinnäytetöiden tietokantaan josta opintotoimisto hyväksyy/hylkää | Kuka vastaa | 
| REQ00x | Vaatimus? | Sivu on oltava vähintään suomeksi ja englanniksi | Kuka vastaa | 
| REQ00x | Vaatimus? | Lagi pysyy alle X(MUUTA)ms hitaillakin yhteyksillä | Kuka vastaa | 
| REQ00x | Vaatimus? | Toimii sulavasti vanhemmallakin laitteella | Kuka vastaa | 
| REQ00x | Vaatimus? | Piilotettu versionhallinta tiedoista | Kuka vastaa | 
| REQ001 | Vaatimus? | Näyttää ammattimaiselta sivulta| Kuka vastaa | 
| REQ002 | Vaatimus? | Helppo käyttää | Kuka vastaa | 
| REQ003 | Vaatimus? | Skaalautuvuus mobiililaitteille | Kuka vastaa | 


## Palvelu MockUp-prototyyppi
--

[![](http://i.imgur.com/Qn7EyhJ.png)](https://www.fluidui.com/editor/live/preview/p_7nvpwuOAOeEqhcN18CwH1dDVJeyZLA45.1488545431194)


## Tärkeimmät tunnistetut ominaisuudet (Features)

--

| Ominaisuus | Prioriteetti | Muuta |
| :-: | :-: | :-: |
| [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 5](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 6](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| [Ominaisuus 7](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |



## Julkaisun suunnitelma
--
| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


### Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )
--


# Arkkitehtuuriin/teknologiaan liityvät vaatimukset
--
### Ylläpito (Maintenance)
--
| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Yllläpito | Kuka vastaa | 
| REQ00x | Vaatimus? | Tekninen | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ00x | Vaatimus? | Käytettävyys | Kuka vastaa | 

### Yleinen tietokantakuvaus (Database ER-diagram)

ER-kaavio

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Testauksen vaatimukset (Testing requirements)

### Testattavuus

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Testattavuus | Kuka vastaa | 



# Tunnistetut riskit ja testikohteet

  * Riski -> Testaustarve
  * Vaatimus -> Testaustarve



### Dokumentit, standardit ja lähteet

--


*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely
- | 
| - | -  | - | 
| - | -  | - | 
| - | -  | - | 

