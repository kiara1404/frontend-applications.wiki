## Wat zijn hooks?
Hooks zijn functies die ervoor zorgen dat je states en lifecycle features kan implementeren. De state is een built-in React object dat wordt gebruikt om bepaalde data in op te slaan. Dit kan dus ook veranderen, bijvoorbeeld door een response van een gebruiker pf een system-generated event.


## **Waarom hooks?**
Voorheen moest stateful logic ( data dat verandert binnen de applicatie ) binnen een class constructor gestopt worden. Dit zorgde ervoor dat er een spinnenweb van higher order comonents in elkaar genest werden. Dit was erg onhandig en is uiteindelijk verbeterd met de introductie van Hooks.

## **Voorbeeld useState()**
In het voorbeeld hieronder zie je dat er twee variabelen worden gemaakt met useState(0). Hiermee bedoelen we dus dat de waarde 0 is. Je kan ook meerdere keren useState() gebruiken binnen een functie. 
count is 0. Wanneer je deze waarde wil aanpassen, gebruik je setCount, zoals hier beneden. Wanneer de gebruiker klikt, setCount wordt aangeroepen met een nieuwe waarde en React re-renders het component met de nieuwe count waarde.
```js
function Example() {
  // Declare a new state variable, which we'll call "count"
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}
```

### Voorbeeld useEffect()
> The effect Hook lets you perform side effects in function components.
Binnen mijn applicatie heb ik useEffect gebruikt om data te fetchen. 
```js
    useEffect(() => {
        const endpoint = 'https://opendata.rdw.nl/resource/r3rs-ibz5.json'
        let selectedColumn = 'paymentmethod';
        // Vincent heeft mij geholpen met functie x
        function x(areacode) {
            getDataSet(endpoint)
                .then((data) => {
                    if (areacode) { data = data.filter(stad => stad.areamanagerid == areacode) }

                    console.log(data)

                    data = filterData(data, selectedColumn)
                    data = allDataToLowerCase(data)
                    data = cleanCreditcard(data)
                    data = cleanPin(data)
                    data = cleanCash(data)
                    data = cleanChip(data)
                    data = cleanEverythingElse(data)
                    data = countedValues(data)
                    data = mergeData(data)

                    return data

                })
               }
             }, [])
```
de lege array die je onderaan de code ziet, betekent dat de code alleen bij first load renders. Wanneer je dit leeg laat, wordt de code on every render gerunt.

### Voorbeeld useRef()
Ik heb in mijn code ook useRef() gebruikt. Dit zorgt ervoor dat er een variabel gecreëerd wordt zodat React weet welk DOM element de d3 content zal bezitten.
```js
    const d3Chart = useRef()
  <svg ref={d3Chart}></svg>

```
### Bronnen
[https://www.youtube.com/watch?v=TNhaISOUy6Q]()     
[React Hooks](https://reactjs.org/docs/hooks-intro.html)    
[State](https://www.simplilearn.com/tutorials/reactjs-tutorial/reactjs-state)