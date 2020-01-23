> ****note: De d3.js bar chart die ik gebruik hier heb ik van een oude code waar ik ook een bar chart in d3 heb gemaakt. Dit was mijn code: https://vizhub.com/ManoukK/c5757c39fd744066aa64668b02a92785****

### Wat is local storage?
Ik had eerst onderzoek gedaan naar hoe local storage werkt en wat het is. Hiervoor heb ik deze filmpjes gekeken. 
- https://www.youtube.com/watch?v=k8yJCeuP6I8
- https://www.youtube.com/watch?v=AUOzvFzdIk4

Local storage zorgt er voor dat de gegevens die de gebruiker in een formulier in vult opgeslagen worden op zijn web-browser. De gegevens worden lokaal opgeslagen. Dus als ik wat op mijn laptop invul kan je ook alleen die gegevens op die laptop zien. Naast local storage is er ook session storage. Session storage is bijna hetzelfde als local storage alleen wanneer iemand zijn tab sluit word ook de data verwijderd. 

### Waarom local storage en niet session storage?
Ik heb gekozen voor local storage omdat die het dichtst bij het idee ligt. Ons idee is dat iemand een account kan aanmaken en dat elke maand zijn begroting word opgeslagen in dat account zodat hij later zijn proces kan terug zien. Dit gebeurd uiteindelijk dan niet meer met local storage maar ik wilde dit na boosten zodat het idee beter naar voren komt. 

### Mijn idee/aanpak
Ik wil de gegevens die iemand in het formulier invult opslaan in local storage en met deze data een bar chart maken. Dit is volgens mij wel makkelijker gezegd dan gedaan want ik heb nog helemaal geen ervaring in local storage. Ik weet dankzij de filmpjes hierboven wel dat het werkt met de forms die je kan maken in html. 

De data uit local storage kan je omzetten naar JSON. Hier: https://www.taniarascia.com/how-to-use-local-storage-with-javascript/ word het goed uitgelegd. JSON heb ik nodig om in d3.js een bar chart te maken. Dit weet ik omdat ik bij de tech-track ook met JSON heb gewerkt. 

### Hoe heb ik mijn eigen local storage opgezet?
Deze code heb ik van dit filmpje: https://www.youtube.com/watch?v=NxVCq4p0Kb0
Het werkte bij mij niet in mijn NIBUD project maar als ik een los bestandje opzetten lukte het wel. In het NIBUD project lukte deze regel code wel: localStorage.setItem("hoi", "manouk");
```js
const results = []; 

const bedragToevoegen = (ev)=>{
    ev.preventDefault();

    let results = {
        id: Date.now(),
        inkomen: document.getElementById('inkomen').value,
        test: 'test hoi',
    }

    results.push(result); 
    // console.warn('added' , {results} );

    localStorage.setItem('test', JSON.stringify(results));
    // const getObject = JSON.parse(localStorage.getItem('ingevuldeBedragen'))
}

document.addEventListener('DOMcontentLoaded', ()=>{
    document.getElementById('formOpslaan').addEventListener('click', bedragToevoegen);
});

const inkomenBedrag = document.getElementById('inkomen');

localStorage.setItem("hoi", "manouk");
```

Eerst had ik voor elk input veld dit stukje code geschreven. Ik wilde met result proberen alles in een keer aan te spreken. Dit lukte uiteindelijk niet maar ik laat toch zien wat ik heb gedaan. Elke input had een ander ID deze haalde ik op door middel van document.getElementById. Met .value zei ik dat ik de value van die specifieke input wilde hebben. 

Deze code kwam van stack overflow: https://stackoverflow.com/questions/23728626/localstorage-and-json-stringify-json-parse
```js
result.gas = document.getElementById('gas').value;
result.elektriciteit = document.getElementById('elektriciteit').value;
result.water = document.getElementById('water').value;
result.vasteLasten = document.getElementById('lokaleLasten').value;
result.telefoonTVInternet = document.getElementById('telefoonTvInternet').value;
result.verzekeringen = document.getElementById('verzekeringen').value;
result.onderwijs = document.getElementById('onderwijs').value;
result.kinderopvang = document.getElementById('kinderopvang').value;
result.contributiesAbonnementen = document.getElementById('contributiesAbonnementen').value;
result.vervoer = document.getElementById('vervoer').value;
//stap 3 van het formulier
result.kledingSchoenen = document.getElementById('kledingSchoenen').value;
result.inventaris = document.getElementById('inventaris').value;
result.onderhoudHuisTuin = document.getElementById('onderhoudHuisTuin').value;
result.nietVergoedeZiektekosten = document.getElementById('nietVergoedeZiektekosten').value;
result.vrijetijdsuitgaven = document.getElementById('vrijetijdsuitgaven').value;
result.voeding = document.getElementById('voeding').value;
result.overigeHuishoudelijkeUitgaven = document.getElementById('overigeHuishoudelijkeUitgaven').value;
       
```
Vervolgens wilde ik alle results in een localStorage.setItem sturen zodat de values in de local storage word gezet. Die vervolgens alle data weer ophaalt uit de local storage door localStorage.getItem en het daarna omzet naar JSON dankzij JSON.parse. 
```js
memories = localStorage.getItem('memories') ?
              JSON.parse(localStorage.getItem('memories')) : 
              [];
memories.push(result);

localStorage.setItem('memories', JSON.stringify(memories));
```
Deze code werkte ook niet dus heb ik het op een andere manier aangepakt. Om dingen in een local storage op te slaan moet ik gebruik maken van setItem. Dit had ik op deze manier opgelost. 

```js
function store(){
    //stap 2 van het formulier
    localStorage.setItem("gas", document.getElementById('gas').value);
    localStorage.setItem("elektriciteit", document.getElementById('elektriciteit').value);
    localStorage.setItem("water", document.getElementById('water').value);
    localStorage.setItem("lokale lasten", document.getElementById('lokaleLasten').value);
    localStorage.setItem("telefoon tv internet", document.getElementById('telefoonTvInternet').value);
    localStorage.setItem("verzekeringen", document.getElementById('verzekeringen').value);
    localStorage.setItem("onderwijs", document.getElementById('onderwijs').value);
    localStorage.setItem("kinderopvang", document.getElementById('kinderopvang').value);
    localStorage.setItem("contributies abonnementen", document.getElementById('contributiesAbonnementen').value);
    localStorage.setItem("vervoer", document.getElementById('vervoer').value);
    //stap 3 van het formulier
    localStorage.setItem("kleding schoenen", document.getElementById('kledingSchoenen').value);
    localStorage.setItem("inventaris", document.getElementById('inventaris').value);
    localStorage.setItem("onderhoud huis tuin", document.getElementById('onderhoudHuisTuin').value);
    localStorage.setItem("niet vergoede ziektekosten", document.getElementById('nietVergoedeZiektekosten').value);
    localStorage.setItem("vrijetijdsuitgaven", document.getElementById('vrijetijdsuitgaven').value);
    localStorage.setItem("voeding", document.getElementById('voeding').value);
    localStorage.setItem("overige huishoudelijke uitgaven",document.getElementById('overigeHuishoudelijkeUitgaven').value);
   };
```
Nu heb ik handmatig elke input naar de local storage gestuurd doormiddel van setItem. Nu kan ik ook zien in de inspect wat er in de local storage zit. 

![Schermafbeelding 2020-01-15 om 12 03 21](https://user-images.githubusercontent.com/45541885/72428947-10cddf80-378f-11ea-9ed3-2e934846607e.png)

### Hoe heb ik deze data naar een visualisatie gestuurd?
Je krijgt de data uit de local storage door getItem. Vervolgens moet je het parsen naar json. Deze code hieronder werkte niet. Ik wist niet waarom dus heb ik wat anders geprobeerd. (Ik denk dat het komt omdat huishouden geen nummer is maar ik dacht dat het niet zou uitmaken.)
```js
//test 1
let dataKrijgen = localStorage.getItem("inkomen", "huishouden");
let data2 = JSON.parse(dataKrijgen);
console.dir(data2);
console.log(dataKrijgen);
``` 

Toen probeerde ik dit: 
Eerst maakte ik allemaal const's aan die aangaven dat ik items wil vanuit mijn local storage, dit deed is door getItem. Dit deed ik allemaal in een andere const zodat ik hieronder een array kon maken met objecten. Elk object had een key (de naam van het object) en een value (lijst met alles const's)
#### hier heb ik alleen nog maar screenshots van, de rest had ik al verwijderd voordat ik de code ergens had opgeslagen. 
![Schermafbeelding 2020-01-14 om 12 59 59](https://user-images.githubusercontent.com/45541885/72429163-95206280-378f-11ea-887b-d6e4642dc3c4.png)

De items die ik ophaalde uit de local storage zette ik in een array met een key en een value. 

![Schermafbeelding 2020-01-14 om 13 00 09](https://user-images.githubusercontent.com/45541885/72429171-99e51680-378f-11ea-8786-aef88f6e196c.png)

In mijn console zag het er zo uit.

![Schermafbeelding 2020-01-14 om 13 03 10](https://user-images.githubusercontent.com/45541885/72429305-eb8da100-378f-11ea-86fe-860f7799d9de.png)

Ik was bang dat dit niet ging werken omdat het niet op de code leek waar ik eerder mee werkte. Ik wist toen ook nog niet dat je de keys en values kan aanspreken (wat ik toen nodig had om door te gaan). Ik dacht dat je alleen de values kon oproepen door .value. Ik had heel omslachtig de structuur veranderd maar dit deed niks. 

![Schermafbeelding 2020-01-14 om 13 06 19](https://user-images.githubusercontent.com/45541885/72429376-18da4f00-3790-11ea-99e2-7f53757b27e5.png)

Deze structuur leek heel erg op de code die ik al kende alleen nu was het probleem dat ik ze niet kon selecteren met .value. https://javascript.info/keys-values-entries Hier las ik dat je de values en keys kon krijgen uit de objects. Dit is wat ik nodig had een paar stappen terug. Ik ging terug naar mijn oude code en probeerde nu de keys en values te loggen. Dit werkte en in de console zag het er nu zo uit. 
#### Hier logde ik de keys in de console
![Schermafbeelding 2020-01-14 om 13 10 14](https://user-images.githubusercontent.com/45541885/72429432-390a0e00-3790-11ea-9d40-d13375970bbf.png)

#### Hier logde ik de values in de console
![Schermafbeelding 2020-01-14 om 13 10 07](https://user-images.githubusercontent.com/45541885/72429428-37404a80-3790-11ea-9c67-e4579276b782.png)

#### Dit was de code due erbij hoorde
![Schermafbeelding 2020-01-14 om 12 59 59](https://user-images.githubusercontent.com/45541885/72429546-81c1c700-3790-11ea-8321-c0243ff6e42b.png)

![Schermafbeelding 2020-01-14 om 13 00 09](https://user-images.githubusercontent.com/45541885/72429553-85ede480-3790-11ea-8d68-173014b01034.png)

### Assen maken in D3
Om de gegevens te pakken die ik wilde had ik deze code gebruikt van: https://javascript.info/keys-values-entries. Je kan de keys en values van een object pakken door Object.values of Object.keys uit de array results. 
```js
 // Object.values of keys https://javascript.info/keys-values-entries
  const bedragen = Object.values(results);
  const posten = Object.keys(results);
  // const yValue = bedragen.map(Number);
  const yValue = bedragen;
  const xValue = posten;
```
Hiermee ben ik verder gegaan. Het lukte me nu om in de bar chart een x en y as te maken. Alleen de bars lukte niet. IK dacht dat het kwam omdat ik mijn local storage niet had geparsed. Ik las veel op het internet dat het moest alleen wist niet waarom want tot nu toe werkte het bij mij.

Nadat ik de parse had toegevoegd aan mijn code kwam de array in mijn console er zo uit te zien: 
![Schermafbeelding 2020-01-14 om 13 17 43](https://user-images.githubusercontent.com/45541885/72430025-8fc41780-3791-11ea-8966-d3d181fae556.png)

De bedragen zijn nu gelijk omgezet naar nummers en zo hoef ik niet nog een stukje code te schrijven die dat wel omzet naar nummers. De code voor het parsen ziet er zo uit: 
```js
// stap 2 van het formulier
const gasData = JSON.parse(localStorage.getItem("gas"));
const elektriciteitData = JSON.parse(localStorage.getItem("elektriciteit"));
const waterData = JSON.parse(localStorage.getItem("water"));
const lokaleLastenData = JSON.parse(localStorage.getItem("lokale lasten"));
const telefoonTVInternetData = JSON.parse(localStorage.getItem("telefoon tv internet"));
const verzekeringenData = JSON.parse(localStorage.getItem("verzekeringen"));
const onderwijsData = JSON.parse(localStorage.getItem("onderwijs"));
const kinderopvangData = JSON.parse(localStorage.getItem("kinderopvang"));
const contributiesAbonnementenData = JSON.parse(localStorage.getItem("contributies abonnementen"));
const vervoerData = JSON.parse(localStorage.getItem("vervoer"));
// stap 3 van het formulier
const kledingSchoenenData = JSON.parse(localStorage.getItem("kleding schoenen"));
const inventarisData = JSON.parse(localStorage.getItem("inventaris"));
const onderhoudHuisTuinData = JSON.parse(localStorage.getItem("onderhoud huis tuin"));
const nietVergoedeZiektekostenData = JSON.parse(localStorage.getItem("niet vergoede ziektekosten"));
const vrijetijdsuitgavenData = JSON.parse(localStorage.getItem("vrijetijdsuitgaven"));
const voedingData = JSON.parse(localStorage.getItem("voeding"));
const overigeHuishoudelijkeUitgavenData = JSON.parse(localStorage.getItem("overige huishoudelijke uitgaven"));
```

Eerst had ik de code JSON.parse en localStorage.getItem los van elkaar en zag het voor een kostenpost er zo uit. 
```js
const gasData = localStorage.getItem("gas");
const gasJSON = JSON.parse(gasData);
```
Ik vond het erg omslachtig om per post 2 regels code te gebruiken dus ik heb deze twee handelingen samengevoegd. Ik vond de code al zo lang en dit werkte!

Ik kreeg nu wel gewoon de assen alleen werden er geen bars gemaakt. Ik had het op stack overflow gevraagd en daar wist gelukkig iemand het antwoord! Hier stelde ik mijn vraag: https://stackoverflow.com/questions/59736105/create-a-bar-chart-with-local-storage-data-drawing-the-bars-doesnt-work/59737214?noredirect=1#comment105623524_59737214 

Dit was mijn oude code die niet werkte: 
```js
g.selectAll('.bar')
      .data(results)
    .enter().append('rect')
        .attr('class', 'bar')
        .attr('x', function(d){return xScale(posten(d))})
        .attr('width', xScale.bandwidth())
        .attr('y', function(d) {return yScale(bedragen(d))})
        .attr('height', function(d){ return innerHeight - yScale(+d[bedragen(d)])});
```

Dit had mamoun othman geschreven op stack overflow. Nu kreeg ik wel bars te zien. 
```js
 g.selectAll('.bar')
      .data(posten)
    .enter().append('rect')
        .attr('class', 'bar')
        .attr('x', function(d){ return xScale(d)})
        .attr('width', xScale.bandwidth())
        .attr('y', function(d, i) {return yScale(bedragen[i])})
        .attr('height', function(d, i){ return innerHeight - yScale(bedragen[i])});
```

Het probleem was dat .enter() alleen werkt op arrays en mijn results was geen array. Daar moest dus posten in komen te staan. Vervolgens bij x moest ik gewoon de xScale returnen ipv de Xscale met posten er in. Dit is ook wel logisch want de xScale stond al goed en ik kreeg dat ook op mijn site te zien. Bij i moest ik met i loopen door de items in een array. Ook dit is weer vrij logisch want nu stoppen de bars bij de goede hoogte. Vervolgens bij height moest ik weer door de items loopen met i om zo de hoogte van de bar chart te bepalen. 

### csv inladen van het Nibud
Het Nibud zelf had ook een database waar we iets mee wilde doen. Die database was een csv file. Ik wilde eerst een klein gedeelte uit de database halen om te kijken of alles zou werken. Als dat werkte wilde ik de hele database inladen en die zo filteren dat ik de juiste uitkomsten binnen krijg. 

Allereerst probeerde ik het op deze manier: 
```js
d3.csv('/data/begrotingNIBUD2.csv', function(dataNIBUD) {
  delete dataNIBUD.huishouden;
  delete dataNIBUD.woonsituatie;
  delete dataNIBUD.inkomen;
  delete dataNIBUD.jaar;
  delete dataNIBUD.percentage;

  .then()
  // console.log(typeof dataNIBUD.bedrag);
  console.log(dataNIBUD);
  render(resultsPersoonlijk, dataNIBUD);
});
```
Ik wilde delete gebruiken om zo de overbodige waardes eruit te filteren. Het probleem bij deze manier was dat alle objects niet samen in 1 lijst vielen. Het werden allemaal losse "elementen" in de console waardoor het ontzettend moeilijk werd om ze allemaal aan te spreken. Zo zag het er in de console uit. De cijfers zijn verborgen omdat deze privé moeten blijven: 

![photo_2020-01-18_11-48-04](https://user-images.githubusercontent.com/45541885/72662513-7668d880-39e8-11ea-9564-1a5454660a09.jpg)

Ik had dit probleem in slack gegooid en Laurens stuurde een linkje met hoe hij een csv file uploadde naar javascript. https://vizhub.com/Razpudding/f99e6547637e4b029265fc053221b43b?edit=files&file=index.js Dit voorbeeld had ik gevolgd en gekeken of dat werkte. Helaas werkte dat niet. Dit was mijn code: 
```js
const dataBron = '/data/begrotingNIBUD2.csv';

const data = d3.csv(dataBron, veranderArray)
  .then(data => {
    console.log(data)
  });

function veranderArray(){
  return {
    post: dataBron.post,
    bedrag: Number(dataBron.bedrag),
  }
};
```

En dit kreeg ik in de console: 

![Schermafbeelding 2020-01-18 om 10 53 07](https://user-images.githubusercontent.com/45541885/72661960-17539580-39e1-11ea-8e8c-57d3b2fc0f34.png)

Het stond nu wel netjes, samen in een lijst maar alles was undefined of NaN. Ik ben toen een paar stappen terug gegaan en ik ging kijken naar mijn eigen code op vizhub, hoe ik het daar had gedaan. Toen kwam ik deze code tegen die ik had geschreven voor een van mijn tech-track opdrachten: https://vizhub.com/ManoukK/c5757c39fd744066aa64668b02a92785?edit=files&file=index.js IK gebruikte weliswaar geen csv maar JSON. Ik ging kijken of ik die ophaal-code niet kon gebruiken voor dit project en het lukte me om de csv op te halen zonder errors en om het gelijk een beetje op te schonen. 
```js
const dataNIBUD = d3.csv('/data/begrotingNIBUD2.csv')
  .then(dataNIBUD => {
      // console.log(dataNIBUD)
        	return dataNIBUD.map(dataNIBUD => {
            return {
              post: dataNIBUD.post,
              bedrag: Number(dataNIBUD.bedrag),
              // inkomen: dataNIBUD.Inkomen
            }
        })
    })
  .then(dataNIBUD => {
    // console.log(dataNIBUD)
    renderNibud(dataNIBUD);
  })
  .catch(error => {
    console.log(error)
  });
```
Nu zag het er zo uit in de console. De cijfers zijn verborgen omdat deze privé moeten blijven.

![photo_2020-01-18_11-48-07](https://user-images.githubusercontent.com/45541885/72662524-913b4d00-39e8-11ea-88d2-937f0b1e7792.jpg)

### csv .filter en 2 datasets combineren
Ik wilde ook nog testen of het lukte om .filter te gebruiken op die dataset. Hiervoor had ik de hele dataset ingeladen en vervolgens een function gemaakt die zou moeten filteren. 
```js
  function opschonen (dataNIBUD) {
    console.log("test filter", dataNIBUD)
    return dataNIBUD.inkomen === "2500";
  }
```
Helaas lukte dit niet en liet ik het even zitten. Uiteindelijk wil ik dit wel in mijn code hebben. Ik sprak al met Roy en Sjors en hen was het wel gelukt. Ik kijk binnenkort op hun Github hoe zij dat hebben gedaan. 

Verder leek het mij heel handig als de local storage en de csv file in een "grote" lijst stond in javascript. Ik probeerde deze twee datasets samen te voegen en ook dit kreeg ik niet voor elkaar. Ik denk dat het komt omdat het van verschillende bronnen/soorten zijn. Hier wil ik later nog even onderzoek naar doen als ik tijd heb. 

Zo zag mijn code er uit. Deze code heb ik als voorbeeld gekregen van Deanna. 
```js
  const dataset1 = dataNIBUD;
  const dataset2 = resultsPersoonlijk;

  function dataOphalen() {
    Promise.all([(resultsPersoonlijk), (dataNIBUD)])
      .then(([resultsPersoonlijk, dataNIBUD]) => {
        console.log("hooooi", data)
        const persoonlijkBedrag = Object.values(resultsPersoonlijk)
        const persoonlijkPost = Object.keys(resultsPersoonlijk)
        const nibudPost = dataNIBUD.post
        const nibudBedrag = dataNIBUD.bedrag
        render(data)
      }
    )
    function loadData(resultsPersoonlijk, dataNIBUD) {
      return data
    }
  };
```
### Van csv tot bar chart 
Daadwerkelijk een bar chart te creëren van de dataset ging nog best moeizaam. IK had veel geprobeerd uit mijn oude codes en uit de code van de local storage bar chart. Uiteindelijk kwam ik een link tegen die d.post (in mijn geval) gebruikte. Ik probeerde dat ook en toen werkte het ineens! 
```js
  const nibudBedrag = dataNIBUD => dataNIBUD.bedrag;

  const nibudBedrag = dataNIBUD => d.bedrag;
```
Met de bovenste code werkte ik de hele tijd. Ik veranderde veel kleine dingen in de code maar uiteindelijk lag het aan deze regel. Toen ik het veranderde naar de onderste regen kreeg ik de bar chart! 

![Schermafbeelding 2020-01-18 om 11 33 55](https://user-images.githubusercontent.com/45541885/72662358-7536ac00-39e6-11ea-9f1f-a15002e86595.png)

Nu is het de bedoeling dat de csv bar chart en de local storage bar chart samen gevoegd worden. 

### CSV file opschonen en filteren 
Ik Had mijn csv file al een klein beetje opgeschoond tijdens het inladen. Maar nu wilde ik de hele dataset in een csv file gebruiken. (Ik had eerst een klein stukje gepakt zodat ik alvast kon beginnen met de bar chart) Zodra de database is ingeladen schoon ik de items in de array op.
```js
  .then(data => {
      console.log("ruwe data:", data)
        return data.map(data => {
            return {
              post: data.Post,
              bedrag: Number(data.Bedrag),
              inkomen: Number(data.Inkomen),
              huishouden: data.Huishouden,
              woonsituatie: data.Woonsituatie,
              jaar: Number(data.Jaar)
            }
        })
    })
```
Ik heb er voor gekozen om het inkomen, huishouden, woonsituatie en jaar mee te laten rekenen zodat ik de mogelijkheid heb om daarop te filteren . Inkomen, jaar en bedrag worden omgezet in nummers en de nieuwe data word door getuurd. Met deze dataset ben ik verder gaan werken. Ik heb veel verschillende dingen geprobeerd die ik hieronder allemaal laat zien. 

Deze regel code had ik van Roy: https://github.com/RoyCsuka/nibud/blob/master/src/cleanData.js
```js
    let huishoudenPaar = data.filter(data => data.huishouden == "Paar zonder kinderen");
    console.log("filter huishouden", huishoudenPaar);
```
Dit werkte ook want nu kreeg ik in de console alle items die bij huishouden als waarde "Paar zonder kinderen" hadden. 
Dit had ik nodig om verder te gaan. 

Vervolgens dacht ik dat ik in die array door kon filteren. Dat deed ik met deze code:
```js
    let inkomenBedrag = huishoudenPaar.filter(data => huishoudenPaar.inkomen == 2000);
    console.log("filter inkomen bedrag", inkomenBedrag);
```
Dit werkte niet en ik weet nu ook waarom. Ik moest daar sowieso geen data gebruiken maar huishoudPaar. Dit wist ik nog niet en ik dacht toen dat het probleem was dat ik deze filters in een nieuwe array moest stoppen. Dat probeerde ik met deze code. Ik wilde deze twee filters in een nieuwe array pushen met het idee dat ik hieruit een gefilterde array kreeg op basis van inkomen en huishouden. Ik begrijp nu ook dat dat niet werkt van je moet juist van het gefilterde inkomen het huishouden eruit filteren en niet deze allebei in een array stoppen.
```js
  const lijstje = [];
  lijstje.push(huishoudenPaar);
  lijstje.push(inkomenBedrag);

  console.log("lijstje", lijstje);
```
Omdat ik het toen niet in een nieuwe array kon stoppen dacht ik dat ik het misschien op deze manier kon oplossen
```js
    console.log("in de function", newData);
    let newData = data.filter(data => {
      return data.map(data => {
        data.woonsituatie == "gemiddelde hypotheek";
        data.huishouden == "Paar zonder kinderen";
        data.inkomen === 2000;
      });
    });
```
Ik wilde hier de data zo filteren dat je uiteindelijk alleen de items overhoud die voldoen aan deze eisen. Dit werkte ook niet op deze manier. Bij deze manier weet ik nog steeds niet helemaal waarom dit niet zou werken. 

Daarna probeerde ik weer wat anders. Iets wat ik op stack overflow tegen kwam: https://stackoverflow.com/questions/54961169/how-to-filter-and-map-array-of-objects-in-javascript Dit deed ik allemaal binnen 1 function en misschien was dat een van de problemen waarom het niet werkte. Ik vond deze voorbeeld code ook wel heel lang. De voorbeeld code die ik van Roy had gekregen was veel korter en prettiger om te lezen. Maar op dat moment dacht ik dat ik echt door de data heen moest loopen met een map function zodat ik een nieuwe array terug kreeg waarmee ik verder kon filteren. Ook dit werkte niet. 

```js
const huishoudenPaar = data
  .filter(data => data.huishouden.includes("Paar zonder kinderen"))
  .map(({post,bedrag,inkomen,huishouden,woonsituatie,jaar}) => (({post,bedrag,inkomen,huishouden,woonsituatie,jaar})));

// const huishoudenPaar = data.reduce(data => data.huishouden == "Paar zonder kinderen");
console.log("filter huishouden", huishoudenPaar);

const inkomenBedrag = huishoudenPaar
  .filter(huishoudenPaar => huishoudenPaar.inkomen.includes(2000))
  .map(({post,bedrag,inkomen,huishouden,woonsituatie,jaar}) => (({post,bedrag,inkomen,huishouden,woonsituatie,jaar})));
```

Vervolgens probeerde ik deze code: 
```js
function opschonen(data){
  const inkomenBedrag = data.filter(data => data.inkomen == 2000);
  console.log("filter inkomen bedrag", inkomenBedrag);
  test(inkomenBedrag);
  return inkomenBedrag;
};


function test(inkomenBedrag){
  const huishoudenPaar = inkomenBedrag.filter(inkomenBedrag => inkomenBedrag.huishouden == "Eenouder met 1 kind");
  console.log("filter huishouden", huishoudenPaar);
};
```
In de functions heb ik het stukje code van Roy in gezet vervolgens stuur ik die array door naar de andere function. Eerst kreeg ik een lege array terug in de console. Ik begreep niet hoe dat kon en kwam er achter dat er geen combinatie was met inkomen: 2000 en huishouden: paar zonder kinderen. Ik ben in de console gaan zoeken (in de ruwe array) naar een kloppende combinatie en kwam erachter dat sommige gegevens in de items helemaal niet kloppen. Ik ben in de CVS file gaan kijken en ik denk dat het komt omdat telefoon tv en internet in de titels komma's heeft. Dit heb ik in excel aangepast zodat de csv file zonder problemen gescheiden kan worden door komma's. Ook waren sommige vakjes in de excel leeg waardoor alles op begon te schuiven. Dit heb ik gefixed door er nulletjes van te maken. Deze waardes gaan wij in het grafiek niet gebruiken dus het is niet erg om 0 voor te zetten. Bij inkomen waren er lege vakjes onder bedrag wat betekend dat mensen die daaronder vielen eigenlijk geen inkomen hadden. Dus een 0 kan daar prima staan. Verder was het ook een probleem dat ik twee == had staan ipv een. Dat zorgde ook voor niet correcte arrays
```js
// Dit had ik eerst
const inkomenBedrag = data.filter(data => data.jaar == 2019);
// Toen ik dit deed kreeg ik wel alle juiste data
const inkomenBedrag = data.filter(data => data.jaar = 2019);
```

### Twee bar charts samen voegen
Ik heb nu twee losse bar charts gemaakt en wil deze samen voegen. Eerst heb ik beide array's in de function gezet waar ik de bar chart in maak. 

Om twee losse bars te maken heb ik twee x-assen gemaakt. De domains moesten allebei anders en per "bar chart" geef ik een andere xScale aan die erbij hoort. 
```js
  //per post een bar maken
  const xScalePersoonlijk = d3.scaleBand()
  .domain(resultsPersoonlijk.map(function(d){return d.post}))
    // .domain(xValue)
    .range([0, innerWidth])
    .padding(0.2);

    //per post een bar maken
  const xScaleNibud = d3.scaleBand()
    .domain(schoneData.map(function(d){return d.post}))
    .range([0, innerWidth])
    .padding(0.2);
```
Nu zag de bar chart er zo uit en dat is helemaal niet handig. 

![Schermafbeelding 2020-01-20 om 17 27 34](https://user-images.githubusercontent.com/45541885/72742562-48cb8d00-3baa-11ea-8d01-9e8bcc5c526e.png)

Ik dacht dat het misschien handig was om de fill leeg te laten en de stroke een kleur te geven. Toen ik dat deed vond ik het niet mooi dat de stroke over de assen viel aan de onderkant. Ik kon nergens vinden hoe je dat op kan lossen dus het leek mij leuk om in plaats van rect's te gebruiken lines te maken. 

![Schermafbeelding 2020-01-20 om 17 31 51](https://user-images.githubusercontent.com/45541885/72742798-c7282f00-3baa-11ea-9e2f-adf1a2a667ef.png)

De lines had ik gemaakt met dit stukje code:
```js
  g.selectAll('.lineNibud')
    .data(schoneData)
    .enter().append("path")
    .attr('class', 'lineNibud')
    .attr("d", function(d){
      //volgonde is x, y 
      // m = verplicht. Een path moet beginnen met een m anders word er niks gemaakt. 
      // nu beginnen ze op de x-as helemaal onderaan
      let makeLineValues = 'm' + xScaleNibud(d.post) + ',' + innerHeight;
      //v = verticaal, alle lijnen worden nu verticaal gemaakt. Ik zet er een - voor zodat het omhoog gaat ipv naar beneden
      makeLineValues += 'v' + '-' + (innerHeight - yScale(d.bedrag));
      //h = horizontaal, alle lijnen die ik nu maak worden horizontaal gemaakt.
      makeLineValues += 'h' + xScale.bandwidth();
      //v = verticaal, alle lijnen worden nu verticaal gemaakt. Nu staat er geen - voor want ze gaan onaar beneden
      makeLineValues += 'v' + (innerHeight - yScale(d.bedrag))

    console.log(makeLineValues);
    return makeLineValues
  });
```

Nu ziet de grafiek er zo uit. De lijnen op de x as zijn weg want in de code hierboven heb ik die niet getekend. 

![Schermafbeelding 2020-01-20 om 17 35 07](https://user-images.githubusercontent.com/45541885/72743298-add3b280-3bab-11ea-9176-66451f49fc27.png)

Ik had eerst ook het probleem dat de y as niet mee schaalde. Dit zie je niet in de screenshots maar het zag er eerst zo uit. 

![Schermafbeelding 2020-01-20 om 17 41 45](https://user-images.githubusercontent.com/45541885/72743584-40745180-3bac-11ea-8adf-998288fb82c7.png)

Door deze regels code schrijven kreeg ik het voor elkaar om twee losse arrays samen te voegen naar een grote array. Dit gebeurd door concat. Dit heb ik alleen nodig om de hoogte van de y as te berekenen. 
```js
const combinedArrays = schoneData.concat(resultsPersoonlijk);
console.log(combinedArrays);

const yScale = d3.scaleLinear()
   .domain([0, d3.max(combinedArrays, function(d){return d.bedrag})])
   .range([innerHeight, 0]);
```
Nu heb ik een y as die mee schaalt op de hoogste waarde. Voor dit idee heb ik wel mijn local storage array aan moeten passen. Die ziet er nu zo uit: 
```js
//dit is een deel van de array die ik maak
const resultsPersoonlijk = [
    {
      post: "gas",
      bedrag: gasData,
    },
    {
      post: "elektriciteit",
      bedrag: elektriciteitData
    },
    {
      post: "water",
      bedrag: waterData
    },
    {
      post: "lokale lasten",
      bedrag: lokaleLastenData
    },
```
### Assen omdraaien
Om de asses op te draaien heb ik alle xScales en yScales omgedraaid. Da=it was niet heel moeilijk en ik hield een voorbeeld erbij die ik voor een ander project heb gebruikt. De voorbeeld code kan je hier zien: https://github.com/ManoukK/Frontend-data/wiki/Visualisatie-maken-in-D3-(proces)

### Min waardes in een grafiek 
Aan hey begin van dit project had ik al een grafiek gemaakt in D3 die erg leek op het voorbeeld. Mijn huidige grafiek laat geen min waardes toe dus daar heb je wat regels code voor nodig zodat dit wel mogelijk is. De code die ik al eerder had geschreven staat hier: https://vizhub.com/ManoukK/22871b7351294b42aeb61a5af5d2e1c2
Dit is het voorbeeld die ik gebruikte: https://bl.ocks.org/mbostock/2368837

Dankzij deze regels code worden er negatieve waardes geaccepteerd: 
```js
const xScale = d3.scaleLinear()
    // zorgt ervoor dat bedragen in de min kunnen staan. 
    .domain(d3.extent(procentenArray, function(d){return d.bedrag}))
    .range([0, innerWidth]);
```
Extent zorgt ervoor dat de minimale waarde en de maximale waarde uit een array word berekend. De domain word daar op aangepast. Dit werkt anders dan d3.max, die kijkt alleen naar de maximale waarde en de minimale is standaard 0, tenzij je handmatige de minimale waarde aanpast. 

### Procentuele berekening maken
Dankzij Laurens kwam ik eruit hoe ik de bedragen om moest rekenen naar procenten die in de min en in de plus kunnen vallen. 
De berekening ging als volgt: 
- eigenBedrag : nibudAdvies = A
- A - 1 = B
- B x 100 = procent

In code moest het in deze volgorde. Eerst probeerde ik stap 1 en dat ging al stroef. Deze drie manieren had ik geprobeerd. 
```js
const delenDoorElkaar = resultsPersoonlijk.map(function(d){return d.bedrag}) / schoneData.map(function(d){return d.bedrag})
```

```js
const delenDoorElkaar = resultsPersoonlijk.map(function(d){return d.bedrag / schoneData.map(function(d){return d.bedrag})})
```

```js
const eigen = resultsPersoonlijk.map(function(d){return d.bedrag});
const nibud = schoneData.map(function(d){return d.bedrag});
const delenDoorElkaar = eigen / nibud;
```

Als ik deze manieren in de console zag kreeg ik terug dat het geen nummers waren (NaN). Ik weet niet zo goed wat ik hier fout doe maar dit stukje code lukte wel:

```js
  const eigen = resultsPersoonlijk.map(function(d){return d.bedrag})
  const nibud = schoneData.map(function(d){return d.bedrag})

  const gasBerekening = ((eigen[0] / nibud[0]) - 1) * 100;
```
Het probleem is wel dat ik dit 17 keer moet schrijven en het moet pushen in een array. Beetje omslachtig maar ik weet niet hoe ik het anders moet oplossen. In de console krijg ik nu wel bedragen terug met heel veel cijfers achter de komma. Dit heb ik nu opgelost met math.round.
```js
  const gasBerekening = Math.round(((eigen[0] / nibud[0]) - 1) * 100);
```

Nu ik alle goede berekeningen had, kwam ik erachter dat de berekeningen soms helemaal niet kloppen. Zo had ik bijvoorbeeld zelf 200 euro aan schoolkosten berekend en nibud adviseerde 5. 200:5=50-1=49*100= 3900%. Dat klopt natuurlijk helemaal niet maar stel iemand vult zoiets in dan moet ik wel in mijn code al iets schrijven wat die error vermijd. De grafiek zag er dan nu ook zo uit: 

![Schermafbeelding 2020-01-21 om 16 18 37](https://user-images.githubusercontent.com/45541885/72817646-6b24df80-3c6a-11ea-95fc-f9663795b6c0.png)

Om dit probleem te voorkomen moet ik bij elke rekensom dit eronder schrijven. 
```js
const gasBerekening = Math.round(((eigen[0] / nibud[0]) - 1) * 100);
  if (gasBerekening >= 1000){gas = gasBerekening / 10;} 
  else {gas = gasBerekening};
```
Dit zijn wel weer extra regels code maar zo vermijd ik wel deze error. Nu ziet de bar chart er zo uit en dat is al veel beter leesbaar dan de vorige versie

![Schermafbeelding 2020-01-21 om 18 52 50](https://user-images.githubusercontent.com/45541885/72829532-3ff8bb00-3c7f-11ea-9b09-a4d34d51845c.png)

### Negatieve en positieve kleuren
Dankzij het voorbeeld (https://bl.ocks.org/mbostock/2368837) hierboven is het ook gelukt om de negatieve waardes een andere kleur te geven dan de positieve. Als je een rect aanmaakt moet de deze regel code als class meegeven.
```js
.attr("class", function (d) {return "bar bar--" + (d.bedrag < 0 ? "negative" : "positive")})
```
Hier word gekeken of de waarde onder of boven de 0 uitkomt. Aan de hand van die uitkomst word er een class aan toegevoegd. Deze twee classes moet je nog wel stylen in css en dat doe je op deze manier. 
```css
.bar--positive {
    fill: darkorange;
  }
  
.bar--negative {
    fill: steelblue;
  }
```
Nu heeft de bar chart twee verschillende kleuren!

## Puntjes op de i 
Om de bar chart nog mooier te maken heb ik een aantal kleine dingen toegevoegd. 

### % teken op de x as
Om de procenten op de x as te zetten heb ik mijn code verdeelt met const. Eerst werkte ik met g.append alleen om dat de procenten-teken erachter te krijgen is best lastig. Eerst heb ik een const aangemaakt die de x as maakt en vervolgens heb ik een xAxis const aangemaakt die er voor zorgt dat de x as binnen de g(svg group) valt.  
```js
  const xAxisMaker = d3.axisBottom(xScale);

  const xAxis = g.append('g')
    .call(xAxisMaker);

  xAxis.attr('transform', `translate(0,${innerHeight})`);
  xAxis.selectAll('text')
    .attr('y', 15)
    .style('font-size', '1em')
```
Vervolgens voeg ik deze regel toe. Hiermee zorg je ervoor dat het tickFormat (de cijfers in de x as) een bepaalde waarde krijgt. Je hebt veel verschillende stukjes code voor veel verschillende formats maar je kan ook gewoon een karakter achter de waardes plaatsen. Dit heb ik gedaan omdat ik geen goede format kon vinden voor procenten zonder dat ik cijfers achter de komma krijg. 
```js
xAxisMaker.tickFormat(function(d){return d + "%"});
```

### Achtergrond lijnen 
Na het stukje code voor het procenten teken heb ik met datzelfde stukje code ook achtergrond lijnen gemaakt. 

Deze regel zorgt ervoor dat er lijnen komen bij de ticks op de x as. Ik heb aangegeven dat ze zo hoog moeten worden als de innerHeight en met een - er voor lopen de lijnen omhoog in plaats van naar beneden. 
```js
  xAxisMaker.tickSize(-innerHeight);
```
![Schermafbeelding 2020-01-23 om 16 07 36](https://user-images.githubusercontent.com/45541885/72996177-89214a00-3dfa-11ea-9e16-65cc85d135ab.png)

### Bar charts gesorteerd
Om de bars te sorteren op hoogste naar laagste waarde heb ik deze regel code gebruikt:
descending zorgt ervoor dat het van hoog naar laag gaat. Je hebt ook ascending en die doet het omgekeerde. Dankzij de function sort word de cleanData array opnieuw gesorteerd. 
```js
  cleanData.sort(function(a, b) {return d3.descending(a.bedrag, b.bedrag)});
```

![Schermafbeelding 2020-01-23 om 16 12 28](https://user-images.githubusercontent.com/45541885/72996528-3005e600-3dfb-11ea-8707-68b8fcdfaf10.png)

### Tooltip met meer informatie
Ook wilde we een tooltip die de gebruiker meer informatie kan geven. We wilde in de tooltip kunnen zien welk bedrag je hebt uitgegeven en wat het Nibud adviseert om uit te geven. Dat heb ik op deze manier op gelost: 

Eerst moest ik ervoor zorgen dat in de array waarmee ik de bar chart maak ook de data in komt te staan van het Nibud en wat je zelf in het formulier hebt in gevuld. Dat deed ik door deze onderste twee regels toe te voegen aan de array waarmee ik te werk ga. dit [0] betekend dat het de eerste item uit de array is. Dit kan ik veilig doen omdat de array's op goede volgorde staan en omdat ik de array van het Nibud al helemaal klein het gemaakt tot ik alleen nog de nodige dingen overhou. 
```js
const cleanData = [
    {
      post: "Gas",
      bedrag: gas,
      eigenBedrag: personalSpending[0],
      nibudAdvies: nibudSpendingAdvice[0]
    },
```
Vervolgens heb ik de tooltip gemaakt dankzij deze link: https://bl.ocks.org/alandunning/274bf248fd0f362d64674920e85c1eb7
De tooltip functie "plak" je aan het stukje code waar je je bar chart maakt. Dat ziet er zo uit:
```js
 .on("mousemove", function(d){
      tooltip
        .style("left", d3.event.pageX - 50 + "px")
        .style("top", d3.event.pageY - 110 + "px")
        .style("display", "inline-block")
        .html((d.post) + "<br>" + "<br>" + "Advies: " + '€' + (d.nibudAdvies) + "<br>" + "Uitgegeven: " + '€' (d.eigenBedrag));
    })
    .on("mouseout", function(d){ 
      tooltip
        .style("display", "none");
    });   
```
bij .style geef je aan wat de afstand moet zijn tussen de tooltip en jouw muis. In .html zet je neer wat je wilt zien in de tooltip en voor enters gebruik je een break element. Verder heb je ook de code nodig die de tooltip weg haalt als je er niet over heen hovert. Dat gebeurd bij mouse out. 

Om de tooltip te laten werken moet je het wel eerst aanroepen boven in de function met deze code:
```js
const tooltip = d3.select("body").append("div").attr("class", "toolTip");
```

Ook is het belangrijk dat je css code er in hebt staan want anders zie je de tooltip niet terwijl het wel misschien werkt. Ik heb deze standaard code erin gezet uit het linkje en het aangepast op eigen smaak. 
```css
.toolTip {
    position: absolute;
    display: none;
    min-width: 80px;
    height: auto;
    background: none repeat scroll 0 0 #ffffff;
    border: 1px solid #707070;
    padding: 14px;
    text-align: center;
    color: #707070;
}
```

en dan krijg je dit te zien: 
![Schermafbeelding 2020-01-23 om 16 26 35](https://user-images.githubusercontent.com/45541885/72997819-28474100-3dfd-11ea-9c6b-7f30a5695ac4.png)
