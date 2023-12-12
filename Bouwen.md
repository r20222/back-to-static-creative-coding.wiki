## week-1 onderzoek lijn & cursor

Ik ben gaan onderzoeken of ik een lijn de cursor kan laten achtervolgen. 
Hierbij heb ik als bronnen ChatGPT en CSS Tricks gebruikt. Ik wist al wel dat je een svg lijn kan animeren maar hier ga ik wat meer onderzoek naar doen.

https://codepen.io/R522022/pen/XWOoajX

## week-1 stroke-dasharray

Deze CSS eigenschap kan je gebruiken om aan te geven hoe lang een lijn moet zijn en hoe lang de ruimte tussen een lijn is. 


## week-1 Code

Om mijn ontwerp uit te werken heb ik een SVG nodig, bekijk de onderstaande code:

```HTML
<svg style="transform: translate({ mouseX  }px, { mouseY - 190 }px)" width="500" height="200">
	<path d="M10 80 Q 95 10 180 80 T 350 80" stroke="#629267" stroke-width="6" fill="transparent" />
	<path d="M20 90 Q 95 20 180 90 T 360 90" stroke="#DC9813" stroke-width="6" fill="transparent" />
	<path d="M30 100 Q 95 30 180 100 T 370 100" stroke="#A8371B" stroke-width="6" fill="transparent" />
</svg>
```

In de bovenste code zijn een aantal interessante dingen:

* path: dit geeft een lijn weer
* d: hier staat geschreven hoe het path moet lopen.
* binnen de d heb je:
1. M: Dit is het startpunt met coördinaten.
2. Q: deze geeft een kwadratische bezier kromme weer, het geeft een controlepunt en eindpunt aan.
3. T: dit is eigenlijk een controlepunt, dus is eigenlijk het eindpunt ook.
* stroke: dit geeft de kleur van de lijn aan.
* fill: dit geeft de vulling achter de lijnweer.
* stroke-width: dit geeft de dikte van de lijn weer.


Bekijk de volgende CSS code die ik gegeven heb:

```CSS
/* Cursor animatie */
path {
  stroke-dasharray: 150 5;
  stroke-dashoffset: 1000;
  animation: dash 15s linear alternate infinite;
}
svg{
	position: absolute;
	z-index: 1000;
}
@keyframes dash {
  from {
    stroke-dashoffset: 1000;
  }
  to {
    stroke-dashoffset: 0;
  }
}
```

`stroke-dasharray: 150 5;` geeft aan dat je lijn 150 lang is met daarna een gap van 5. Door de keyframe animeert het.

Nu komt het lastigste gedeelte, de JavaScript die nodig is om de animatie de muis te laten volgen:

```JS
	let mouseX = 0;
  	let mouseY = 0;

  function handleMouseMove(event) {
    mouseX = event.clientX;
    mouseY = event.clientY + window.scrollY;
  }
```
```Svelte
<svelte:window on:mousemove={handleMouseMove} />
```

Door `<svelte:window on:mousemove={handleMouseMove} />` wordt de functie handleMouseMove uitgevoerd. Met clientX en clientY worden de posities van de muis op het scherm berekend. Met  window.scrollY hou ik ook rekening met de y positie als ik gescrollt heb. Zoals in de eerdere code is te zien: `<svg style="transform: translate({ mouseX  }px, { mouseY - 190 }px)" width="500" height="200">` geef ik aan de SVG deze mouseX en mouseY gegevens door bij de transform. Bij mouseY heb ik nog -190 gedaan om het iets dichter bij de cursor neer te zetten.


## week-1 Code netter maken

Afgelopen vrijdag, 8 december, heb ik goede feedback gehad om mijn code netter te maken.
Daarom heb ik de code van de cursor animatie netter gemaakt door inline style van de svg in CSS te zetten, en de mouseX en mouseY waardes door te geven aan de custom properties in CSS.

Bekijk hier mijn onderstaande code met comments uitleg erbij:

```Svelte
<script>
	// Variabelen waaraan ik de x en y waarde wil gaan meegeven van de cursor op het scherm
	let mouseX = 0;
  	let mouseY = 0;

	// Deze functie houd actueel de x en y waarde van de muis op het scherm bij
	function handleMouseMove(event) {
		mouseX = event.clientX;
		mouseY = event.clientY + window.scrollY;

		// De onderstaande code werkt de CSS custom properties van mouseX en mouseY bij
		document.documentElement.style.setProperty('--mouseX', `${mouseX}px`);
		document.documentElement.style.setProperty('--mouseY', `${mouseY - 190}px`);

	}
</script>

<!-- dit zet de functie handleMouseMove in gang wanneer de muis beweegt -->
<svelte:window on:mousemove={handleMouseMove} />

<svg width="500" height="200">
		<path d="M10 80 Q 95 10 180 80 T 350 80"  />
		<path d="M20 90 Q 95 20 180 90 T 360 90"  />
		<path d="M30 100 Q 95 30 180 100 T 370 100"  />
</svg>

<style>
:root {
	--mouseX: 0px;
	--mouseY: 0px;
	}

        /* Cursor animatie */
	path {
	    stroke-dasharray: 150 5;
	    stroke-dashoffset: 1000;
	    animation: dash 15s linear alternate infinite;
	}
	path:nth-child(1){
		stroke:#629267 ;
		stroke-width: 6 ;
		fill:transparent;
	}
	path:nth-child(2){
		stroke:#DC9813; 
		stroke-width:6;
		fill:transparent;
	}
	path:nth-child(3){
		stroke:#A8371B;
		stroke-width:6;
		fill:transparent;
	}
	svg{
		position: absolute;
		z-index: 1000;
		transform: translate(var(--mouseX), var(--mouseY));
	}
	@keyframes dash {
	from {
		stroke-dashoffset: 1000;
	}
	to {
		stroke-dashoffset: 0;
	}
	}
	@media (prefers-reduced-motion) {
		path {
			stroke-dasharray: 150 5;
			stroke-dashoffset: 1000;
			animation: none;
		}
	}

</style>
```
## week-1 Bronnen

* ChatGPT
* https://www.w3schools.com/graphics/svg_stroking.asp
* https://css-tricks.com/almanac/properties/s/stroke-dasharray/
* https://developer.mozilla.org/en-US/docs/Web/SVG/Attribute/d
* https://duckduckgo.com/?q=retro+line+art&iax=images&ia=images