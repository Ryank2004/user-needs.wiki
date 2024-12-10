## User Needs

Deze sprint ga ik individueel 3 keer de deeltaak [Creative Coding Spike](https://github.com/fdnd-task/user-needs/blob/main/docs/creative-coding-spike.md) uitvoeren. De bedoeling is dat we helemaal losgaan in creatieve interactieve animaties.
Niks is te gek. Ik hoef me niet te houden aan de huisstijl of performance.

## Week 1

Dit is mijn thema voor week 1: Electrical 90s space psychedelia scroll driven animation.

Collage:

<img width="380" alt="Screenshot 2024-12-02 at 14 59 53" src="https://github.com/user-attachments/assets/16123017-0cb6-4b89-9bee-6d15b1458d63">

## Week 2

We beginnen de week met een klein code voorbeeld in [codepen](https://codepen.io/krijnhoetmer/pen/GgKqRJx). Hier heeft Krijn een uitleg gegeven over hoe je een view transition kan toevoegen. De basis is vrij simpel.
```Javascript
b.addEventListener('click', function() { document.startViewTransition(toggleActiveState);
});

function toggleActiveState() {
  d.classList.toggle('active')
}
```
Dit is hoe een functie er uit komt te zien. Het enige wat je moet toevoegen is document.startViewTransition().
Het is netter om nog een if else statement te gebruiken voor browsers die het niet ondersteunen.
Naast deze functie moet je een at-rule toevoegen. Die ziet er zo uit:
```css
@view-transition {
  navigating: auto;
}
```
Hiermee krijg je de standaard view transition. Dat is eigenlijk een screenshot van de eerste view en een screenshot van de tweede view waarbij de eerste de opacity van 1 naar 0 gaat en voor de tweede andersom. Dit geeft en mooi overgang effect.
In het voorbeeld zit een vierkant dat als tweede state wat aanpassingen heeft zoals positie en kleur. Als je deze div een ```view-transition-name``` geeft krijgt deze ook ze eigen animatie. Deze word dan automatisch berekend. 

### ConceptRoulette

Het thema voor mijn view transition is: Glitzy digital dreamscape view transition.

<img width="630" alt="Screenshot 2024-12-10 at 12 12 05" src="https://github.com/user-attachments/assets/5cb5e2fe-14f9-4007-a28b-d01dfbfbf6b9">


### Uitproberen op de website van de opdrachtgever

Na het aanmaken van mijn branch ben ik aan de slag gegaan met ```view-transitions```. 
De opdracht is om eerst de animatie te schetsen, maar ik wil eerst even een simpele ```view-transitions``` maken tussen de pagina's en op de image van de contouring overview. 
Als me dit lukt, ga ik verschillende schetsen maken van een animatie dat te maken heeft met mijn thema.

Ik ben deze super handige video tegengekomen die me heel erg heeft geholpen met het begrijpen van ```view-transitions``` in Sveltekit: https://www.youtube.com/watch?v=q_2irZO4SS8
Deze heb ik ook even gedeeld met mijn groepje en wat andere mensen.

### view-Transition tussen pagina's

1. Bij een navigatie-actie: ```onNavigate``` wordt aangeroepen en geeft een navigation object door.
2. Controle op ondersteuning: Als de browser geen View Transitions API ondersteunt, stopt de code met uitvoeren.
3. Start View Transition: De ```document.startViewTransition``` wordt aangeroepen om een transitie te starten.
4. Gebruik van een belofte: Binnen de transitie wordt een belofte gebruikt om te wachten tot de animatie en navigatie compleet zijn.
5. Navigatie voltooien: ```De navigation.complete``` zorgt ervoor dat je wacht totdat de nieuwe pagina volledig is geladen.
6. Eindig de transitie: Wanneer alles klaar is, wordt de transitie beëindigd en de navigatie afgerond.

```javascript
<script>
  import { page } from '$app/stores';
  import { onNavigate } from '$app/navigation';

    onNavigate((navigation) => {
      // Fallback voor niet ondersteunde browsers
      if (!document.startViewTransition) return

      return new Promise((resolve) => {
        document.startViewTransition(async () => {
          resolve ()
          await navigation.complete
        })
      })
    })
</script>
```

### View-Transition van controuring overview pagina naar contouring pagina.

Ik wil dat wanneer de gebruiker een contouring aanklikt op de overview er een ```view-transition``` op het plaatje zit voor een soepel effect.

<img width="500" alt="Screenshot 2024-12-10 at 14 55 53" src="https://github.com/user-attachments/assets/1855d352-a2fe-4bd2-9ca0-7a60959cec9f">
<img width="500" alt="Screenshot 2024-12-10 at 14 56 03" src="https://github.com/user-attachments/assets/cacae727-e04a-4b4f-9bb0-70993f5ea033">
<br>
<br>

Stap 1,  een variable naam geven aan de image met ```style:``` en maak duidelijk aan de API dat je deze gaat koppelen door ```image-``` ervoor te zetten: 

```html 
<img src="https://fdnd-agency.directus.app/assets/{image_scan.id}?width=384&fit=cover&format=avif" alt="{title}" width="384px" height="384px" style:--contouring="image-{image_scan.id}" />
```

Stap 2, de variable naam gebruiken in CSS: 

```CSS
  img {
    height: 16rem;
    width: 100%;
    border-radius: var(--border-radius-md);
    view-transition-name: var(--contouring);
  }
```

Stap 3, op de detailpagina dezelfde variabele naam geven aan de image. Deze ziet er iets anders uit door de data, maar het moet op hetzelfde uitkomen.
```html
<img src="https://fdnd-agency.directus.app/assets/{data.contouring.image_scan}" alt="CT-Scans" width="384" height="384" style:--contouring="image-{data.contouring.image_scan}" />
```

Stap 4, net als bij stap 2 geef je de naam door in de css. Nu werkt het. Er is alleen één issue. De contourings animeren ook als je nu van de overview pagina naar de home pagina gaat. Ik moet de transition nog scopen.




