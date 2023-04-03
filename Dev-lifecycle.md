## Analyseren

Ik ben met de opdrachtgever gaan zitten om het project te bespreken. Het gesprek was met Milan en Tom van UltiTV. Zij hebben mij uitgelegd wat Om er achter te komen wat de opdrachtgever wilde heb ik meerdere technieken gebruikt om er achter te komen wat uiteindelijk de opdracht was.

<img width="635" alt="image" src="https://user-images.githubusercontent.com/112857190/229439438-d35b4efb-ff9c-4637-a7f7-6c2bee60facf.png">
 

### Analyseren, luisteren en observeren
Ik ben door Milan en Tom gebrieft over de opdracht, hierbij hebben zij globaal verteld wat UltiTV in hield en wat zij graag in de opdracht wilde zien. Omdat er veel te vertellen was was het moeilijk te begrijpen wat voor ons de opdracht was. UltiTV had zelf andere ideeën dan dat de opleiding FDND had bedacht. Dit zorgde voor verwarring bij mij. Uiteindelijk heb ik hiervoor een andere techniek gebruikt om er achter te komen wat er wel moest gebeuren. 

### Vragen
Om duidelijk te krijgen wat nou echt de opdracht was heb ik erg veel vragen gesteld. Ik heb inhoudelijke vragen gesteld over Het product wat zij wilde realiseren maar ook op de manier waarop het gerealiseerd moest worden. Ook heb ik gevraagd wie de doelgroep was, dit was een goede vraag aangezien de doelgroep er specifiek was. Hierdoor kon ik doorvragen op het product en heb ik een goede debriefing kunnen schrijven.

Uiteindelijk zijn wij op twee user stories gekomen die uitgewerkt moesten worden:

#14 As a commentator I want to be able to see the basic details about a single game I will be commentating on, so that I can prepare in advance

#17 As a commentator I want to be able to see information about a player, so I can enrich my commentary during the live stream.

## Ontwerpen

Voordat ik mijn schetsen maak, zoek ik altijd eerst op het internet naar wat de rest van de wereld al heeft bedacht. Ik probeer een richting te kiezen en van daaruit mijn concept te ontwikkelen. Hieronder staan enkele voorbeelden van de inspiratie die ik heb gevonden.

<img width="1334" alt="image" src="https://user-images.githubusercontent.com/112857190/226204814-d432ec94-9a21-4ba0-8395-c93d2f63c411.png">
<img width="1431" alt="image" src="https://user-images.githubusercontent.com/112857190/226204869-f40517d9-76b2-4e37-b50b-35b4f29c89c9.png">
<img width="1312" alt="image" src="https://user-images.githubusercontent.com/112857190/226204919-a74bd95e-3189-4b82-bed1-73483c746189.png">

Deze inspiratie heb ik gebruikt om te starten met mijn project. Hier haal ik ontzettend veel goede ideeën uit om mijn project te realiseren.

## Bouwen 
Om te beginnen met bouwen heb ik eerst een skelet neergezet waar ik op door wilde werken. Door dit te doen kon ik alle data die ik moest verwerken organiseren in de pagina. Hier ben ik steeds verder op door gaan bouwen door meer data in te vullen. De data die ik gebruikt komt uit een API van UltiTV. Deze geeft weer hoe het verloop van een wedstrijd er uit ziet en wat er allemaal gebeurt. 

```
const urls = [
  'https://raw.githubusercontent.com/fdnd-agency/ultitv/main/api/game/943.json',
  'https://raw.githubusercontent.com/fdnd-agency/ultitv/main/api/game/943/statistics.json'
];

app.get('/', async function (request, response) {
  const [data1, data2] = await Promise.all(urls.map(fetchJson));
  const data = {data1, data2};
  response.render('index', data);
  console.log(data)
});
```

Door deze code wordt de API ingeladen in de website. Deze data gebruik ik vervolgens om de loopjes te maken voor de score en de spelers. De spelers kun je zien in de code hieronder. 
````
<div class="main-wrapper">
    <div class="left-player-wrapper main-wrapper-items">
      <% data1.team1Players.forEach(player => { %> <%# Player card %>
      <article id="<%= player.playerId %>" class="player-line">
        <div class="player-info">
          <h4>
            <span class="jersey-number"><%= player.jerseyNumber %></span> <%=
            player.name %>
          </h4>
          <div class="dots">
            <div class="dot green-dot"></div>
            <div class="dot blue-dot"></div>
            <div class="dot red-dot"></div>
            <div class="dot yellow-dot"></div>
          </div>
        </div>
      </article>
      <% }) %>
    </div>
````
In deze loop kun je alle gegevens van de spelers zien in een oogopslag. Dit is fijn voor de commentatoren. 
<img width="460" alt="image" src="https://user-images.githubusercontent.com/112857190/226206078-70e4dc6c-58f2-4751-8a42-ba5ad5af584e.png">


## Integreren
Mijn website is gemaakt in Node.JS, hierdoor kan GitHub Pages de website niet gebruikt worden. Door middel van Cyclic wordt "npm start" uitgevoerd in de serveromgeving, waardoor je de website kunt bekijken.

## Testen 
Ik heb meerdere tests uitgevoerd om te kijken of mijn website voldoet aan de juiste eisen. Na de tests heb ik aanpassingen doorgevoerd om de website toegankelijk te maken met de juiste HTML.

<img width="833" alt="image" src="https://user-images.githubusercontent.com/112857190/226205880-5c2fb87f-ef92-421a-9347-a367d98c595d.png">
<img width="1366" alt="image" src="https://user-images.githubusercontent.com/112857190/226205892-261522e6-ead1-4712-b5e0-71f5517e47ca.png">






