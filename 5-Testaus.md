### Testitapaus ID  : TC1

  * Testitapauksen suunnittelija: Lauri Virtanen
  * Testitapauksen hyväksyjä: xx
  * Luontipvm : 26.03.2017

### Päivityshistoria

* versio 0.1 - 26.03.2017 - Lasse Mortensen - testitapaus luotu

### Testitapauksen kuvaus

Testitapaus uuden opinnäytetyön lisäämisen arviointiin

### Lähde testille

Testitapaus pohjautuu [Ominaisuus 2](https://github.com/laurivirtanen/ohjelmointisuunnittelu/wiki/4.1-Ominaisuus-1)

### Alkutilanne (Pre-state): 

Ohjaajan on pitänyt vastaanottaa valmis työ ja viiden arvioijan yhteystiedot ja hänen tulee olla kirjautunut sisälle arviointityökaluun.

### Testiaskeleet (Test Steps)

| Askel | Odotettu tulos|
| :-: | :-: | 
| 1. Ohjaaja lisää opinnäytetyön tekijän yhteystiedot ml. linkin opinnäytetyöhön  | Näyttää OK merkkiä, että olivat oikeassa muodossa | 
| 2. Lisää arvioijien yhteystiedot  | Näyttää OK merkkiä, että olivat oikeassa muodossa | 
| 3. Ohjaaja painaa nappia jolla vahvistetaan työn ja arvioijien lisäys | Arviointityökalu kiittää työn lisäämisestä ja lähettää sähköpostin arviointiin kaikille henkilöille  | 


### Huomioitava testin aikana

* Pitää verrata löytyykö opiskelija jonka työ lisätään koulun tietokannasta, eikä hänellä ole toista opinnäytetyötä arvioinnissa.
* Pitää tarkistaa lähettääkö arviointityökalu henkilökohtaisen linkin kaikkien sähköpostiin
* Testin pitää ilmoittaa jos yhteystiedot esim. Sähköposti on väärässä muodossa

### Testin lopputilanne (End-State)

Lopputilanteessa arviointityökaluun on tullut uusi arviointia kaipaava työ ja lisätyille henkilöille on lähtenyt henkilökohtaiset arviointilinkit sähköpostiin.

### Testin "tuomio"/tulos (Pass/Fail Criteria):

* PASS: Työ löytyy arviointityökalusta ja arvioijilla on linkit sähköpostissa
* FAIL: Sähköpostit eivät ole lähteneet tai henkilölle joka ei löydy koulun tietokannasta on lisätty työ arvioitavaksi.
