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


## Progressive enhancement
