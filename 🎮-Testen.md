## Mobile - Lighthouse accessibility test
We hebben op onze website een Lighthouse check gedaan om te kijken of de web-app toegankelijk was. Hier kwam gelukkig een perfecte score uit! Dus qua toegankelijkheid, doet de website het heel goed.

![image](https://github.com/Amberhva/Random-Studio-lunch-sign-up/assets/112861033/6800c948-8a79-47b9-8e7d-25cb275e3512)

## Performance test
Ook hebben we de website getest op performance. Hier kwam ook een perfecte score uit! Er waren wel enkele diagnostics waar we de website nog op konden verbeteren. Dit zijn:

1. Zorg ervoor dat tekst zichtbaar blijft tijdens het laden van webfonts
Dit kan je fixen door bijvoorbeeld deze code toe te voegen:

```css
@font-face {
  font-family: 'Pacifico';
  font-style: normal;
  font-weight: 400;
  src: local('Pacifico Regular'), local('Pacifico-Regular'),
    url(https://fonts.gstatic.com/s/pacifico/v12/FwZY7-Qmy14u9lezJ-6H6MmBp0u-.woff2)
      format('woff2');
  font-display: swap;
}
```

2. Afbeeldingselementen hebben geen expliciete breedte en hoogte 
Dit kan je fixen door deze code toe te voegen:

```html
<img src="puppy.jpg" width="640" height="360" alt="Puppy with balloons">
```

![image](https://github.com/Amberhva/Random-Studio-lunch-sign-up/assets/112861033/1c1cea3f-f76d-4ae5-a02b-2eb48cba05a3)


## User-test
We hebben een user test gedaan. We hebben 3 opdrachten gemaakt en genoteerd per opdracht wat ons is opgevallen bij het uitvoeren van deze opdracht. Tijdens de opdrachten hebben we niet geholpen of extra uitleg gegeven.
![WhatsApp Image 2023-06-23 at 21 42 02](https://github.com/Amberhva/Random-Studio-lunch-sign-up/assets/112861144/5a7e1491-e9db-41b1-9cdb-bc18e20ae980)
![WhatsApp Image 2023-06-23 at 21 42 02](https://github.com/Amberhva/Random-Studio-lunch-sign-up/assets/112861144/7544339e-9b05-4789-80aa-6db0d7e883dc)
![WhatsApp Image 2023-06-23 at 21 42 02](https://github.com/Amberhva/Random-Studio-lunch-sign-up/assets/112861144/57b80dcc-d83e-4199-b879-e3366edf0e93)

### Verbeterpunten
* Bij de preference sectie zou je de knoppen ook weer uit moeten kunnen zetten als je er nog een keer op klikt.
* Meerdere preferences kunnen selecteren
* Oogje bij wachtwoord zetten
* +1 knop toevoegen met een soort knop "will you bring any guests?" -> How many