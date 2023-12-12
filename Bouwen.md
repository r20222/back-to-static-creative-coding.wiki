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


## week-2 onderzoek caroussel

Op instagram had ik een filmpje gezien van hoe je met grid stack verschillende elementen over elkaar heen kan plaatsen. Dit ben ik gaan proberen en dat lukte.  bekijke hieronder mijn code, in de comments staat uitleg:

```Svelte
<section class="hippy-cards">
    <div>
        <!-- on:click zet de functies back & next in werking -->
        <button on:click={back}>back</button>
        <button on:click={next}>next</button>
    </div>
    <!-- circle animation -->
    <svg viewBox="0 0 500 500">
        <path id="curve" fill="transparent" d="M73.2,148.6c4-6.1,65.5-96.8,178.6-95.6c111.3,1.2,170.8,90.3,175.1,97" />
        <text width="500">
          <textPath xlink:href="#curve">
             Peace and Love 
          </textPath>
        </text>
      </svg>
    <!-- deze foreach loop gaat de articles langs uit de js, i staat voor index, hierdoor krijgt de article die active is de class show -->
    {#each articles as article, i}
    <article class="z-index" class:show={i==active}>
                <h2>{article.text}</h2> 
        {#if article.imgUrl}
            <img src="{article.imgUrl}" alt="background hippy cards">
        {/if}
    </article>
    {/each}
</section>
```

Bekijk hieronder de CSS met de grid stack en de linear gradient background animatie:

```CSS
.hippy-cards{
        width:100%;
        height:100%;
        border-radius: 1rem;
        background-image: linear-gradient(red, orange, yellow, green, blue );
        background-size: 400% 400%;
        animation: hippy-background 10s linear infinite;
        display: grid;
        grid-template: 1fr/1fr "stack";
    }
    @keyframes hippy-background {
        0%{
            background-position: 10% 0%;
        }
        50%{
            background-position: 90% 100%;
        }
        100%{
            background-position: 10% 0%;
        }
    }
    section > * {
        grid-area: stack;
    }
```
## week-2 CSS nesting

Ik heb voor het eerst CSS nesting gebruikt. Dit is super handig en wil dit vaker zo gaan doen.

```CSS
   article{
        opacity: 0;

        &.show{
            opacity:1;
        }
    }
```

## week-2 javascript

Dit bovenstaande stukje code zorgt ervoor dat je de juiste kaart te zien krijgt. Dit is in combinatie met de functies in javascript en svelte.

```JS
    // array met de verschillende teksten en img
    let articles = [
    {
        text: 'Stop plastic waste tips!',
        imgUrl: '/hippy-shuffle-4.jpg'
    },
    {
        text: 'Kies voor herbruikbare tassen',
        imgUrl: '/hippy-shuffle-1.jpg'
    },
    {
        text: 'Zeg vaker nee tegen eenmalige gebruiks verpakkingen',
        imgUrl: '/hippy-shuffle-2.jpg'
    },
    {
        text: 'Jaarlijks produceren mensen meer daan 400 miljoen ton aan plastic',
        imgUrl: '/hippy-shuffle-3.jpg'
    }
    ]
    let active = 0

    // functies van de buttons
    function next() {
        // controleer of de lengte van de articles niet al 3 is, want in dat geval is het volgende getal 0
        if(active != articles.length - 1){
            active = active + 1
        } else {
            active = 0
        }
    }
    function back() {
        // als active niet 0 is kan je er 1 vanaf trekken, als het wel 0 is dan ga je naar laatste article, nr 3
        if (active != 0) {
            active = active - 1;
        } else {
            active = articles.length - 1;
        }
    }
```

## week-2 bronnen

* https://www.instagram.com/p/CoKqzVoPotD/?igshid=MzRlODBiNWFlZA%3D%3D
* https://css-tricks.com/snippets/svg/curved-text-along-path/