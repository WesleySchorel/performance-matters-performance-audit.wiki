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
### Aanbevelingen
* Eerste reactietijd van server verkorten

* Beperk niet-gebruikt JavaScript
* Verwijder bronnen die de weergave blokkeren
* Beperk niet-gebruikte css

### Diagnostische gegevens
* Doorlinken van kritieke verzoeken voorkomen
* LCP-element (grootste weergave met content)


## Cumulative Layout Shift (CLS)
### Diagnostische gegevens
* Grote indelingsverschuivingen vermijden 
* Niet-samengestelde animaties vermijden


## First Contentful Paint (FCP)
### Aanbevelingen
* Eerste reactietijd van server verkorten

* Verwijder bronnen die de weergave blokkeren
* Beperk niet-gebruikte css

### Diagnostische gegevens
* Doorlinken van kritieke verzoeken voorkomen


## Speed Index (SI)
### Aanbevelingen

### Diagnostische gegevens


## Total Blocking Time (TBT)
### Aanbevelingen
* Voorkomen dat verouderde JavaScript wordt geleverd aan moderne browsers

### Diagnostische gegevens
* De impact van code van derden beperken
* Primaire threadbewerkingen minimaliseren 
* Vermijd een overmatig grote DOM 
* Verkort de JavaScript-uitvoeringstijd
* Lange taken in de primaire thread vermijden 
