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



# 5. Testen ✅
