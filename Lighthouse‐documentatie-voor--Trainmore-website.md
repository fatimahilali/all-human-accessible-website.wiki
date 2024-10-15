
<img width="417" alt="Scherm­afbeelding 2024-10-15 om 21 22 22" src="https://github.com/user-attachments/assets/5ccdc242-536f-4887-baad-d0f5048b9d91">





## Toegankelijkheid (Accessibility) 80%
  1
* Knoppen Hebben Geen Toegankelijke Naam
* Probleem: Sommige knoppen hebben geen beschrijvende naam. Hierdoor zeggen screen readers alleen "button", wat verwarrend kan zijn.
* Waarom Dit een Probleem Is: Mensen die screen readers gebruiken, weten niet wat de knop doet zonder een duidelijke naam of label.
* Oplossing:
* <button aria-label="Volgende Slide">Next</button>

 2
* <iframe>Elementen Hebben Geen Titel
* Probleem: <iframe> elementen missen een titel, waardoor screen readers niet weten wat erin staat.
* Waarom Dit een Probleem Is: Gebruikers van screen readers krijgen geen context over wat er in het iframe staat.
* Oplossing:
* <iframe title="Achtergrondvideo met sportschooloefeningen" src="video.mp4"></iframe>

3
* Links Hebben Geen Duidelijke Naam
* Probleem: Sommige links hebben geen beschrijvende tekst, waardoor het niet duidelijk is wat ze doen.
* Waarom Dit een Probleem Is: Screen readers kunnen niet goed uitleggen wat de link doet als er geen duidelijke naam is.
* Oplossing:
* Voeg een aria-label toe om een duidelijke beschrijving te geven.


4 
* Achtergrond- en background Hebben Onvoldoende Contrast
* Probleem: Teksten met te weinig contrast zijn moeilijk leesbaar, vooral voor mensen met visuele beperkingen.
* Waarom Dit een Probleem Is: Slechtzienden en kleurenblinden kunnen moeite hebben om tekst te lezen zonder voldoende contrast.
* Oplossing:
.button__label {
  color: #000; 
  background-color: #fff;
}


5
* Koppen Zijn Niet in een Logische Volgorde
* Probleem: Koppen worden niet in de juiste volgorde gebruikt, bijvoorbeeld < h3 > gevolgd door < h5 > zonder < h4 >.
* Waarom Dit een Probleem Is: Screen readers gebruiken koppen om te navigeren. Een onlogische volgorde kan verwarrend zijn.
* Oplossing:
< h3 >Sectietitel< /h3>
< h4 >Subsectietitel< /h4>



## Performance 69%

1
* Afbeeldingen in Moderne Formaten Aanbieden
* Probleem: Afbeeldingen worden geladen in oudere formaten zoals JPEG.
* Oplossing: Gebruik nieuwe formaten zoals WebP voor snellere laadtijden.
* img src="image.webp" alt="Beschrijving van de afbeelding

2
* Pagina Staat Geen Cache voor Terug/Vooruit Navigatie Toe
* Probleem: De pagina maakt niet goed gebruik van de cache bij terug- of vooruitnavigatie.
* Oplossing: Optimaliseer caching zodat gebruikers sneller kunnen navigeren.


3
* Belangrijkste Afbeelding Niet Vroeg Genoeg Laden
* Probleem: De belangrijkste afbeelding op de pagina laadt te laat.
* Oplossing: Gebruik preload om deze afbeelding eerder te laden:
* link rel="preload" href="hoofd-afbeelding.jpg" as="image"

4
* Gebruik Videobestanden Voor Animaties
* Probleem: Animaties worden als zware GIF's geladen, wat traag kan zijn.
* Oplossing: Gebruik MP4-bestanden in plaats van GIF's voor snellere laadtijden:
video autoplay loop muted
    source src="animatie.mp4" type="video/mp4"
/video


5
* Statische Bestanden Goed Cachen
* Probleem: Sommige bestanden (zoals scripts en afbeeldingen) worden niet goed gecachet.
* Oplossing:
* Cache-Control: max-age=31536000, immutable


6. 
* Vermijd Grote Layoutverschuivingen
* Probleem: De pagina verschuift tijdens het laden, wat storend is.
* Oplossing: Reserveer ruimte voor afbeeldingen en video's met flexibele afmetingen om onverwachte verschuivingen te voorkomen:
img
  width: 100%;
  height: auto;


## Best Practices 74%

1. 
* Gebruik van Cookies van Derden
* Probleem: De website gebruikt 41 cookies van derden, wat gevolgen kan hebben voor privacy.
* Oplossing:
* Controleer welke cookies worden geplaatst en verwijder onnodige cookies.
* Zorg voor een duidelijke cookiemelding en geef gebruikers de keuze welke cookies ze accepteren.


2. 

* Browserfouten Gelogd in de Console
* Probleem: Er zijn fouten zichtbaar in de console.


3. 
* Problemen in het Issues Paneel van Chrome DevTools
* Probleem: Er zijn problemen gemeld in het Issues-paneel van Chrome DevTools.
* Oplossing: Open het Issues-paneel, bekijk de problemen en werk de code bij.


## SEO 100%
* De SEO-score van 100 betekent dat de website uitstekend is geoptimaliseerd voor zoekmachines. Dit zorgt ervoor dat de website goed vindbaar is op Google en andere zoekmachines, wat helpt om meer bezoekers aan te trekken.