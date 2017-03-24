### Testitapaus ID  : TC1

  * Testitapauksen suunnittelija: Lauri Virtanen
  * Testitapauksen hyväksyjä: xx
  * Luontipvm : 26.03.2017

### Päivityshistoria

* versio 0.1 - 26.03.2017 - Lasse Mortensen - testitapaus luotu

### Testitapauksen kuvaus

Testitapaus arviointityökalun sähköpostin lähettämisestä arvioijille

### Lähde testille

Testitapaus pohjautuu työn lisäämisen ominaisuuteen. [Ominaisuus 1](https://github.com/laurivirtanen/ohjelmointisuunnittelu/wiki/4.1-Ominaisuus-1).

### Alkutilanne (Pre-state): 

Ohjaajan on pitänyt vastaanottaa valmis työ ja viiden arvioijan yhteystiedot ja hänen tulee olla kirjautunut sisälle arviointityökaluun.

### Testiaskeleet (Test Steps)

| Askel | Odotettu tulos|
| :-: | :-: | 
| 1. Lisää viiden arvioijan yhteystiedot  | Näyttää OK merkkiä, että olivat oikeassa muodossa | 
| 2. Ohjaaja painaa nappia jolla vahvistetaan työn ja arvioijien lisäys | Arviointityökalu kiittää työn lisäämisestä ja lähettää sähköpostin arviointiin kaikille henkilöille  | 


### Huomioitava testin aikana

* Pitää tarkistaa lähettääkö arviointityökalu henkilökohtaisen linkin kaikkien sähköpostiin
* Testin pitää ilmoittaa jos yhteystiedot esim. Sähköposti on väärässä muodossa
* Lähtivätkö sähköpostit samanaikaisesti

### Testin lopputilanne (End-State)

Viidelle arvioijalle on lähtenyt sähköposti joka sisältää henkilökohtaisen arviointilinkin

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Työkalu on lähettänyt onnistuneesti viisi sähköpostia ohjaajan lisäämiin sähköposteihin ja kyseisissä sähköposteissa on henkilökohtaiset arviointilinkit
* FAIL: Sähköpostit eivät ole lähteneet/Sähköpostit ovat identtiset/Sähköpostissa oleva arviointilinkki ei ole toiminnassa
