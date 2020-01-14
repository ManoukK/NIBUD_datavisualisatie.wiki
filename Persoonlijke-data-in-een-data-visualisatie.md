# mijn proces
### Wat is local storage?
- welke filmpjes heb ik gekeken om erachter te komen wat het is?
- wat is het precies? 
- werkt het met forms?
- kan ik het omzetten naar json?

### Hoe heb ik mijn eigen local storage opgezet?
- welke filmpjes heb ik gekeken?
- welke code heb ik geprobeerd?
Deze code werkte niet 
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

test
localStorage.setItem("hoi", "manouk");
```
### Hoe heb ik deze data naar een visualisatie gestuurd?
- vertellen over: de data in de local storage kan je niet gelijk in een array of object zetten. Door setItem vertel je de local storage wat de value en key moet zijn als je de data ergens anders in wilt stoppen moet je gebruik maken van getItem.

Je krijgt de data uit de local storage door getItem. Vervolgens moet je het parsen naar json. Deze code hieronder werkte niet. Ik wist niet waarom dus heb ik wat anders geprobeerd. 
```js
//test 1
let dataKrijgen = localStorage.getItem("inkomen", "huishouden");
let data2 = JSON.parse(dataKrijgen);
console.dir(data2);
console.log(dataKrijgen);
``` 

Toen probeerde ik dit: 
(lijst met alles const's)
Eerst maakte ik allemaal const's aan die aangaven dat ik items wil vanuit mijn local storage. Dit deed ik allemaal in een andere const zodat ik hieronder een array kon maken met objecten. Elk object had een key (de naam van het object) en een value (de waarde die erbij hoort). 
(array)

In mijn console zag het er zo uit
(console met array (nummers zijn nog strings))

Ik was bang dat dit niet ging werken omdat het niet op de code leek waar ik eerder mee werkte. Ik wist toen ook nog niet dat je de keys en values kan aanspreken (wat ik toen nodig had om door te gaan). Ik dacht dat je alleen de values kon oproepen door .value. 

Vervolgens maakte ik de structuur van de array anders. 
(nieuwe array met 0: post:.. bedrag:.. ect)
Deze structuur leek heel erg op de code die ik al kende alleen nu was het probleem dat ik ze niet kon selecteren met .value. https://javascript.info/keys-values-entries Hier las ik dat je de values en keys kon krijgen uit de objects. Dit is wat ik nodig had een paar stappen terug. Ik ging terug naar mijn oude code en probeerde nu de keys en values te loggen. Dit werkte en in de console zag het er nu zo uit. 
(screenshot met console keys en values)
(code die erbij hoort)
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
(array met nummers en keys)
De bedragen zijn nu gelijk omgezet naar nummers en zo hoef ik niet nog een stukje code te schrijven die dat wel omzet naar nummers. De code voor het parsen ziet er zo uit: 
(code met JSON.parse)