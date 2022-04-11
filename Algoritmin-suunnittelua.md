Versio 16.3.2022
## Kaksivaiheinen algoritmi
* Luodaan ensimmäinen ryhmäjako (sattumanvaraisesti?)
* Vaihe 1: Tarkistetaan päteekö valitut pakolliset kriteerit
* Jos ei päde ryhmäjako hylätään ja tehdään uusi
* Vaihe 2: Pisteytetään ryhmäjako valittujen optimointikriteerien avulla. 
* Jos ryhmäjako on parempi kuin tähän mennessä tunnetut uusi jako asetetaan kärkipaikalle
* Käydään mahdolliset ryhmäjaot läpi riittävän tehokkaalla menetelmällä, että 100 ilmoittautuneille löytyy hyvä ryhmäjako kohtuullisessa ajassa. 

## Pakolliset kriteerit
Pakollisia kriteerejä voisi olla, että ryhmän jäsenillä on yksi yhteinen ohjelmointikieli ja että ehdotettu aloitustilaisuus sopii kaikille ryhmän jäsenille. 

Voisi pitää riittävänä, että yhden kysymyksen kohdalla voidaan valita 1kpl yhteisiä vastauksia pakolliseksi kriteeriksi. Ohjaajan käyttöliittymässä tämä voisi olla ruksi. Mahdollisesti on erikoistapauksia, jossa halutaan vaatia vähintään kaksi yhteistä vastausta. Käyttöliittymässä tämä olisi numero. Tämä on ehkä vähemmän intuitiivinen, ja on vaikea keksiä oikeasti tilannetta, missä yksi yhteinen vastaus per kysymys ei riittäisi pakollisena kriteerinä. 

Ryhmän vähimmäiskoko ja enimmäiskoko voisi myös olla pakollinen kriteeri. Vaihtoehtoisesti valitaan kuten tällä hetkellä ihannekoko, josta sallitaan plusmiinus yksi. 

## Optimointikriteerit
Kun pakollisten kriteerien täyttäviä ryhmäjakoja on enemmän kuin yksi voidaan näiden keskuudesta valita paras optimointikriteerien avulla. Normaalisti tämä on aikatauluun merkittyjen työtuntien optimointia ryhmän kesken. 

Aluksi voisi pitää riittävänä, että optimoinnissa käytetään ainoastaan aikataulua. Lisäksi voisi optimoida pakollisiksi kriteerien ulkopuolelle jätettyjen vastausten perusteella, sekä pakollisiksi kriteereiksi valittujen kysymysten ylijäävien vastausten perusteella.  

## Käyttöliittymä
Opettajan käyttöliittymää laajennetaan niin, että ryhmäjakoa laatiessaan voi valita pakolliset kriteerit ja optimointikriteerit. Jos optimointikriteerejä on useita voisi niiden väliset painotukset tehdä säädettäviksi. 

Sovellus raportoi opettajalle algoritmin toiminnasta ja saavutetusta ryhmäjaosta kertovia hyödyllisiä tietoa. Mahdollisuus siirtää opiskelijoita manuaalisesti ryhmien välillä säilytetään. 

## Toteutustapa
Ryhmiinjakoalgoritmi suunnitellaan toteutettavaksi omana erillisenä palveluna (omassa docker kontissa pyöritettäväksi?). Vanha algoritmi pysyy käytössä niin kauan kuin on tarve. 

Uuden algoritmin MVP on tilanne, kun se on parempi kuin vanha algoritmi

## Keskusteltavaa
* Kokonaisuus, onko ok?
* Pakolliset kriteerit: valittavissa pakolliseksi yksi yhteinen vastaus per kysymys vai löytyykö käyttötilanteita, jossa halutaan enemmän kuin yksi?
* Optimointikriteerit: Mitä parametreja käytetään ja mikä on totetuttamisen tärkeysjärjestys? Aikataulujen mukaan optimointi tärkein? 
* Toteutustapa ja tuotantoon vienti. Oma docker kontti vai osa nykyistä palvelua?
