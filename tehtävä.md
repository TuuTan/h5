x

Chacon js Straubin kirjan Pro Git, 2ed osio 1.3 Getting started - What is git (https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F) kertoo gitin olevan versionhallintajärjestelmä, joka tarkistaa tiedostojen tilan kommitin hatkellä ja tekee muutoksia vain tarpeen mukaan. Git myös toimii yleensä paikallisella resursseilla, mikä nopeuttaa toimintaa. Git toimii melkein pelkästään lisäämällä dataa, mikä tarkoittaa että on vaikeaa tehdä mitään peruuttamatonta. viimeiseksi puhutaan tiloista jossa tiedostot voivat olla gitissä. Modified, Staged ja Committed. Modified tiedostoja on muokattu mutta ei ole merkitty kuuluvan seuraavaan committiin, staged tiedostot on merkitty kuuluvaksi seuraavan committiin ja committed tiedostot ovat tallennettu paikalliseen databaseen.

analysoin komentoa "git add --all && git commit; git pull && git push" käyttäen apuna gitin dokumentaatiota (https://git-scm.com/docs). "git add --all" merkitsee lisää kaikki tiedostot seuraavaan kommittiin. "&& git commit" suorittaa commitin jos "git add --all" onnistui. "; git pull" suorittaa pullin repositiosta ja "&& git push" suorittaa pushin repositioon jos pulli onnistui.

lähteet
https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F
https://git-scm.com/docs
