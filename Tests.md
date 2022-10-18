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

## UC4 Create an HTML component from the randomized generator-classes.

### Input

**Main scenario**

1. Create a new instance of the "getRandomizedFantasyContent".
2. Use either the function getMap, getCharacter or getMonster and put an HTML element as a parameter (the HTML element you 
wish to attach the HTML fantasycomponent).
3. The chosen HTML component is attached to the HTML element and can be viewed on a page.

**Alternative scenarios**

3b. No HTML component is attached to the HTML element.

### Scenario

Prequal to all testcases here is that you have the FantasyContentGenerator imported
and have created a new instance of the class, and in your HTML documet create a **_new_** 
element where you wish to attach the fantasy component.


**Testcase 1.0 Create a character component**

Input.

* Use the function connectCharacterCard from the FantasyContentGenerator, add your
new HTML element in the parameter.
* Click on the circle.

Output.

* You should see a new circle on your document.
![Skärmbild 2022-09-26 135541](https://user-images.githubusercontent.com/89847326/192271036-9370ee4a-5f9d-4bc0-8662-0a7c2352afee.png)

* You should see the card. 
![Skärmbild 2022-09-26 140201](https://user-images.githubusercontent.com/89847326/192271293-321f6ea8-6d8b-428a-933e-c134e20bfdad.png)



**Testcase 2.0 Create a monster component**
Input.

* Use the function connectMonsterCard from the FantasyContentGenerator, add your
new HTML element in the parameter.
* Click on the circle.

Output.

* You should see a new circle on your document.

* You should see the card. 

![Skärmbild 2022-09-26 140302](https://user-images.githubusercontent.com/89847326/192271527-e36c3209-4735-423d-ac43-cd8c7fde4ed7.png)


**Testcase 3.0 Create a map**

Input.

* Use the function connectMap from the FantasyContentGenerator, add your
new HTML element in the parameter.
* Click on the button "Randomize map".

Output.

* You should see a button and a blue rectangle.


![Skärmbild 2022-09-26 140353](https://user-images.githubusercontent.com/89847326/192272428-5d2953a8-c384-4e4f-a399-a89971a88cc7.png)

* You should see a map on the blue rectangle. 

![Skärmbild 2022-09-26 140853](https://user-images.githubusercontent.com/89847326/192272540-b1c6aa66-4169-421c-8317-cf57bed4ce72.png)

## UC5 Make sure the map is random

Input.

* Do UC4 Testcase 3.0.
* Do UC4 Testcase 3.0 again.
* Look at both maps and see that they're different.

Output.

* First one map.

![Skärmbild 2022-09-26 140853](https://user-images.githubusercontent.com/89847326/192318585-11da8139-447c-4626-bfd3-bd85e2459f89.png)


* A second map that is different from the first map.

![Skärmbild 2022-09-26 172945](https://user-images.githubusercontent.com/89847326/192318606-c462af29-d7d5-4ce1-a224-9b2409363e42.png)

# Automatic tests


Automatic tests can be found in the "test" branch. 
![Skärmbild 2022-09-26 154923](https://user-images.githubusercontent.com/89847326/192293850-9cade9d6-efea-4ea4-8cb3-d9dee9c6c15f.png)
Test of one individual random function.
![Skärmbild 2022-09-26 155003](https://user-images.githubusercontent.com/89847326/192293856-42f9a919-78a0-418f-bd77-ecd84414410a.png)
Test of another individual function.

![Skärmbild 2022-09-26 155022](https://user-images.githubusercontent.com/89847326/192293866-eab0ae3e-19e3-4169-9411-eaef9bb8b6af.png)
The "big" tests connected to requirements.

 
![Skärmbild 2022-09-26 155412](https://user-images.githubusercontent.com/89847326/192294827-05865bfd-b935-49f1-b9da-1e44801127f0.png)

Tests passed.


![Skärmbild 2022-10-18 100441](https://user-images.githubusercontent.com/89847326/196373087-a338684c-8e61-45b2-bb7c-0292b8a13321.png)


Test passed again 18/10 -22

