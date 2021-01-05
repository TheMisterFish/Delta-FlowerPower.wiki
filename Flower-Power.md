Welkom op de Git wiki van het project Flower Power. Op deze git repository staat de source code van het project. Verder staan er in deze wiki verwijzingen naar onderzoeken die op Google Drive staan. Deze kunt u bekijken met behulp van de link die erbij staat.
## Projectbeschrijving
Voor het project Flower Power is het de bedoeling om een systeem te realiseren wat wilden bloemen op een veld kan detecteren en herkennen. Het doel hiervan is om te controleren of de groei van de wilde bloemen in Nederland positief is.
## Context
De context van het project valt binnen landbouw en big data. De afgelopen 50 jaar wordt er steeds meer gebruik gemaakt van pesticiden, herbiciden en meststoffen. Deze veroorzaken serieuze schade aan de aarde. Dit heeft op grote schaal gevolgen voor de biodiversiteit. Een van de grote gevolgen is dat het aantal wilde bloemen sterk gedaald is, dit heeft vervolgens weer een impact op insecten en op dieren. Om deze reden is het van groot belang om bij te houden welke boomsoorten nog aanwezig zijn in het wild. Om dit bij te kunnen houden wordt er gebruik gemaakt van een AI-model dat de bloem dichtheid per soort in een gebied kan vertellen. Dit wordt gedaan met behulp van foto’s van het gebied die zijn gemaakt met een drone of een smartphone. Deze foto’s worden door de AI herkent en deze kan vervolgens vertellen hoeveel bloemen en welke bloemen er op de foto te zien zijn.

## Onderzoeksdocument
Voor het project is de volgende hoofdvraag opgesteld: 

*Hoe kan het aantal wilde bloemen per soort in een gebied geteld worden met behulp van drones en AI?*

Hierbij behoren de volgende deelvragen:
- Wat bestaat er al?
- Hoe kunnen het beste iets maken om bloemen te detecteren?
- Hoe kunnen we AI gebruiken om bloemen te identificeren?
- Hoe kunnen we het beste de data opslaan?
- Hoe trainen we een AI?

Het gehele document met daarbij de bevindingen zijn te vinden op Google Drive:\
https://docs.google.com/document/d/19REpsjzi0MuGjGYZqE1obHbBgceUDmatX4TWKRYIMp4

## AI detectie vergelijking
Op basis van het onderzoeksdocument zijn er twee AI object detectie modellen getest. Deze twee modellen zijn het YOLO-V5 model en het Faster R-CNN model. Hieronder staan twee afbeeldingen die gedetecteerd zijn met behulp van AI object detectie modellen. Links is Faster R-CNN gebruikt en rechts YOLO-V5.\
![bloemen_detectie_fasterrcnn](uploads/4006e693647a3bf7feb29ac8796f4fcb/bloemen_detectie_fasterrcnn.png)
![bloemen_detectie_yolov5](uploads/34288a10f19e85fece5cdf918a5fb0cd/bloemen_detectie_yolov5.png)\
Op de afbeeldingen staat bij elk vierkant een getal. Dit getal is de *confidence score* van het AI detectie model. Bij Faster R-CNN is dit een getal tussen 0 en 100. Bij YOLO-V5 is dit tussen 0 en 1. Hoe hoger het getal hoe zelfverzekerder het object detectie model is.\
Verdere resultaten zijn te vinden in het document op Google Drive:\
https://docs.google.com/document/d/1YVkmEUrh8t8Lt8iw2zA4nqpMiIbE_Pdl_nhj9UJ_0wo

## C4 model en ERD
Om een globaal beeld van het systeem te schetsen zijn het C1 en C2 model gemaakt. Ook is er een ERD gemaakt zodat duidelijk te zien is welke data er wordt gebruikt in het project. Hieronder zijn het C1 en het C2 model te zien:\
![c1model](uploads/e1e4e1b4cf889379ddd5b855d25e2284/c1model.png)\
![c2model](uploads/76fa75fa80b62e3800f3f00808ec0f0b/c2model.png)\
De beschrijving van het C1 en C2 model en het ERD zijn te vinden op Google Drive:\
https://docs.google.com/document/d/1eSJwW6OLRmrHpKdurMdM97w30baIAsbezhOkjO6uwsE

## Analyse document
Na het maken van het C4 model en het ERD is er een analyse document opgesteld. Met behulp van deze analyses wordt er meer inzicht geven in het project. In dit document zijn de volgende componenten geanalyseerd:
- Research platform
- Field application
- De drone

De analyses met daarbij de bevindingen zijn te vinden in het document op Google Drive:\
https://docs.google.com/document/d/1RHH_plojHvl3ATZJsB8HeHkqnroTYfKgVUQsQhQPsUw

## Drone onderzoek
Aansluitend op het analyse document is er een onderzoek gedaan naar de drone. In dit document wordt de volgende hoofdvraag beantwoord:

*Hoe kunnen we de drone het beste inzetten voor het Flower Power project?*

Hierbij zijn de volgende deelvragen opgesteld:
- Hoe moet de drone geprogrammeerd worden?
- Hoe wordt er omgegaan met de video feed of foto’s die de drone maakt?
- Hoe wordt een afstand berekend in een afbeelding?
- Hoe worden nieuwe GPS locatie berekend in een afbeelding?
- Hoe wordt het drone systeem getest?

Het onderzoeksdocument is te vinden op Google Drive:\
https://docs.google.com/document/d/1pBu-ZVqjOnzFFJHbiUs8gsVU5jCz92nighDKfFkmK-k