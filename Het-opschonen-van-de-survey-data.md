Ik ben begonnen met een beetje orienteren en 'spelen' met de code zodat ik bekend word met hoe je data kan opschonen. 

Hier heb ik  ik de de antwoorden die woorden bevatten, allemaal kleine letters gemaakt.
```javascript
     let toLowerCase = surveyAnswers.map(answers => answers[onderwerpNaam].toLowerCase())
     console.log(toLowerCase)
```
Om verder te oefenen wil ik het antwoord 'Geen studieschuld' vervangen door 'n.v.t.'. Ik heb eerst zelf geprobeerd om de antwoorden te selecteren met .startsWith('g') maar het lukte mij niet. Ik heb dit toen in mijn support groepje voorgelegd en Vincent heeft mij met deze code geholpen. 

```javascript
      let filterData = [] // nieuwe array om de resultaten in te doen

      lowerCaseData.forEach(newData => {  // loopt over de antwoorden
   
          if(newData.startsWith('g')){    // kijkt welke antwoorden met de 'g' beginnen
              console.log(newData);      // check om te kijken of het goed gaat
              newData = 'n.v.t.';        // vervangende data
              filterData.push(newData).  // wordt in de nieuwe array gezet
           }
           else{
            filterData.push(newData)    de rest wordt ook naar de nieuwe array gepusht
          }
      })
      console.log(filterData)
```
### Tweede column cleanen
##### Lege antwoorden verwijderen
```javascript
alleAntwoorden = getAnswerforQuestion(surveyAnswers,onderwerpNaam).filter(Boolean);
```
##### oefenen met simpelere data zodat ik de code begrijp

```javascript
// Zin/antwoorden opsplitsen in array van woorden
// loop over de array van woorden
// Van elk nieuw woord in de array moet de eerste letter een hoofdletter worden
// Breng de woorden weer samen in een zin

//oefenen met simpelere data:

const heleZin = 'Dit is een hele zin'; 

//splitsen:
const zinGesplitst = heleZin.split(" ");
console.log(zinGesplitst) // controle in console

const hoofdLetters = zinGesplitst.map(function(word) {
    return word[0].toUpperCase() + word.substring(1)
})

console.log(hoofdLetters.join(" ")) 

```
##### oefenen met één antwoord uit de survey data
```javascript

//oefenen met een antwoord van de survey data
onderwerpNaam = "lievelingsMuziekNummer";
let onderwerp = getAnswerforQuestion(surveyAnswers,onderwerpNaam);
console.log(onderwerp);

heleZin = onderwerp[0]
console.log(heleZin)
let zinGesplitst = onderwerp[0].split(" ") 

let hoofdLetters = zinGesplitst.map(function(hoofdletter) {
    return hoofdletter[0].toUpperCase() + hoofdletter.substring(1)
})
console.log(hoofdLetters)

let samenvoegen = hoofdLetters.join(" ");
console.log(samenvoegen)
```
Ik wist niet zo goed waar ik moest beginnen om ervoor te zorgen dat ik over alle antwoorden in de column kon loopen. Ik wist dat ik er een functie van moest schrijven en iets met .forEach() kon doen maar dit lukte mij niet zelf. Toen heb dit voorgelegd in mijn supportgroepje en hebben Vincent en Roeland mij geholpen om tot een goed werkende functie te komen.    
```javascript
function zinnenSplitsen(){
  let gesplitseAntwoorden = alleAntwoorden.forEach(inzending => {
    let zinGesplitst = inzending.split(" ");

    let hoofdLetters = zinGesplitst.map(function(hoofdletter) {
        return hoofdletter[0].toUpperCase() + hoofdletter.substring(1)
        
        
    })
    let samenvoegen = hoofdLetters.join(" ");
    console.log(samenvoegen)
  })
}
zinnenSplitsen()
```

### Bronnen
Pit, C. (2020, 26 augustus). How to Capitalize the First Letter of Each Word in JavaScript – a JS Uppercase Tutorial. Geraadpleegd op 27 oktober 2020, van https://www.freecodecamp.org/news/how-to-capitalize-words-in-javascript/    

Remove empty elements from an array in Javascript. (2008, 11 november). Geraadpleegd op 27 oktober 2020, van https://stackoverflow.com/questions/281264/remove-empty-elements-from-an-array-in-javascript


