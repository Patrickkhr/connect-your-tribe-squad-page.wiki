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

> EJS in HTML
```ejs
<form method="POST" action="/<%=person.id %>">
<% if (person.custom.like) { %> <button type="submit" name="action" value="unliked">
<svg width="50px" height="50px" viewBox="0 0 24 24" xmlns="[http://www.w3.org/2000/svg">](http://www.w3.org/2000/svg%22%3E)
<path
                      d="M2 9.1371C2 14 6.01943 16.5914 8.96173 18.9109C10 19.7294 11 20.5 12 20.5C13 20.5 14 19.7294 15.0383 18.9109C17.9806 16.5914 22 14 22 9.1371C22 4.27416 16.4998 0.825464 12 5.50063C7.50016 0.825464 2 4.27416 2 9.1371Z"
                      fill="#C3DBF3" />
</svg>
</button>
<% } else { %>
<button type="submit" name="action" value="liked">
<svg width="50px" height="50px" viewBox="0 0 24 24" fill="none" xmlns="[http://www.w3.org/2000/svg">](http://www.w3.org/2000/svg%22%3E)
<path
                        d="M8.96173 18.9109L9.42605 18.3219L8.96173 18.9109ZM12 5.50063L11.4596 6.02073C11.601 6.16763 11.7961 6.25063 12 6.25063C12.2039 6.25063 12.399 6.16763 12.5404 6.02073L12 5.50063ZM15.0383 18.9109L15.5026 19.4999L15.0383 18.9109ZM9.42605 18.3219C7.91039 17.1271 6.25307 15.9603 4.93829 14.4798C3.64922 13.0282 2.75 11.3345 2.75 9.1371H1.25C1.25 11.8026 2.3605 13.8361 3.81672 15.4758C5.24723 17.0866 7.07077 18.3752 8.49742 19.4999L9.42605 18.3219ZM2.75 9.1371C2.75 6.98623 3.96537 5.18252 5.62436 4.42419C7.23607 3.68748 9.40166 3.88258 11.4596 6.02073L12.5404 4.98053C10.0985 2.44352 7.26409 2.02539 5.00076 3.05996C2.78471 4.07292 1.25 6.42503 1.25 9.1371H2.75ZM8.49742 19.4999C9.00965 19.9037 9.55954 20.3343 10.1168 20.6599C10.6739 20.9854 11.3096 21.25 12 21.25V19.75C11.6904 19.75 11.3261 19.6293 10.8736 19.3648C10.4213 19.1005 9.95208 18.7366 9.42605 18.3219L8.49742 19.4999ZM15.5026 19.4999C16.9292 18.3752 18.7528 17.0866 20.1833 15.4758C21.6395 13.8361 22.75 11.8026 22.75 9.1371H21.25C21.25 11.3345 20.3508 13.0282 19.0617 14.4798C17.7469 15.9603 16.0896 17.1271 14.574 18.3219L15.5026 19.4999ZM22.75 9.1371C22.75 6.42503 21.2153 4.07292 18.9992 3.05996C16.7359 2.02539 13.9015 2.44352 11.4596 4.98053L12.5404 6.02073C14.5983 3.88258 16.7639 3.68748 18.3756 4.42419C20.0346 5.18252 21.25 6.98623 21.25 9.1371H22.75ZM14.574 18.3219C14.0479 18.7366 13.5787 19.1005 13.1264 19.3648C12.6739 19.6293 12.3096 19.75 12 19.75V21.25C12.6904 21.25 13.3261 20.9854 13.8832 20.6599C14.4405 20.3343 14.9903 19.9037 15.5026 19.4999L14.574 18.3219Z"
                        fill="#C3DBF3" />
</svg>
</button>
<% } %>
</form>
 
 
```
> De Javascript code voor de like-unlike functie
 
```js
 
app.post('/:id/like-or-unlike', function (request, response) {
  // STAP 1: Haal de huidige gegevens voor deze persoon op, uit de WHOIS API
  fetchJson('[https://fdnd.directus.app/items/person/'](https://fdnd.directus.app/items/person/%27) + request.params.id).then((apiResponse) => { // Het custom field is een String, dus die moeten we eerst omzetten (= parsen)
    // naar een Object, zodat we er mee kunnen werken
    try {
      apiResponse.data.custom = JSON.parse(apiResponse.data.custom)
    } catch (e) {
      apiResponse.data.custom = {}
    }
    // STAP 2: Voeg de like toe aan het custom object..
    if (request.body.action == 'liked') {
      apiResponse.data.custom.like = true
    } else {
      apiResponse.data.custom.like = false
    }
    // STAP 3: Overschrijf het custom field voor deze persoon
    fetchJson('[https://fdnd.directus.app/items/person/'](https://fdnd.directus.app/items/person/%27) + request.params.id, {
      method: 'PATCH',
      body: JSON.stringify({
        custom: apiResponse.data.custom
      }),
      headers: {
        'Content-type': 'application/json; charset=UTF-8'
      }
    }).then((patchResponse) => {
      // Redirect naar de persoon pagina
      response.redirect(303, '/#members')
    })
  })
})
 
```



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

De samen werking ging goed we hadden geen problemen met elkaar en bespraken het goed als iemand wat ging pushen zodat we conflicten konden vermijden

### Wat kan er beter?

We konden iets beter overleggen met de aanpassingen die we gemaakt hadden voorderest was alles goed


# Roadmap sprint 7

<img width="975" alt="image" src="https://github.com/Patrickkhr/connect-your-tribe-squad-page/assets/143999685/da5b1d7d-d530-457a-b537-df86ec803d1b">

