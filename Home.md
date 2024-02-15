Welcome to the WAPS wiki! Hier zie je mijn ontwerpproces van het kaartspel.


# Kaartspel van Fayaaz

Ik ga een kaartspel maken waarin ik mijzelf voorstel met speelkaarten.

## Dag 1
Ik heb schetsen gemaakt om te kijken hoe ik mijn app wil vormgeven. Deze schetsen heb ik gemaakt om een beter idee te krijgen over wat ik allemaal nodig ga hebben voor het maken van de site. Hierbij heb ik ook alle elementen benoemd zodat ik daar achteraf niet meer naar hoef te kijken. Deze manier van vormgeven heb ik van mijn groepje geleerd en gaf mij een beter idee van mijn concept.
![](https://github.com/Fayaaz036/WAPS/blob/9129b58905885eea9e8f59b3aa179b8112ea53d1/readmeimg/schets1.png)
![](https://github.com/Fayaaz036/WAPS/blob/master/readmeimg/schets2.png)
![](https://github.com/Fayaaz036/WAPS/blob/master/readmeimg/schets3.png)


## Dag 2
Om te beginnen met mijn project heb ik een html file aangemaakt. daar heb ik een grote container in gemaakt, en daar ga ik in werken. Ook heb ik een JS script aangemaakt en gelinkt in de HTML samen met de CSS.  
```html
  <meta charset="UTF-8">
  <title>Personele website</title>
  <link rel="stylesheet" href="css/style.css">
</head>
<body>
  <section class="container">
    </section>
  </section>
</body>
  <script src="script/scripts.js"></script>
</html>
```

Om te testen of de data gefetcht kan worden uit de github heb ik de volgende script gebruikt. Hier fetch ik mijn JSON file op mijn github repo, en kijk ik in de console of er een waarde word opgehaald. De response gaf mij alles weer wat in je JSON file stond, en betekend dat alles goed door komt!
```JS
fetch('https://github.com/Fayaaz036/WAPS/blob/master/data.json')
    .then((response) => {
        if (!response.ok) {
            throw new Error(`HTTP error! Status: ${response.status}`);
        }

        return response;
    })
    .then((response) => {
        console.log(response);
    });
```

## Dag 3
Na de successvolle koppeling met mijn JSON op Github kan ik alle data invullen die ik nodig ga hebben voor de website. Ik heb gekozen om alle text die ik op de website nodig heb uit mijn JSON file te halen. 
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
    ]}
```

## Dag 4
Nadat alle data in de JSON gepushed is kan ik de html file invullen naar wens. Ik heb <figure> gebruikt zodat ik een voorkant en achterkant kan meegeven binnen een element. Hierdoor kan ik makkelijk de 2 faces maken en vormgeven. Deze faces bevatten een voor en achterkant. Door sterke classes kan ik ze makkelijk aanspreken in de css waar dat nodig is. 
![](https://github.com/Fayaaz036/WAPS/blob/master/readmeimg/inproces.png)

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
Nadat de html structuur is opgebouwd heb ik een JS script geschreven die de kaarten invult met de data die zij nodig hebben. Het gaat in totaal over 3 kaarten met avatars en text. Deze data word allemaal uit de JSON van github gehaald en verwerkt voor de verschillende kaarten.
![](https://github.com/Fayaaz036/WAPS/blob/master/readmeimg/in%20process.png) 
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

## Dag 6
Responsiveness heb ik toegevoegd met media queries zodat de kaarten goed meeschalen op verschillende dimenties. Ik heb een Desktop en Telefoon view gemaakt. Hierbij heb ik de focus gehouden op de kaarten, en dat die ook volledig op het scherm blijven. Ik heb de container per view geschaald zodat ik niks hoef te bereken en veranderen met de bestaande afmetingen. zo heb ik de container in de css geschaald voor mobiel. 

**Mobile view V**
![](https://github.com/Fayaaz036/WAPS/blob/master/readmeimg/mobil.png)
```css
 @media only screen and (min-width:990px) {
.containter {
   transform: scale(100%);
  }
}
@media only screen and (max-width:989px) {
        transform: scale(50%);
}
```


## Dag 7 Classes maken voor de cards
Voor de animatie heb ik in eerste instantie een class gemaakt die switcht wanneer je klikt op een article (kaart). Deze styling maak ik in de CSS in een aparte class die de kaart mag overnemen als er mee geinteract word.  
```css 
      //afmetingen
    .article.flipped figure {
        z-index: 2;
        width: 125px; /* bijgewerkte breedte */
        height: 300px; /* bijgewerkte hoogte */
    }
      //styling van de flipped state animatie met een begin positie. 
        .container article.flipped {
        z-index: 2;
        transform: rotate(0deg);
    }
//eindpunt van de kaart flip animatie
    .container article.flipped > figure {
        transform: rotateY(180deg);
    }

```
## Dag 8 Kaarten laten flippen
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
## Dag 9 animatie verbeteren 
Ik heb geprobeerd de animatie voor de kaarten te flippen aan te passen, alleen is het helaas niet helemaal gelukt. ik heb verschillende keyframes aangemaakt met een animatienaam. Helaas werkte het niet toen ik het precies het zelfde probeerde als de andere interactie. Daarom heb ik er voor gekozen om de animatie te laten en verder te gaan met een mijn andere functionaliteiten.
```css
    .container article:first-of-type {
        /*transform: rotate(-30deg);*/
        transition: 0.2s ease;
        top: 0px;
        /*position: absolute;*/
        z-index: 1;
        animation: expandCards;
    }

 @keyframes expandCards {
        0% {
        translateX(0 em);
        }
        25% {
        translateX(5 em);

        }
        50% {
        translateX(10 em);

        }
        75% {
        translateX(15 em);
        }
        100% {
        translateX(20 em);
        }
    }
```

## Dag 10 afronden met de portrait block view
Ook ben ik bezig geweest met de landscape media query. Ik gebruik deze query om de gebruiker aan te sporen om zijn/haar telefoon zijwaards te houden. Zo vind ik de app het mooiste voor mobiel. Wanneer de telefoon verticaal staat word de content main niet weergeven, maar alleen een message dat je je telefoon moet draaien. wanneer je dat doet verdwijnt die message en kan je verder gaan in de app.  ik heb dat gedaan met deze code: 

```css
@media screen and (orientation:landscape) {
.main {
    display: flex;
}
 .isPortrait {
        display:none;
    }
}
@media screen and (orientation:portrait) {
.main {
    display: none;
 .isPortrait {
        display:block;
    }
}
```

In de HTML ziet het er dan zo uit: 
![](https://github.com/Fayaaz036/WAPS/blob/master/readmeimg/draaischerm.png)

```html 
<section class="isPortrait">
  <iframe src="https://lottie.host/embed/d8cd9ca1-1e67-4d67-ae14-fced76084f23/euyczPPvgW.json"></iframe>
  <h2 class="turnAroundText"></h2>
</section>
```
##Reflectie 
Helaas heb ik niet alles kunnen doen wat ik gepland hat, zoals de mooie animaties of de meer gevorderede JS. ik heb hier wel heel veel van geleerd, en tijdens het teamproject ook veel geleerd hoe je dieper de JS in kan duiken. 

## Bronnen
https://app.lottiefiles.com/share/25863dfa-f919-4150-bd64-ff41afc995d5 voor de portrait landscape logo
https://www.w3schools.com/css/css_rwd_mediaqueries.asp voor de mediaqueries landscape en responsive
https://developer.mozilla.org/en-US/docs/Web/HTML/Element/figure voor de figures
