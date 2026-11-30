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

c

poistin reposta kaikki tiedostot jonka jälkeen ajoin komennon "git reset --hard" mikä palautti tiedostot

<img width="708" height="256" alt="kuva" src="https://github.com/user-attachments/assets/02d7e169-b910-4df6-b030-8c320f17a12f" />

d

<img width="901" height="258" alt="kuva" src="https://github.com/user-attachments/assets/47b52231-850a-4cd2-9d78-cbe57dbe0a75" />

lokissa näkyy ensimmäinen kommitti jonka tein githubista käyttäjällä TuuTan sekä kommitti jonka tein tietokoneelta, jossa lisäsin kansion tiedostot ja tiedoston teksti.txt.

e

en ollut varma mikä oli tehtävän idea, mutta kopioin ansible kansioni sunshine repositioon.

<img width="999" height="214" alt="kuva" src="https://github.com/user-attachments/assets/58a75464-d4c1-4c68-8fbf-f1df93daee22" />

tein muutoksia ansible koodiin

<img width="1246" height="160" alt="kuva" src="https://github.com/user-attachments/assets/c31640c7-d19c-480d-931f-a563c189c86a" />
<img width="1255" height="100" alt="kuva" src="https://github.com/user-attachments/assets/1d195467-32ff-46be-ae6c-60339e1035db" />

ajoin playbookin

<img width="1255" height="381" alt="kuva" src="https://github.com/user-attachments/assets/4c20d6a4-59ee-466d-bf21-6e8309245192" />

muutos oli tapahtunut

<img width="1254" height="64" alt="kuva" src="https://github.com/user-attachments/assets/06552d3b-aa85-4d54-85ef-4ad54ca023b9" />

tein kommitin

<img width="643" height="301" alt="kuva" src="https://github.com/user-attachments/assets/41c85287-19cf-47d6-b89b-51147d2f4602" />

lähteet:

https://git-scm.com/book/en/v2/Getting-Started-What-is-Git%3F

https://git-scm.com/docs
