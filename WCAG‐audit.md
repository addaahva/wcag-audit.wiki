# Lighthouse accessibility

Ik heb de make-upwebsite van HudaBeaty gecontroleerd met de Lighthouse-functie hieronder. De website heeft een lage score van 60.

<img width="880" height="299" alt="image" src="https://github.com/user-attachments/assets/ad227919-434a-4538-8964-42de294dc762" />


## _ARIA ACCESSIBLE RICH INTERNET APPLICATIONS_

### `aria-*`-kenmerken komen niet overeen met hun rollen. 
Als de `aria-*`-kenmerken niet verkeerd worden gekoppeld, worden de `aria-*`-kenmerken ongeldig.

 <img width="191" height="550" alt="image" src="https://github.com/user-attachments/assets/d2a8a23a-1030-40aa-9b5b-dace19074c97" />


### Elementen hebben een ARIA-rol gekregen, maar de HTML-structuur die erbij hoort ontbreekt. 
Ik zou bijvoorbeeld bij de navigatie `ul`- en `li`-elementen gebruiken voor de items i.p.v. `div`-elementen.

<img width="742" height="241" alt="image" src="https://github.com/user-attachments/assets/0f06fdf4-3dc3-4bcf-a315-6588a5cd3c79" />


### `aria-*`-kenmerken zijn niet geldig of zijn verkeerd gespeld.

<a href="#" class="title" aria-collapsed="false">About Huda</a>

`<a href="#" class="title" aria-collapsed="false">About Huda</a>`

### `aria-hidden= "true"`-elementen bevatten focusbare onderliggende elementen.

Focusbare onderliggende elementen in een [aria-hidden="true"]-element voorkomen dat die interactieve elementen beschikbaar zijn voor gebruikers van ondersteunende technologieën, zoals schermlezers.


### ARIA-invoervelden hebben geen toegankelijke namen.
Bepaalde stukken op de pagina kunnen beter een aria-label krijgen voor meer toegankelijkheid.


## _NAMEN EN LABELS_

### Afbeeldingselementen hebben geen `alt=`-kenmerken.
Voor informatieve elementen moet een korte, beschrijvende alternatieve tekst worden gebruikt. Decoratieve elementen kunnen worden genegeerd met een leeg alt-kenmerk.

<img width="301" height="150" alt="image" src="https://github.com/user-attachments/assets/0afd37e4-a8be-49c2-8df9-caf23e341bcf" />


### Links hebben geen herkenbare naam
Met linkteksten die herkenbaar en uniek zijn, verbeter je de navigatiefunctionaliteit voor gebruikers van een schermlezer.


## _CONTRAST_

### De contrastverhouding van achtergrond- en voorgrondkleuren is niet voldoende.

<img width="383" height="675" alt="image" src="https://github.com/user-attachments/assets/81f3dc60-bb3c-4833-a276-47455a36f953" /><img width="210" height="128" alt="image" src="https://github.com/user-attachments/assets/2f43fd51-6221-4914-92ec-e9f2fe2b9ced" /><img width="215" height="132" alt="image" src="https://github.com/user-attachments/assets/6f5c0e2c-5ae1-4f74-a949-01b4ebbb7c7c" />


## _LIJSTEN EN TABELLEN_

### Lijsten bevatten niet alleen `li`-elementen en elementen voor scriptondersteuning (`script` en `template`).
Schermlezers hebben een specifieke manier om lijsten aan te kondigen. Met een juiste lijststructuur verbetert de uitvoer van schermlezers. Er horen dus geen andere elementen tussen te zitten.

<img width="1053" height="564" alt="Schermafbeelding 2025-10-16 162003" src="https://github.com/user-attachments/assets/75101de3-bb7f-43fd-8af0-d80a998a831a" />


# Handmatige test

* De outline van de Tab bij het zoekicoon is niet zichtbaar, maar het werkt wel wanneer je op Enter drukt.
* De volgorde van de Tab is correct, maar ik vind dat het navigatie-icoon de eerste Tab zou moeten zijn in plaats van de homepage-naam, omdat je nu vanuit het midden boven naar linksboven gaat in dezelfde rij.
* De Space-toets scrolt naar verschillende secties.
* De navigatie gaat wel open met Space en Enter, maar sluit er niet mee.
* De navigatie is aan het begin niet zichtbaar maar wel actief.
* Op een kleiner scherm op desktop doet de Tab-toets het minder goed.

<img width="942" height="307" alt="Schermafbeelding 2025-10-16 165122" src="https://github.com/user-attachments/assets/c9fa4357-2774-42e0-9781-053afb2897a6" />
<img width="936" height="365" alt="Schermafbeelding 2025-10-16 165133" src="https://github.com/user-attachments/assets/cd43b251-9fe8-464e-8ed0-755b0fb3cc0f" />




