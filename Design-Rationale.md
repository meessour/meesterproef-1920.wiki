Bij elk medicijn zit altijd een bijsluiter. In deze bijsluiter staat relevante informatie dat betrekking heeft tot het medicijn. Deze betreft onder andere de dosering en ingrediënten die in sommige gevallen cruciaal zijn om te weten voor een medicijngebruiker. Nu kan het zo zijn dat deze bijsluiter verloren raakt en deze informatie niet meer te vinden valt, wat doe je dan?

Gelukkig kan je op basis van het registratie nummer de bijsluiter achterhalen. Via deze app is het mogelijk om deze bijhorend informatie op te zoeken. Om dit proces te versoepelen is het mogelijk om via de camera van het toestel van de gebruiker (indien deze aanwezig is), het nummer te scannen. Voor het scannen maakt de app gebruik van een techniek genaamd Optical Character Recognition (OCR), meer hierover later. Wat de naam al impliceert, het maakt het mogelijk om een foto te verwerken en tekst te herkennen. Deze tekst wordt verwerkt door de app en gecontroleerd of het een registratie nummer van een medicijn bevat. Als zo’n nummer is gedetecteerd, wordt er van een externe bron de bijsluiter opgehaald. Deze wordt vervolgens weer getoond aan de gebruiker. De gebruiker is ook in staat om het registratie nummer handmatig in te typen.

### De code

Zodra de gebruiker de site laadt worden er in de achtergrond “workers” geactiveerd. Deze workers verwerken de screenshots/snapshots tot tekst. Zodra deze geladen zijn wordt de knop om de camera aan te zetten ingeschakeld, zie afbeeldingen hieronder.



Wanneer de gebruiker op deze knop klikt word er een functie aangeroepen. Deze functie stelt vast welke camera’s de gebruiker allemaal tot zijn/haar beschikking heeft, zie code hier beneden.

function setCameraDevices() {
    return navigator.mediaDevices.enumerateDevices()
        .then(function (devices) {)
      }
}

Dit is belangrijk want navigator.mediaDevices wordt hier aangeroepen en bevat informatie over de beschikbare media apparaten van het toestel. Voordat de app deze informatie kan vergaren moet de gebruiker toestemming hebben gegeven hiervoor. Als dit nog niet gedaan is wordt dit gevraagd. Als er meerdere camera’s zijn wordt er een knop getoond om te wisselen tussen deze. 

Zodra de camera is ingeschakeld worden er snapshots gemaakt en verwekt. Zodra een snapshot verwerkt is wordt er weer een snapshot gemaakt en verwekt etc., dit werkt als een loop (zie einde van promise in de code hier beneden die voor de loop zorgt). Er zit een minimale interval van 2000 ms op om een gegarandeerde “pauze” te hebben.

```JavaScript
finally(() => {
            // interval in millisecconds per screencapture
            setTimeout(takeSnapshots, 2000);
        })

```

De library die gebruikt wordt heet Tesseract.js en maakt het implementeren van de OCR functionaliteit erg makkelijk. Het verwerken en vergaren van tekst uit een afbeelding kan in 1 regel code geschreven worden, zie code hieronder.

```JavaScript
try {
        const data = await worker.recognize(image);
        text = data.data.text
    } catch (e) {
        console.log(e)
    }

```
Zodra er tekst is gevonden wordt er gecheckt of het een registratienummer bevat op basis van een REGEX. Zie deze functie hier onder. Vervolgens wordt dit nummer verzonden naar de server en wordt er gezocht of het nummer bestaat. Als het registratienummer wordt herkent stuurt de server de bijsluiter terug en toont dit aan de gebruiker (zie afbeelding bovenaan README van repo).

```JavaScript

function getRegistrationNumberFromText(text) {
    text = removeWhiteSpaceFromText(text)
    // RegEx for getting registration numbers starting with either "RVG", "RVH" or "EU/" and ending with a number
    const rx = /(RVG|RVH|EU\/)\d+(\d+|\/|\=)+/
    const arr = rx.exec(text);
    return arr ? arr[0] : undefined;
}
```