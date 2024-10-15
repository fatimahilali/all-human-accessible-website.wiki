
<img width="417" alt="Scherm­afbeelding 2024-10-15 om 21 22 22" src="https://github.com/user-attachments/assets/5ccdc242-536f-4887-baad-d0f5048b9d91">




## Toegankelijkheid (Accessibility) 80%
  1
* Knoppen Hebben Geen Toegankelijke Naam
* Probleem: Sommige knoppen hebben geen beschrijvende naam. Hierdoor zeggen screen readers alleen "button", wat verwarrend kan zijn.
* Waarom Dit een Probleem Is: Mensen die screen readers gebruiken, weten niet wat de knop doet zonder een duidelijke naam of label.
* Oplossing:
* <button aria-label="
<img width="422" alt="Scherm­afbeelding 2024-10-15 om 20 43 13" 

<img width="422" alt="Scherm­afbeelding 2024-10-15 om 20 43 13" src="https://github.com/user-attachments/assets/cd10ee07-3e2f-48b9-8465-a81df46e35ee">


 2
* <iframe>Elementen Hebben Geen Titel
* Probleem: <iframe> elementen missen een titel, waardoor screen readers niet weten wat erin staat.
* Waarom Dit een Probleem Is: Gebruikers van screen readers krijgen geen context over wat er in het iframe staat.
* Oplossing:
* <iframe title="Achtergrondvideo met sportschooloefeningen" src="video.mp4"></iframe>

<img width="406" alt="Scherm­afbeelding 2024-10-15 om 20 43 22" src="https://github.com/user-attachments/assets/e1c10eff-ed6f-40d7-b0b5-81dd43fd40c9">



3
* Links Hebben Geen Duidelijke Naam
* Probleem: Sommige links hebben geen beschrijvende tekst, waardoor het niet duidelijk is wat ze doen.
* Waarom Dit een Probleem Is: Screen readers kunnen niet goed uitleggen wat de link doet als er geen duidelijke naam is.
* Oplossing:
* Voeg een aria-label toe om een duidelijke beschrijving te geven.


<img width="407" alt="Scherm­afbeelding 2024-10-15 om 20 43 28" src="https://github.com/user-attachments/assets/5e911eed-2a80-4aaf-83d3-057853f68fca">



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


<img width="414" alt="Scherm­afbeelding 2024-10-15 om 20 43 49" src="https://github.com/user-attachments/assets/9fa28bc0-27da-44b0-9af1-fbb93419cf9f">

## Performance 69%

1
* Afbeeldingen in Moderne Formaten Aanbieden
* Probleem: Afbeeldingen worden geladen in oudere formaten zoals JPEG.
* Oplossing: Gebruik nieuwe formaten zoals WebP voor snellere laadtijden.
* img src="image.webp" alt="Beschrijving van de afbeelding

<img width="377" alt="Scherm­afbeelding 2024-10-15 om 23 19 56" src="https://github.com/user-attachments/assets/79332346-07f3-4d3a-9ba3-d73cba92fcd3">


2
* Pagina Staat Geen Cache voor Terug/Vooruit Navigatie Toe
* Probleem: De pagina maakt niet goed gebruik van de cache bij terug- of vooruitnavigatie.
* Oplossing: Optimaliseer caching zodat gebruikers sneller kunnen navigeren.


3
* Belangrijkste Afbeelding Niet Vroeg Genoeg Laden
* Probleem: De belangrijkste afbeelding op de pagina laadt te laat.
* Oplossing: Gebruik preload om deze afbeelding eerder te laden:
* link rel="preload" href="hoofd-afbeelding.jpg" as="image"
<img width="399" alt="Scherm­afbeelding 2024-10-15 om 23 31 14" src="https://github.com/user-attachments/assets/5ea5423c-9e64-4364-9b10-fab355bf1ad9">


4
* Gebruik Videobestanden Voor Animaties
* Probleem: Animaties worden als zware GIF's geladen, wat traag kan zijn.
* Oplossing: Gebruik MP4-bestanden in plaats van GIF's voor snellere laadtijden:
video autoplay loop muted
    source src="animatie.mp4" type="video/mp4"
/video

<img width="415" alt="Scherm­afbeelding 2024-10-15 om 23 32 00" src="https://github.com/user-attachments/assets/df96b49d-93f3-435e-88b0-1f241893c068">


5

* Statische Bestanden Goed Cachen
* Probleem: Sommige bestanden (zoals scripts en afbeeldingen) worden niet goed gecachet.
* Oplossing:
* Cache-Control: max-age=31536000, immutable

<img width="395" alt="Scherm­afbeelding 2024-10-15 om 23 32 26" src="https://github.com/user-attachments/assets/1be03500-ad3f-44f1-bfb8-0470b558efef">


6. 
* Vermijd Grote Layoutverschuivingen
* Probleem: De pagina verschuift tijdens het laden, wat storend is.
* Oplossing: Reserveer ruimte voor afbeeldingen en video's met flexibele afmetingen om onverwachte verschuivingen te voorkomen:
img
  width: 100%;
  height: auto;

<img width="402" alt="Scherm­afbeelding 2024-10-15 om 23 33 58" src="https://github.com/user-attachments/assets/e7163ac4-a76d-4928-96a2-83f38ab8badf">

## Best Practices 74%

1. 
* Gebruik van Cookies van Derden
* Probleem: De website gebruikt 41 cookies van derden, wat gevolgen kan hebben voor privacy.
* Oplossing:
* Controleer welke cookies worden geplaatst en verwijder onnodige cookies.
* Zorg voor een duidelijke cookiemelding en geef gebruikers de keuze welke cookies ze accepteren.

<img width="403" alt="Scherm­afbeelding 2024-10-15 om 23 23 28" src="https://github.com/user-attachments/assets/ebf6d0eb-e8c0-4d7f-a9ed-9d142ef4d1ac">


2. 

* Browserfouten Gelogd in de Console
* Probleem: Er zijn fouten zichtbaar in de console.
<img width="367" alt="Scherm­afbeelding 2024-10-15 om 23 24 03" src="https://github.com/user-attachments/assets/c93ab06d-04dd-402f-9d36-a9ffa928c497">


3. 
* Problemen in het Issues Paneel van Chrome DevTools
* Probleem: Er zijn problemen gemeld in het Issues-paneel van Chrome DevTools.
* Oplossing: Open het Issues-paneel, bekijk de problemen en werk de code bij.

<img width="414" alt="Scherm­afbeelding 2024-10-15 om 23 26 17" src="https://github.com/user-attachments/assets/df3abc12-968c-4a67-96e6-bbb0ae18cc2e">


## SEO 100%
* De SEO-score van 100 betekent dat de website uitstekend is geoptimaliseerd voor zoekmachines. Dit zorgt ervoor dat de website goed vindbaar is op Google en andere zoekmachines, wat helpt om meer bezoekers aan te trekken.

<img width="337" alt="Scherm­afbeelding 2024-10-15 om 23 27 09" src="https://github.com/user-attachments/assets/26422c10-f98c-477d-bf82-f08f17b27b52">


