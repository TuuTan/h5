x

Chacon js Straubin kirjan Pro Git, 2ed osio 1.3 Getting started - What is git (https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F) kertoo gitin olevan versionhallintajärjestelmä, joka tarkistaa tiedostojen tilan kommitin hatkellä ja tekee muutoksia vain tarpeen mukaan. Git myös toimii yleensä paikallisella resursseilla, mikä nopeuttaa toimintaa. Git toimii melkein pelkästään lisäämällä dataa, mikä tarkoittaa että on vaikeaa tehdä mitään peruuttamatonta. viimeiseksi puhutaan tiloista jossa tiedostot voivat olla gitissä. Modified, Staged ja Committed. Modified tiedostoja on muokattu mutta ei ole merkitty kuuluvan seuraavaan committiin, staged tiedostot on merkitty kuuluvaksi seuraavan committiin ja committed tiedostot ovat tallennettu paikalliseen databaseen.

analysoin komentoa "git add --all && git commit; git pull && git push" käyttäen apuna gitin dokumentaatiota (https://git-scm.com/docs). "git add --all" merkitsee lisää kaikki tiedostot seuraavaan kommittiin. "&& git commit" suorittaa commitin jos "git add --all" onnistui. "; git pull" suorittaa pullin repositiosta ja "&& git push" suorittaa pushin repositioon jos pulli onnistui.

a

<img width="1179" height="858" alt="kuva" src="https://github.com/user-attachments/assets/04f5043e-9dc5-4fd3-be57-4ea1beffab37" />

tein githubiin reposition "sunshine"

b

kloonasin reposition "sunshine"

<img width="1006" height="214" alt="kuva" src="https://github.com/user-attachments/assets/a90e4e31-21d5-4f20-8855-73e26c8f0027" />

loin repoon kansion tiedostot ja kansioon tiedoston teksti.txt. Tein commitin ja puskin muutokset palvelimelle.

<img width="1006" height="418" alt="kuva" src="https://github.com/user-attachments/assets/182de947-a77e-44ca-984c-c5cf30fb31d6" />

muutokset tulivat palvelimelle

<img width="1405" height="277" alt="kuva" src="https://github.com/user-attachments/assets/ec93b7ef-5338-487b-b3e2-7a7ec93c5390" />
<img width="1219" height="384" alt="kuva" src="https://github.com/user-attachments/assets/47e5c22c-3d06-4602-83b2-fa534a0eba70" />





lähteet
https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F
https://git-scm.com/docs
