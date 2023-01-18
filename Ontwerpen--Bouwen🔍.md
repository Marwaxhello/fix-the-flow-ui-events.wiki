# Ontwerpen - Bouwen

Doel van deze opdracht: Een oefening in ui-events waarin je experimenteert met muis, keyboard, touch én apparaat interactie en de afhandeling daarvan doormiddel van javascript. Ik heb 10 schetsen van verschillende button animaties getekend en bij elke button ergens een paar woorden die de button beschrijven!

<img width="663" alt="Screenshot 2023-01-18 at 11 33 12" src="https://user-images.githubusercontent.com/112861555/213149160-8325afc8-00b4-4db8-bfbd-5bc4f2541c88.png">

## Hoe maak ik dit?
Elk button bevat een animation-name en een animation-duration. Met animation-name, geef je de animation een naam en met een animation-duration geef je aan hoe lang het animation moet duren. Om dit te laten functioneren moet je @keyframes gebruiken, (elk button heeft dus ook een keyframe) Het verschilt per button animatie (design). om verder informatie erovete vinden bekijk mijn code hieronder. 

Ook heb ik JavaScript gebruikt om mijn buttons te laten bewegen. Als eerst he. ik de button van mijnhtml document opgeroept daarna heb ik de .querySelector (Let) gebruikt en dan addEventListener (hier moet je aangeven wat de button hoort te doen) en als laatst heb ik de functie classlist. toegevoegd.


## 1. Frontend
Bij deze button heb ik de animatie "shake" gebruikt. Om dit te activeren moet de gebruiker op de button te hoveren. Als de gebruiker dit doet maakt de button alle soort bewegingen (naar boven, beneden, link, rechts etc.)

Code css: https://github.com/Marwaxhello/fix-the-flow-ui-events/blob/main/assets/style/style.css#L84-L135

Code js:  https://github.com/Marwaxhello/fix-the-flow-ui-events/blob/main/assets/script/main.js#L11-L19

## 2. Design
Hier heb ik de animatie button "slide" gebruikt. Om dit te activeren moet de gebruiker op de button te hoveren. Als de gebruiker dit doet gaat de button langzaam van links naar recht bewegen (sliden).

Code css: https://github.com/Marwaxhello/fix-the-flow-ui-events/blob/main/assets/style/style.css#L137-L149

Code js:  https://github.com/Marwaxhello/fix-the-flow-ui-events/blob/main/assets/script/main.js#L21-L29

## 3. &
De button animatie die ik voor de button & heb gebruikt is "rotate". Om dit te activeren moet de gebruiker op de button te hoveren. Als de gebruiker dit doet gaat omdraaien (360 rotate).

Code css: https://github.com/Marwaxhello/fix-the-flow-ui-events/blob/main/assets/style/style.css#L152-L166

Codde js: https://github.com/Marwaxhello/fix-the-flow-ui-events/blob/main/assets/script/main.js#L31-L40

## 4. Development 
Button numer vier heb ik de button animatie "larger" gebruikt. Om dit te activeren moet de gebruiker op de button te hoveren. Hier wordt de button large for 2 seconden als je op hovered.

Code css: https://github.com/Marwaxhello/fix-the-flow-ui-events/blob/main/assets/style/style.css#L168-L187

Code js:  https://github.com/Marwaxhello/fix-the-flow-ui-events/blob/main/assets/script/main.js#L42-L51

## 5. Sprint5 
Button numer vijf heb ik de button animatie "blink/fade" gebruikt. Om dit te activeren moet de gebruiker op de button te hoveren. Hier gaat de button blinken van 0 opacity naar 100.

Code css: https://github.com/Marwaxhello/fix-the-flow-ui-events/blob/main/assets/style/style.css#L189-L208

Code js:  https://github.com/Marwaxhello/fix-the-flow-ui-events/blob/main/assets/script/main.js#L54-L62

## 6. Fix 
Bij de zesde button heb ik de animatie "rainbow" gebruikt. Om dit te activeren moet de gebruiker op de button te hoveren. Als je hier op clickt gaat de button allerlei kleuren achter elkaar blinken.

Code css: https://github.com/Marwaxhello/fix-the-flow-ui-events/blob/main/assets/style/style.css#L210-L236

Code js:  https://github.com/Marwaxhello/fix-the-flow-ui-events/blob/main/assets/script/main.js#L65-L73

## 7. The 
Hier heb ik de button animatie "dropdown" gebruikt. Om dit te activeren moet de gebruiker op de button te hoveren. Als je hier op clickt valt de button naar beneden en komt na .2 seconden weer omhoog.

Code css: https://github.com/Marwaxhello/fix-the-flow-ui-events/blob/main/assets/style/style.css#L239-L271

Code js:  https://github.com/Marwaxhello/fix-the-flow-ui-events/blob/main/assets/script/main.js#L75-L83

## 8. Flow
De animatie button "color switch/flik aka change" heb ik bij deze button gebruikt. Om dit te activeren moet de gebruiker op de button te hoveren. Bij het clicken van deze button gaat het een kleur flikkeren.

Code css: https://github.com/Marwaxhello/fix-the-flow-ui-events/blob/main/assets/style/style.css#L273-L297

Code js:  https://github.com/Marwaxhello/fix-the-flow-ui-events/blob/main/assets/script/main.js#L85-L93

## 9. User
Bij de voorlaatste Button heb ik de button animatie "Form" gebruikt. Om dit te activeren moet de gebruiker op de button te hoveren. Als je hier op clickt verandert de vorm van de button van bolle randjes naar wat scherpere randjes.

Code css: https://github.com/Marwaxhello/fix-the-flow-ui-events/blob/main/assets/style/style.css#L299-L310

Code js:  https://github.com/Marwaxhello/fix-the-flow-ui-events/blob/main/assets/script/main.js#L95-L103

## 10. Inrerface
En bij de laatste button heb ik de animatie button "Slidecolor" gebruikt. Om dit te activeren moet de gebruiker op de button te hoveren. Als er hierop wordt geclickt verandert de button naar een blauwe kleur.

Code css: https://github.com/Marwaxhello/fix-the-flow-ui-events/blob/main/assets/style/style.css#L312-L326

Code js:  https://github.com/Marwaxhello/fix-the-flow-ui-events/blob/main/assets/script/main.js#L105-L113


