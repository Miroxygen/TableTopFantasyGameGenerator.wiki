# Manual tests

## UC1 Randomize a random fantasy character

### Specifikation

**Huvudscenario**
1. Skapa en ny instans av klassen "FantasyCharacter"
2. Skapa en ny variabel som använder funktionen "getRandomCharacter" frå klassen "FantasyCharacter".
3. En ny slumpmässig karaktär finns nu på variabeln.

**Alternativa scenarion**

3b. Det skapas ingen slumpmässig karaktär.

### Scenario

**Testfall 1.0**

Create a new random fantasy character.

Input.

* Import the CharacterGenerator.
* Create a new CharacterGenerator.
* Create a new variabel with the attached value of the function named getCharacter.
* Log your new character.

Output. 

* New varibel, exempel, const character = characterGenerator.getCharacter()
* New character. { Name: "Rashunur", Race: "half-orc", Class: "ranger", Traits: "Strength 9, Charisma 10, Dexterity 10, Intelligence 3,\n        Wisdom 7, Constituion 1" } You will be probably get different values, but the object should have the same structure.

## UC2 Randomize a fantasy monster.

### Specifikation

**Main scenario**
1. Create a new instance of the class "FantasyMonster"
2. Create a new variabel that uses the function "getRandomMonster" from the class "FantasyMonster".
3. A new random monster is attached to the variabel.

**Alternative scenarios**

3b. No new random monster is created.

### Scenario

**Testcase 1.0**
Create a new random monster.

Input. 

* Import the MonsterGenerator.
* Create a new MonsterGenerator.
* Create a new variabel with the attached value of the function named getRandomMonster.
* Log your new monster.

Output.

* New variabel, example, const monster = monsterGenerator.getRandomMonster().
* New monster : { Type: "Humanoid", Subtype: "Blood witch", Traits: "Strength 7, Charisma 8, Dexterity 7, Intelligence 8,\n        Wisdom 3, Constituion  6", NormalAttack: "Swordslash", LegendaryAttack: "Serrating staff" } Yours will proabably be different, but the bjects structure should be the same.


~~## UC3 Randomize a fantasy map.~~

~~**Main scenario**~~
~~1. Create a new instance of the class "FantasyMap"~~
~~2. Create a new variabel that uses the function "getRandomMap" from the class "FantasyMap".~~
~~3. A new random map is attached to the variabel.~~

~~**Alternative scenarios**~~

~~3b. No new random map is created.~~
The map did not become anything else but an HTML class, so I will cover it in UC4 instead.

## ### UC4 Create an HTML component from the randomized generator-classes.

**Main scenario**

1. Create a new instance of the "getRandomizedFantasyContent".
2. Use either the function getMap, getCharacter or getMonster and put an HTML element as a parameter (the HTML element you 
wish to attach the HTML fantasycomponent).
3. The chosen HTML component is attached to the HTML element and can be viewed on a page.

**Alternative scenarios**

3b. No HTML component is attached to the HTML element.

# Automatic tests

Automatic tests can be found in the "test" branch. 