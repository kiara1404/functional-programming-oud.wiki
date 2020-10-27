Map() en filter() zijn ingebouwde higher order functions in JavaScript ES6.      
Ik heb de [video's van Fun Fun Functions](https://www.youtube.com/watch?v=BMUiFMZr7vk&t=184s) gekeken hierover en de code overgenomen zodat ik er zelf een beetje mee kon 'spelen', op deze manier snap ik precies wat elke regel code doet.      

### **Filter**
Op w3school wordt de filter methode uitgelegd als: 
> The filter() method creates an array filled with all array elements that pass a test (provided as a function).    

Dit houdt in dat de filter methode verwacht dat de callback functie een 'true' or 'false' waarde meegeeft om te bepalen of deze meegenomen moet worden in de nieuwe array.

```javascript
let isCat = function(animal){ 
    return animal.species === 'cat';
}; // functie checkt of er katten in de array zitten.

let cats = animals.filter(isCat); // wanneer er katten zijn, worden deze in een nieuwe array gestopt
console.log(cats) 
```


### **Map**
MDN definieert de map methode op deze manier:
> The map() method creates a new array populated with the results of calling a provided function on every element in the calling array.

Dit houdt in dat de map methode over elk item in de array gaat, daar de meegegeven functie uitvoert en deze in een nieuwe array zet.

```javascript
let names =  animals.map(function(animal) {
    return animal.name + ' is a very good' + animal.species
})
console.log(names)

```


### Sources