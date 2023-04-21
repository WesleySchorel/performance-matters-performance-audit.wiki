# Performance Audit Albert Heijn
Voor de performance-matters-performance-audit deeltaak doe ik een performance audit voor de website van de Albert Heijn.

## Analyse 
Ik heb voor de website van de Albert Heijn een analyse uitgevoerd aan de hand van de metrics uit het lijstje hieronder:
* Largest Contentful Paint (LCP)
* Cumulative Layout Shift (CLS)
* First Contentful Paint (FCP)
* Speed Index (SI)
* Total Blocking Time (TBT)

## Resultaten
Mobile Resultaat: https://pagespeed.web.dev/analysis/https-www-ah-nl/pfyetnxqj1?form_factor=mobile

![image](https://user-images.githubusercontent.com/112857487/233330204-a7abb2f9-d626-4392-862b-3927a4d570e6.png)

Desktop Resultaat: https://pagespeed.web.dev/analysis/https-www-ah-nl/pfyetnxqj1?form_factor=desktop

![image](https://user-images.githubusercontent.com/112857487/233330332-8c936954-b262-48ec-80b9-cfb037b86d6d.png)

## Largest Contentful Paint (LCP)
Largest Contentful Paint (LCP) geeft de tijd aan waarop de grootste tekst of afbeelding is geladen. De score van de Albert Heijn bij de Largest Contentful Paint (LCP) is 9,1 s, dit betekent dat het rond de 9 seconde duurt voordat de grootste tekst of afbeelding op de pagina wordt geladen. Dingen die gedaan kunnen worden om dit te verbeteren zijn:

### Aanbevelingen
* Eerste reactietijd van server verkorten

* Beperk niet-gebruikt JavaScript
* Verwijder bronnen die de weergave blokkeren
* Beperk niet-gebruikte css

### Diagnostische gegevens
* Doorlinken van kritieke verzoeken voorkomen
* LCP-element (grootste weergave met content)


## Cumulative Layout Shift (CLS)
Cumulative Layout Shift (CLS) meet de bewegingen van alle zichtbare elementen tijdens de gehele duur waarop de gebruiker op de website zit. De score van de Albert Heijn bij de Cumulative Layout Shift (CLS) is 0.003, wat betekent dat wanneer gebruikers bijvoorbeeld door de website scrollen er niet opeens tekst verspringt. Dianogstische gegevens die uit de test kwamen waren:

### Diagnostische gegevens
* Grote indelingsverschuivingen vermijden 
* Niet-samengestelde animaties vermijden


## First Contentful Paint (FCP)
First Contentful Paint (FCP) meet de tijd van het moment dat de pagina begint te laden tot het moment dat een deel van de inhoud wordt getoond. De score van de Albert Heijn bij de First Contentful Paint (FCP) is 2,7 s, dit betekent dat het 2,7 seconde duurt voordat het eerste deel van de inhoud wordt getoond voor de gebruiker. Dingen die gedaan kunnen worden om dit te verbeteren zijn:

### Aanbevelingen
* Eerste reactietijd van server verkorten

* Verwijder bronnen die de weergave blokkeren
* Beperk niet-gebruikte css

### Diagnostische gegevens
* Doorlinken van kritieke verzoeken voorkomen


## Speed Index (SI)
Speed Index (SI) wordt gebruikt om te meten hoelang het duurt voordat de gebruiker de content te zien krijgt. De score van de Albert Heijn bij de Speed Index (SI) is 9,1 s, dit betekent dat het 9,1 seconde duurt voordat de gebruiker de gehele content van de website te zien krijgt. 

## Aanbevelingen
* Minimaliseer het werk van de hoofddraad
* Verminder de uitvoeringstijd van JavaScript
* Zorg ervoor dat tekst zichtbaar blijft tijdens het laden van webfonts

## Total Blocking Time (TBT)
Total Blocking Time (TBT) meet de totale tijd tussen de First Contentful Paint (FCP) en de Time to Interactive (TTI). Als een taak langer duurt dan 50ms om uitevoeren dan wordt het beschouwt als "geblokkeerd". De score van de Albert Heijn bij de Total Blocking Time (TBT) is 13.650 ms. Dingen die gedaan kunnen worden om dit te verbeteren zijn:

### Aanbevelingen
* Voorkomen dat verouderde JavaScript wordt geleverd aan moderne browsers

### Diagnostische gegevens
* De impact van code van derden beperken
* Primaire threadbewerkingen minimaliseren 
* Vermijd een overmatig grote DOM 
* Verkort de JavaScript-uitvoeringstijd
* Lange taken in de primaire thread vermijden 
