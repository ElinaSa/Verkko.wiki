# Verkkomallit
Tietoliikenteessä käytetään useita erilaisia standardeja määrittelemään sitä, missä muodossa dataa pitää lähettää ja vastaanottaa. Kansainvälisellä standardointijärjestö ISO:lla (International Standardisation Organisation) on ns. viitemalli (reference model), johon viitataan kun halutaan kuvata verkkojen ja ohjelmistojen toimintaa. Perustavoitteena on modulaarinen rakenne, jossa sovelluksen eri osat hoitavat tarkasti rajattuja toimintoja puuttumatta toisen osan toimintoihin. Menetelmästä käytetään nimitystä **kapselointi** (encapsulation).

## OSI-malli
ISO:n OSI-malli (Open Systems Interconnection Reference Model) suunniteltiin alun perin standardiksi, mutta käytännössä se on viitekehys toimintojen kuvaamiseen. OSI-malli koostuu 7 kerroksesta, joista kukin hoitaa yhden tehtävän. TCP/IP ei ole mallin mukainen, mutta useimmissa dokumenteissa viitataan vastaaviin OSI-kerrosten numeroihin, jolloin niiden summittaisesta osaamista on hyötyä.

| Numero | Englanti | Suomi | Tehtävät | Laite |
|---|---|---|---|---|
7 | Application | Sovellus | Varsinaiset ohjelmiston toiminnot | Tietokone
6 | Presentation | Esitystapa | Koodijärjestelmät, pakkaus ja salaus | Tietokone
5 | Session | Istunto | Kirjautuminen ja käyttäjähallinta | Tietokone
4 | Transport | Kuljetus | Miten datavirta pilkotaan lähetysyksiköiksi | Tietokone
3 | Network | Verkko | Miten reititys ja liikenteen priorisointi hoidetaan | Reititin
2 | Datalink | Siirtoyhteys | Lähiverkkoliikenteen kehysten muodostus | Kytkin ja verkkokortit / tukiasemat
1 | Physical | Fyysinen | Kaapelit, liittimet ja sähköiset arvot | Yleiskaapelointi (EN50173 standardi)

# TPC/IP -malli

TCP/IP-sovelluksissa ei ole tehty selkeää jakoa sovelluksen, esitystavan ja istunnon välillä, vaan ohjelmoija saa ratkaista asiat haluamallaan tavalla. Käytännössä OSI-mallin ajatukset näkyvät useimmissa käytännön ratkaisuissa.

| Numero | Englanti | Suomi | Tehtävät |
|--- | --- | --- | --- |
4 | Application | Sovellus | Kaikki sovellukseen liittyvät ohjelmistokomponentit
3 | Transport | Kuljetus | Pakettien muodostus, tarvittaessa kättelyt ja kuittaukset
2 | Internet | Internet | Verkkojen välinen tietoliikenne: reititys, priorisointi ja hallinta
1 | Link | Linkki | OSI:n siirtoyhteys ja fyysinen kerros yhdistettynä -> Ethernet

