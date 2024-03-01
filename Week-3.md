# 1. Analyseren 🕵🏻

Aan het begin van de week hebben we besproken wat er nog gedaan moest worden aan de website en hebben we de taken verdeeld. Voor de POST opdracht wilden we graag een like button maken zie Bouwen voor de code en we wilden een zoekfunctie implementeren voor het zoeken van een specifiek persoon op naam. 


# 2. Ontwerpen 🎨

## Het Design

![image](https://github.com/Jesse-Kramer/connect-your-tribe-squad-page/assets/143999883/c0296789-8c7b-4f72-a9a3-e97baed84e1c)

***

## POST opdracht breakdown

![Image](https://github.com/Jesse-Kramer/connect-your-tribe-squad-page/assets/143999883/e084f628-311c-468c-b2a5-b5722e064ca6)



# 3. Bouwen ⚒

Als squad hadden we ervoor gekozen om gezamenlijk verder te bouwen op het ontwerp van Lisa dus in een repo zodat we taken konden verdelen en het beste resultaat zouden kunnen krijgen. Voor het bouwen moesten er nog een paar fixes gebeuren zoals het weergeven van alle namen op het scherm en de avatars van alle studenten. 

## Namen en avatars weergeven met EJS

De onderstaande code staat in een FOR statement waar we alle data ophalen van elk student uit squad1E 

> Namen van alle squadleden weergeven 
```ejs 
        <h4>
            <%= person.name %>
            <%= person.surname %>
        </h4>
```
> Images van de alle squadleden weergeven
```ejs 
    <img id="personImage" src="/persons/<%= person.name %>.png"
    onerror="this.onerror=null;this.src='/persons/No-photo.png';">
```

## Dynamische Zoekfunctie met EJS

> De HTML voor het zoekveld/form
```html 
     <form action="/" method="get">
        <div class="search-container">
          <h3 class="sub-naam">Zoek Op Persoon</h3>
          <input type="text" name="name" placeholder="Zoek op persoon">
        </div>
        <button type="submit">Bekijk Resultaten</button>
     </form>
```
> Dynamische zoekfunctie code met ejs

```js 
if (query.name || query.id) {
    var queryString = '?filter={';
    var filters = [];

    if (query.name) {
      // Zet de naam eerst volledig naar kleine letters en vervolgens de eerste letter naar hoofdletter
      var formattedName = query.name.toLowerCase().charAt(0).toUpperCase() + query.name.toLowerCase().slice(1);
      filters.push('"name":"' + encodeURIComponent(formattedName) + '"');
    }

    if (query.id) {
      filters.push('"squad_id":"' + encodeURIComponent(query.id) + '"');
    }

    queryString += filters.join(', ') + '}';

    url += queryString;
  } else {
    // Maak url alleen voor squad_id 4
    var queryString = '?filter={';
    var filters = [];
    filters.push('"squad_id":"' + 4 + '"');

    queryString += filters.join(', ') + '}';

    url += queryString;
  }

```

## Like Button



# 4. Integreren ✈️

We hebben het live gezet via een hosting website.


# 5. Testen ✅

We hebben voor het testen met elkaar de functies getest en gekeken of de filters werkte zoals bedoeld en daardoor kwamen we problemen tegen dat het bijvoorbeeld eerst hoofdletter gevoelig was en hebben we deze problemen hierdoor opgelost.

# Kampvuur sessie

## Kampvuursessie ronde 1

Hoe ging de samenwerking
De samenwerking ging oke, het is nogsteeds lastig om samen te werken want iedereen zijn motivatie was anders. We hadden ervoor gekozen om verder te bouwen op het design van Lisa omdat iedereen uit de squad die het mooiste vond. Dus er was bijna niks meer te doen kwa aanpassingen aan het ontwerp. We hebben ons gefocust op het implementeren van twee functies de zoekfunctie om leden op te zoeken op naam en een like en unlike button. Deze twee functies hebben we aan het begin van de derde week geschetst en in de loop van de week gebouwd.

## Hebben we de doelen behaald die in het teamcanvas staan

Doel algemeen

Leren met een team een website ontwerpen en bouwen op basis van een bestaande API.
Ja dit doel hebben we gehaald iedereen weet nu hoe die een website moet bouwen op basis van een bestaande API. Het ophalen van data uit een api is dus duidelijker geworden tijdens dit project.

## Teamdoelen

Een vloeiende samenwerking, een werkende website met json ejs en node. Ook willen we graag leuke interacties toevoegen voor de gebruikerservaring.
De samenwerking was prima, voor ons gevoel hadden we niet heeel veel meer te doen want het design stond er al en was mooi. We hadden de taken misschien moeten opsplitsen in kleinere taken en die dan individueel verdelen zdoat iedereen altijd wat te doen zou hebben wat niet het geval was. De site werkt en de ontworpen functies ook zoals de zoekfunctie en de like / disklike button.

### Wat zouden we de volgende keer beter kunnen doen als team

## Kampvuursessie ronde 2

### Wat ging goed?
### Wat kan er beter?
