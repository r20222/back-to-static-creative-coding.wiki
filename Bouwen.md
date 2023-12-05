## onderzoek lijn & cursor

Ik ben gaan onderzoeken of ik een lijn de cursor kan laten achtervolgen. 
Hierbij heb ik als bronnen ChatGPT en CSS Tricks gebruikt. Ik wist al wel dat je een svg lijn kan animeren maar hier ga ik wat meer onderzoek naar doen.

https://codepen.io/R522022/pen/XWOoajX

## stroke-dasharray

Deze CSS eigenschap kan je gebruiken om aan te geven hoe lang een lijn moet zijn en hoe lang de ruimte tussen een lijn is. 


## Code

Om mijn ontwerp uit te werken heb ik een SVG nodig, bekijk de onderstaande code:

```HTML
<svg style="transform: translate({ mouseX  }px, { mouseY - 190 }px)" width="500" height="200" xmlns="http://www.w3.org/2000/svg">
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
3. dit is eigenlijk een controlepunt, dus is eigenlijk het eindpunt ook.
* stroke: dit geeft de kleur van de lijn aan.
* fill: dit geeft de vulling achter de lijnweer.
* stroke-width: dit geeft de dikte van de lijn weer.