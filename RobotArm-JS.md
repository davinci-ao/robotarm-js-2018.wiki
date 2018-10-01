Deze bibliotheek is een makkelijke en leuke manier om de basis van het programmeren in Javascript te leren. Je kan een robot arm programmeren die dozen van één stapel naar een andere stapel kan verplaatsen. Daarnaast kun je ook diverse instructies aan je robot arm geven om bijvoorbeeld de kleur van een doos te achterhalen, hiermee zou je dus dozen kunnen stapelen op basis van kleur.
![robot arm](https://github.com/davinci-ao-studio/robotarmjs/blob/master/robotarm.png "Robot arm")

## Aan de slag met de bibliotheek
* Begin met het maken van een HTML document met de volgende inhoud:
``` html
<html>
    <body>
        <canvas id="canvas" width="800" height="600"></canvas>
        <script src="robot-arm.js"></script>
        <script>
            //Robotarm bibliotheek inladen
            var canvas = document.getElementById("canvas");
            var robotArm = new RobotArm(canvas);
            
            //Het level inladen
            robotArm.loadLevel("exercise 1");
            
            // Jou instructies volgen hier

            // De door jou opgegeven instructies uitvoeren
            robotArm.run();
        </script>
    </body>
</html>
```
* Plaats de robot-arm.js in dezelfde map als je html pagina
* Test of je code werkt door de html pagina te openen in je browser
* Gebruik de console van de browser (F12) om er zeker van te zijn dat je code geen fouten geeft

## Methodes die je kan gebruiken
### robotArm.loadLevel(name)
Laad het juiste level in van de robotarm.
#### Code voorbeeld
``` Javascript
robotArm.loadLevel('exercise 1');
```
### robotArm.loadRandomLevel()
Laad een willekeurig level in.
#### Code voorbeeld
``` Javascript
robotArm.loadRandomLevel();
```
### robotArm.moveRight()
Verplaats de robotarm één stapel naar rechts.
#### Code voorbeeld
``` Javascript
robotArm.moveRight();
```
### robotArm.moveLeft()
Verplaats de robotarm
#### Code voorbeeld één stapel naar links.
``` Javascript
robotArm.moveLeft();
```
### robotArm.grab()
Grijp het bovenste blok van een stapel.
#### Code voorbeeld
``` Javascript
robotArm.grab();
```
### robotArm.drop()
Plaats het blok wat de robotarm vast heeft boven op de stapel waar de robotarm zich boven begeeft. Dit werkt natuurlijk alleen als de robotarm een blok vast heeft.
#### Code voorbeeld
``` Javascript
robotArm.drop();
```
### robotArm.scan()
Geeft de kleur van het blok dat de robotarm op dat moment vast heeft. Indien de robotarm geen blok vast heeft geeft hij als kleur de waarde `null`.
#### Code voorbeeld
``` Javascript
color = robotArm.scan();
```
## Eigenschappen die je kunt wijzigen
### robotArm.speed 
Bepaalt de snelheid waarmee de robotarm beweegt. Standaard staat deze op 50. De maximale waarde die je kunt opgeven is 100.
#### code example
``` Javascript
robotArm.speed = 100;
```
