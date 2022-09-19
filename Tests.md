# Manual tests

### UC1 Randomize a random fantasy character

**Huvudscenario**
1. Skapa en ny instans av klassen "FantasyCharacter"
2. Skapa en ny variabel som använder funktionen "getRandomCharacter" frå klassen "FantasyCharacter".
3. En ny slumpmässig karaktär finns nu på variabeln.

**Alternativa scenarion**

3b. Det skapas ingen slumpmässig karaktär.

### UC2 Randomize a fantasy monster.

**Main scenario**
1. Create a new instance of the class "FantasyMonster"
2. Create a new variabel that uses the function "getRandomMonster" from the class "FantasyMonster".
3. A new random monster is attached to the variabel.

**Alternative scenarios**

3b. No new random monster is created.

### UC3 Randomize a fantasy map.

**Main scenario**
1. Create a new instance of the class "FantasyMap"
2. Create a new variabel that uses the function "getRandomMap" from the class "FantasyMap".
3. A new random map is attached to the variabel.

**Alternative scenarios**

3b. No new random map is created.

### UC4 Create an HTML component from the randomized generator-classes.

**Main scenario**

1. Create a new instance of the "getRandomizedFantasyContent".
2. Use either the function getMap, getCharacter or getMonster and put an HTML element as a parameter (the HTML element you 
wish to attach the HTML fantasycomponent).
3. The chosen HTML component is attached to the HTML element and can be viewed on a page.

**Alternative scenarios**

3b. No HTML component is attached to the HTML element.

# Automatic tests

Automatic tests can be found in the "test" branch. 