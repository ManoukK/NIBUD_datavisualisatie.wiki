# mijn proces
### Wat is local storage?
- welke filmpjes heb ik gekeken om erachter te komen wat het is?
- wat is het precies? 
- werkt het met forms?
- kan ik het omzetten naar json?

### Hoe heb ik mijn eigen local storage opgezet?
- welke filmpjes heb ik gekeken?
- welke code heb ik geprobeerd?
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

```js
//test 1
let dataKrijgen = localStorage.getItem("inkomen", "huishouden");
let data2 = JSON.parse(dataKrijgen);
console.dir(data2);
console.log(dataKrijgen);
``` 