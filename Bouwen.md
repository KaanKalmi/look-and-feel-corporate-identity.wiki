## Custom properties voor veel gebruikte waarden:

```css
html {
    --bg-color: #272932;
    --text-color: #ecf8f8;
    --primary-color: #947eb0;
    --second-color: #519879;
    --accent-color: #FB8B24;
    --btn-radius: 2.5em;
    --sec-radius: .25em;
    --title: capitalize;
    --fat: 800;
    --chubby:600;
}
```
de kleuren zijn aangegeven met -color erachter, de radiussen zijn aangegevn met -radius erachter. Ook heb ik ervoor gekozen om --title te gebruiken voor titels zodat de letters capitalized zijn, fat en chubby zijn er voor font-weight, 600 voor paragrafen en belangrijke pop up teksten (denk aan alerts), 800 is voor titels.

## Code conventies:

### HTML Conventions:

* Indent using 1 tab at a time. 

* Do not use capital letters in tag.

* Always use valid/semantic HTML.

* Provide fallbacks for multimedia. 

* Use a new line for every block-level element in HTML.

* For inline-level elements put them on the same line as the content/elements.

### CSS Conventions:

* Use increments of .25 whenever the EM value is being used.

* Use a max-width of 75ch on sentences.

* Always use lower case letters and seperate words with - when naming.

* Use different CSS files for every component e.g. header, main etc.

* Provide fallbacks for fonts.

## CSS Structuur:

Ik heb per component een aparte CSS bestand aangemaakt en geïmporteerd naar [style.css](https://github.com/KaanKalmi/look-and-feel-corporate-identity/blob/main/styles/style.css). Ook heb ik geprobeerd om de CSS structuur zo dry mogelijk te houden.