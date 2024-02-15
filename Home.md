Welcome to the WAPS wiki! Hier zie je mijn ontwerpproces van het kaartspel.


# Kaartspel van Fayaaz

Ik ga een kaartspel maken waarin ik mijzelf voorstel met speelkaarten.

## Dag 1
Ik heb schetsen gemaakt om te kijken hoe ik mijn app wil vormgeven.
<img src="[/readmeimg/schets1.png](https://github.com/Fayaaz036/WAPS/blob/master/readmeimg/schets1.png)"/>
[<img src="/readmeimg/schets2.png"/>
](https://github.com/Fayaaz036/WAPS/blob/master/readmeimg/schets1.png)
<img src="/readmeimg/schets3.png"/>
## Dag 2
Ik heb verschillende schetsen gemaakt om mijn project vorm te geven.




## Dag 3
Nu ik weet welke data ik allemaal nodig heb kan in een lijstje maken met data die ik nodig ga hebben voor de JSON file.

```json
{
    "firstName": "Fayaaz",
    "lastName": "Nabie",
  "avatar_url": "https://raw.githubusercontent.com/Fayaaz036/WAPS/00a97cea8d741d1f37b9f5eb5c37849556f05413/img/avataraboutme.png",
    "dateofbirth": "16-05-2001",
    "city": "Almere",
    "age" : "22",
    "openForJobProposals" : true,
    "pages" : ["Over Mij", "My Skills", "My API"],
    "bio" : ["Ik ben Fayaaz, 22 jaar oud en afkomstig uit Almere. Momenteel ben ik bezig met de minor Web Design & Development aan de Hogeschool van Amsterdam. In mijn vrije tijd ben ik gepassioneerd bezig met motorrijden, waarbij ik de vrijheid van de open weg omarm. Daarnaast vind ik het heerlijk om te sleutelen aan mijn scooter.",
             "Tijdens mijn studie heb ik ervaring opgedaan met HTML, CSS en JavaScript. Hoewel ik goed overweg kan met HTML en CSS, vind ik JavaScript nog wat uitdagend. Mijn doel is om mijn kennis van JavaScript te verdiepen, zodat ik nog beter als ontwikkelaar verder kan ontwikkelen.",
            "Voor de API opdracht heb ik gekozen om alle data uit een JSON FIle te halen. Ik heb een HTML skelet gemaakt, en die ingevuld met de data uit een JSON file die op github staat. "
    ],
    "kaartnummer" : "16",
    "avatars" : ["https://raw.githubusercontent.com/Fayaaz036/WAPS/43ff41b10fab8ae3abe84b97153b840d5eb576ae/img/avataraboutme.png",
                "https://raw.githubusercontent.com/Fayaaz036/WAPS/43ff41b10fab8ae3abe84b97153b840d5eb576ae/img/avatarskills.png",
                "https://raw.githubusercontent.com/Fayaaz036/WAPS/43ff41b10fab8ae3abe84b97153b840d5eb576ae/img/avatarmusic.png"
    ],
  "turnAroundText" : "Draai je telefoon om verder te gaan :)"
}
```
## Dag 4
Ik heb gekozen om de kaarten als lege html elementen in de index in te laten. Dat doe ik d.m.v figure. Hier kan ik een voorkant en achterkant meegeven en switchen tussen die 2 faces.

```html
    <figure>
      
      <!--figure van voorkant-->

      <figcaption class="voorkant">
              <section class="iconboven">
                <h2 class="kaartnummer"></h2>
                <img src="img/motorbike.png" alt="Motor">
              </section>

              <section class="midden">
                <img src="img/motorbikekleur.png" alt="Motor">
                <h2 class="pagename"></h2>
                <img src="img/motorbikekleur.png" alt="Motor">
              </section>

            <section class="icononder">
              <h2 class="kaartnummer"></h2>
              <img src="img/motorbike.png" alt="Motor">
            </section>
      </figcaption>
      
            <!--figure van Achterkant-->
      
        <figcaption class="achterkant">
          <section class="iconboven">
            <h2 class="kaartnummer"></h2>
            <img src="img/motorbike.png" alt="Motor">
          </section>

          <section class="midden">
            <img class="avatar" src="" alt="avatar" id="avatarAbout">
            <h2 class="pagename"></h2>
            <p class="bio"></p>
          </section>
          <section class="icononder">
            <h2 class="kaartnummer"></h2>
            <img src="img/motorbike.png" alt="Motor">
          </section>
        </figcaption>
    </figure>

```

## Dag 5
De javascript file bevat verschillende functies. Zoals de class switchen naar .Flipped en andersom met de empty state.
```js
container.addEventListener('click', function(event) {
    const clickedCard = event.target.closest('article')
    const flippedCard = document.querySelector('.container article.flipped')

    if (flippedCard && clickedCard !== flippedCard) {
        flippedCard.classList.remove('flipped')
        isKaartFlipped = false
    }

    if (clickedCard && !clickedCard.classList.contains('flipped')) {
        clickedCard.classList.toggle('flipped')
        isKaartFlipped = true
    }
})
```
## Dag 6
```js
const githubJsonUrl = 'https://raw.githubusercontent.com/Fayaaz036/WAPS/master/data.json'
```
## Dag 7
Door mijn github Url te fetchen waar de JSON file in staat kan ik de data veilig in de cloud laten bewaren.
```js

async function haalKaart1op() {
const reactie = await fetch(githubJsonUrl);
const data = await reactie.json();
kaart1.querySelector('.achterkant img.avatar').src = data.avatars[0];
kaart1.querySelector('.voorkant .pagename').textContent = data.pages[0];
kaart1.querySelector('.achterkant .pagename').textContent = data.pages[0];
kaart1.querySelector('.bio').textContent = data.bio[0];
kaart1.querySelector('.iconboven h2 , .icononder h2 , .achterkant .h2 ').textContent = data.kaartnummer;
}

    haalKaart1op();
```
## Kaarten laten flippen
Hier maak ik de eventlistner aan op de container die kijkt welke article ik aanklik, en geeft daar de acrieve Flipped class aan.
```js
container.addEventListener('click', function(event) {
    const clickedCard = event.target.closest('article')
    const flippedCard = document.querySelector('.container article.flipped')

    if (flippedCard && clickedCard !== flippedCard) {
        flippedCard.classList.remove('flipped')
        isKaartFlipped = false
    }

    if (clickedCard && !clickedCard.classList.contains('flipped')) {
        clickedCard.classList.toggle('flipped')
        isKaartFlipped = true
    }
})
```
## Dag 8
Hier haal ik op de Portret modus de display weg van de container zodat die niet onnodig word ingeladen als je er nog niet klaar voor bent.
```css
@media screen and (orientation:portrait) {
    .container {
        display:none;
    }
}

@media screen and (orientation:landscape) {
    .main {
        display: flex;
    }
}
```

## Dag 9
Ik vond het begin best moeilijk om te beginnen. Ik heb te ambitieuze plannen gemaakt, en ben er achter gekomen dat niet alles is gelukt helaas. ik heb het op een makkelijkere manier opgelost, maar had het zeker uit kunnen zoeken als ik wat meer tijd over had om te kunnen verbeteren.

Ik vond het leuk om met deze opdracht bezig te zijn. Ik heb samen met Sanne gezeten om javascript wat beter onder de knie te krijgen. Ook aan mijn groepgenoten heb ik heel veel gehad.
Ik ben zelf nog niet zo heel erg goed met Javascript. Ik merk wel dat ik steeds vaker functies begin te onthouen en te herkennen. Ik hoop dat ik in de volgende weken meer vooruitgang kan boeken. 

## Dag 10 
https://app.lottiefiles.com/share/25863dfa-f919-4150-bd64-ff41afc995d5 voor de portrait landscape logo
https://www.w3schools.com/css/css_rwd_mediaqueries.asp voor de mediaqueries landscape en responsive
https://developer.mozilla.org/en-US/docs/Web/HTML/Element/figure voor de figures
