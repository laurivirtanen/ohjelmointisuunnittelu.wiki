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

Vaatimusmäärittelyn tekeminen ohjelmistosuunnittelu kurssia varten. Asiakas tilasi suunniteltavaksi arviointityökalun Ammattikorkeakoululle, joka pohjautuisi olemassa oleviin opinnäytetyö arviointikriteereihin. Siirtäen arviointimenetelmät tietokonejärjestelmään voidaan pakottaa kriteereiden käyttö. 

--


### Palvelukuvaus

Kun Opiskelija lähettää viimeisen version opinnäytetyöstään arvioitavaksi, lähtee neljälle, (1. ohjaaja, 2. ohjaaja, vertaisopiskelija ja tilaaja/työnantaja) muulle ihmisille sähköposti linkki hänen työhönsä. Kun kaikki arvioijat, mukaanlukien opiskelija itse, on arvioinut työn. Lisätään työ arvioitujen töiden listalle, josta opintotoimiston ryhmä hyväksyy/hylkää työn. 

--

## Asiakastarina

Opinnäytetyön viimeinen versio lähetetään arviointityökaluun. Opiskelija valitsee neljä sähköpostia joille menee uniikit linkit kyseiseen työhön, opiskelijalla pysyy kokoajan mahdollisuus muokata arvioitavia henkilöitä yhteistyössä jommakumman ohjaajan kanssa, jos hän ei ole palauttanut arvosanaa. Opiskelija ei näe annettuja arvosanoja, eikä pääse tekemään muuta kuin arvioimaan työn. Hän saa tiedon kun kaikki arvioijat ovat arvioineet työn ja keskiarvon sen hetkisestä arvioinnista. Sen jälkeen työ lähetetään lautakunnalle loppuarviointiin jossa työ saattaa vielä muuttaa arvosanaa.

--

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)


![](http://i.imgur.com/lKl34EV.png)

#[Profiilikuvaukset](https://github.com/laurivirtanen/ohjelmointisuunnittelu/wiki/Profiilikuvaukset)


--
## Asiakaspolku (Customer Journey)

![](https://i.imgur.com/wTQNc72.png)

--

## Tuotteen yleisiä vaatimuksia ja rajoituksia (General Requirements and restrictions)

--


| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Vaatimus? | Sivu on oltava vähintään suomeksi ja englanniksi | Kuka vastaa | 
| REQ002 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ003 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ004 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 
| REQ005 | Vaatimus? | Mikä osa-alue | Kuka vastaa | 


## Yleiset käyttötapaukset (General Use Cases)

--

![](https://openclipart.org/image/800px/svg_to_png/28058/cfry-Use-Case.png&disposition=attachment)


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



## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

--

### Suorituskyky? (Performance)

--

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Lagi pysyy alle X(MUUTA)ms hitaillakin yhteyksillä | Kuka vastaa | 
| REQ00x | Vaatimus? | Toimii sulavasti vanhemmallakin laitteella | Kuka vastaa | 
| REQ00x | Vaatimus? | Suorituskyky | Kuka vastaa | 

### Luotettavuus?

--
| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Piilotettu versionhallinta tiedoista | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 
| REQ00x | Vaatimus? | Luotettavuus | Kuka vastaa | 


### Tietoturva?

--

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 
| REQ00x | Vaatimus? | Tietoturva | Kuka vastaa | 

### Käytettävyys

--

| Id | Vaatimuksen kuvaus | kategoria | Vastuullinen |
|:-:|:-:|:-:|:-:|
| REQ001 | Vaatimus? | Näyttää ammattimaiselta sivulta| Kuka vastaa | 
| REQ002 | Vaatimus? | Helppo käyttää | Kuka vastaa | 
| REQ003 | Vaatimus? | Skaalautuvuus mobiililaitteille | Kuka vastaa | 
| REQ004 | Vaatimus? | Käytettävyys | Kuka vastaa | 
| REQ005 | Vaatimus? | Käytettävyys | Kuka vastaa | 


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

| Aika + Ominaisuuus | Kuvaus | Vastuu | Prioriteetti |
|:-:|:-:|:-:|:-:|
| 1.1.201x [Ominaisuus 1](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 1.4.201x [Ominaisuus 2](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 15.4.201x [Ominaisuus 3](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |
| 5.5.201x [Ominaisuus 4](https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus/blob/master/pohja-ominaisuuskuvaus.md) | | |


# Palvelun/ohjelmiston arkkitehtuuri 

### Yleinen sijoittelunäkymä (Deployment diagram )

![](https://openclipart.org/image/800px/svg_to_png/17266/berteh-flow-diagram-symbols.png&disposition=attachment)


# Arkkitehtuuriin/teknologiaan liityvät vaatimukset

### Ylläpito (Maintenance)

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

