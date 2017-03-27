# Vaatimusmäärittely


## Sisällysluettelo

* [Asiakastarina](#johdatus)
* [Sidosryhmät ja profiilikuvaukset](https://github.com/laurivirtanen/ohjelmointisuunnittelu/wiki/1---Vaatimusm%C3%A4%C3%A4rittely#sidosryhm%C3%A4t-stakeholders-ja-profiilikuvaukset-profile-descriptions)
* [Asiakaspolku](https://github.com/laurivirtanen/ohjelmointisuunnittelu/wiki/1---Vaatimusm%C3%A4%C3%A4rittely#asiakaspolku-customer-journey)
* [Yleinen käyttötapaus](https://github.com/laurivirtanen/ohjelmointisuunnittelu/wiki/1---Vaatimusm%C3%A4%C3%A4rittely#yleiset-k%C3%A4ytt%C3%B6tapaukset-general-use-cases)
* [Yleiset toiminnalliset vaatimukset](#tuotteen-yleisi%C3%A4-vaatimuksia-ja-rajoituksia-general-requirements-and-restrictions)
* [Palvelu MockUp](https://github.com/laurivirtanen/ohjelmointisuunnittelu/wiki/1---Vaatimusm%C3%A4%C3%A4rittely#palvelu-mockup-prototyyppi)
* [Tärkeimmät ominaisuudet](https://github.com/laurivirtanen/ohjelmointisuunnittelu/wiki/1---Vaatimusm%C3%A4%C3%A4rittely#t%C3%A4rkeimm%C3%A4t-tunnistetut-ominaisuudet-features)
* [Testaus](https://github.com/laurivirtanen/ohjelmointisuunnittelu/wiki/1---Vaatimusm%C3%A4%C3%A4rittely#testitapaukset)
* [Lähteet](https://github.com/laurivirtanen/ohjelmointisuunnittelu/wiki/1---Vaatimusm%C3%A4%C3%A4rittely#testitapaukset)

## Johdatus 

Vaatimusmäärittelyn tekeminen ohjelmistosuunnittelu kurssia varten. 
Asiakas tilasi suunniteltavaksi arviointityökalun Ammattikorkeakoululle, joka pohjautuisi olemassa oleviin opinnäytetyö arviointikriteereihin. Siirtäen arviointimenetelmät tietokonejärjestelmään voidaan pakottaa kriteereiden käyttö. 

### Palvelukuvaus

Opinnäytetöiden arviointityökalu. Sovelluksen vaatimusmäärittelyn tekeminen joka mahdollistaisi yhtenäisemmän, nopeamman ja luotettavamman opinnäytetöiden arvioinnin siirtämällä kaiken mahdollisen sähköiseksi.

### Tilaaja

Saharinen Karo
Lehtori, Senior Lecturer
IT, Institute of Information Technology
Teknologia, School of Technology
etunimi.sukunimi@jamk.fi

### Toimittaja

Lauri Virtanen K8455


## Asiakastarina

Nasse Nalkuttaja hyväksyy opiskelijan opinnäytetyön arviointivaiheeseen. Hän kirjautuu arviointityökalu nettisivulle, lisää opiskelijan nimen ja sähköpostin, opinnäytetyön/linkin työhön, sekä opiskelijan antamien henkilöiden sähköposti osoitteet ja nimet.

Kun Nasse on lisännyt edellä mainitut henkilötiedot, arviointityökalu lähettää henkilökohtaisen nettiosoitteen sähköpostiin jokaiselle työn tuleville arvioijille(Opiskelija, vertaisopiskelija, Nasse Nalkuttaja itse, vertaisohjaaja sekä tilaaja). Tämän jälkeen Nasse avaa sähköpostistaan linkin arviointiin ja hyväksyy arviointinsa jonka jälkeen hän ei voi palata arvioimaan samaa työtä uudestaan.

## Sidosryhmät (Stakeholders) ja profiilikuvaukset (Profile descriptions)

![](http://i.imgur.com/5iWPxoB.png)


## Profiilikuvaukset
 
| Rooli | Nimi |
| :-:|:-:|
| Ohjaaja | [Herra Isoherra](https://github.com/laurivirtanen/ohjelmointisuunnittelu/wiki/2-Profiilikuvaukset#herra-isoherra) |
Vertaisohjaaja | [Nasse Nalkuttaja](https://github.com/laurivirtanen/ohjelmointisuunnittelu/wiki/2-Profiilikuvaukset#nasse-nalkuttaja)|
|Opiskelija |[Oliver Opiskelija](https://github.com/laurivirtanen/ohjelmointisuunnittelu/wiki/2-Profiilikuvaukset#oliver-opiskelija)|
|Opiskelija| [Pasi Antero](https://github.com/laurivirtanen/ohjelmointisuunnittelu/wiki/2-Profiilikuvaukset#pasi-antero)|
|Tilaaja|[Mr. Anderson](https://github.com/laurivirtanen/ohjelmointisuunnittelu/wiki/2-Profiilikuvaukset#mr-anderson)|
|Ulkopuolinen uhka|[Hacker Dude](https://github.com/laurivirtanen/ohjelmointisuunnittelu/wiki/2-Profiilikuvaukset#hacker-dude)|





## Asiakaspolku (Customer Journey)

Nasse Nalkuttaja on hyväksynyt opiskelijan opinnäytetyön arviointivaiheeseen ja ohjaaja Nasse lisää työn arviointityökaluun. Työ lisätään arviointityökalun tietokantaan, jonka jälkeen arviointityökalu lähettä kaikille työhön liitetyille arvioijille sähköpostin(myös ohjaaja Nasselle). Tämän jälkeen Nasse avaa sähköpostista linkin kyseisen työn arviointiin, antaa arvostelunsa ja palauttaa sen joka poistaa kyseisen linkin poissaolon. 

Kun kaikki 5 arvostelua on annettu arviointityökalu lähettää kyseisen työn arvostelulautakunnalle joka antaa viimeisen arvostelun työlle jonka jälkeen työ arvioineen lisätään työkalun tietokantaan

[![](http://i.imgur.com/470biuh.png)](http://i.imgur.com/470biuh.png)


--


## Yleiset käyttötapaukset (General Use Cases)

![](http://i.imgur.com/1iWFxKV.png)

### Use Case 1 & 2 

| UC ID | Kuvaus |
|:-:|:-:|
|[UC1](https://github.com/laurivirtanen/ohjelmointisuunnittelu/wiki/3.1-Use-Case)|Arvioija huomaa sähköpostistaan, että on saanut opinnäytetyön arvioitavaksi. Hän menee sähköpostista tulleeseen linkkiin JAMKin arviointityökaluun ja arvioi joko ennalta luetun opinnäytetyön tai lukee opinnäytetyön arviointityökalun sisällä olleesta linkistä jonka jälkeen hän arvioi opinnäytetyön. |
|[UC2](https://github.com/laurivirtanen/ohjelmointisuunnittelu/wiki/3.2-Use-Case-2)|Ohjaaja lisää uuden opinnäytetyön arvioitavaksi.|




## Palveluun liittyvät toiminnalliset  vaatimukset (Functional Requirements).

| **Id**| **Toiminnalliset vaatimukset** | 
|:-:|:-:|
| TV01 | Ohjaajien pitää pystyä muokkaamaan arvioijien tietoja jälkikäteen |  
| TV02 | Arviointisivu pitää lähettää kaikille arvioijille samanaikaisesti |  
| TV03 | Opiskelijan ja opettajien arviointia ei voi lähettää, jos joku kenttä on jätetty tyhjäksi |  
| TV04 | Ohjaaja on annettava kaikkien arvioijien tiedot kun työ lisätään | 
| TV05 |  Opiskelijoiden ja opettajien tiedot on löydyttävä koulun tietokannasta | 
| TV06 |  Työn pitää olla luettavissa arviointityökalussa |  
| TV07 |  Arviointityökalu ei voi ottaa kuin 5 arviointia(Opiskelija, vertaisopiskelija, 1. opettaja vertaisope ja työnantaja) | 
| TV08 | Täytyy olla nähtävissä monta arviointia on tehty |
| TV09 | Työnantajan arviointityökalu pitää olla yksinkertaisempi kuin muiden | 
| TV10 |  Arvosana merkataan opinnäytetöiden tietokantaan, josta opintotoimisto arvostelee lopullisesti | 


## Palveluun liittyvät ei-toiminnalliset vaatimukset (Non Functional Requirements)

| **Id**| **Ei toiminnalliset vaatimukset** | 
|:-:|:-:|
| ET01 | Sivu on oltava vähintään suomeksi ja englanniksi | 
| ET02 |  Toimii sulavasti vanhemmallakin laitteella |
| ET03 |  Toimii sulavasti hitailla nettiyhteyksillä |
| ET04 |  Näyttää ammattimaiselta sivulta |
| ET05 |  Yksinkertainen käyttöliittymä | 
| ET06 |  Skaalautuvuus mobiililaitteille |
| ET07 |  Piilotettu versionhallinta tiedoista | 
| ET08 |  Tekee jokaiselle arvioijalle uniikit osoitteet heidän arvostelusivulle |
| ET09 | Tallentaa keskeneräisen arvostelun 5 sekunnin välein | 

## Palvelu MockUp-prototyyppi

MockUppi ohjaajan näkökulmasta. Työn lisäämisestä arviointisivulle ja arviointien etenemisestä.
[![](http://i.imgur.com/Qn7EyhJ.png)](https://www.fluidui.com/editor/live/preview/p_7nvpwuOAOeEqhcN18CwH1dDVJeyZLA45.1489324915856)




## Tärkeimmät tunnistetut ominaisuudet (Features)

| ID | Ominaisuus |
| :-: | :-: | 
| [Ominaisuus 1](https://github.com/laurivirtanen/ohjelmointisuunnittelu/wiki/Ominaisuus-1) | Uuden opinnäytetyön lisääminen | 
| [Ominaisuus 2](https://github.com/laurivirtanen/ohjelmointisuunnittelu/wiki/Ominaisuus-2) | Opinnäytetyön arviointien tilanne | 
|[Ominaisuus 3](https://github.com/laurivirtanen/ohjelmointisuunnittelu/wiki/4.3-Ominaisuus-3)| Arvioinnin tekeminen|

## Testitapaukset

| Testitapaus ID | Testitapauksen kuvaus |
| :-: | :-: |
| TC1 | [Testitapaus arvioinityökalun sähköpostin lähettämisestä](https://github.com/laurivirtanen/ohjelmointisuunnittelu/wiki/5.1-TestCase-1) | 
| TC2 | [Testitapaus uuden työn lisäämisestä](https://github.com/laurivirtanen/ohjelmointisuunnittelu/wiki/5.2-TestCase-2) | 
|TC3|[Tilaajan yksinkertaisempi arviointisivu](https://github.com/laurivirtanen/ohjelmointisuunnittelu/wiki/5.3-Test-Case-3)|
|TC4|[Tallentaa keskeneräisen arvostelun](https://github.com/laurivirtanen/ohjelmointisuunnittelu/wiki/5.4-Test-Case-4)|
|TC5|[Piilotettu versionhallinta](https://github.com/laurivirtanen/ohjelmointisuunnittelu/wiki/5.5-Test-Case-5)|



### Dokumentit, standardit ja lähteet

*Lähteet*

| ID | Lähde | Kuvaus | Linkki | 
|:-:|:-:|:-:|:-:| 
| Id0 | Wikipedia | Vaatimusmäärittely |   https://fi.wikipedia.org/wiki/Ohjelmiston_vaatimusm%C3%A4%C3%A4rittely | 
| Id1 | Github | Kurssin Github | https://github.com/JAMK-IT/TTOS0100-Ohjelmistosuunnittelu-ja-testaus |


