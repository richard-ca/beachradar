# Beachradar

Onofficieel overzicht van vrije beachvolleybalvelden bij The Sport Box, Zeehaenkade in Utrecht. Live op [beachradar.nl](https://beachradar.nl).

## Hoe het werkt

Alles draait in de browser van de bezoeker. Er is geen eigen server, database of backend: GitHub Pages serveert alleen `index.html` en de headerfoto, en de pagina haalt zelf de gegevens op.

### Velden ophalen

- Bij het openen haalt de pagina 28 dagen op, één verzoek per dag, met vier verzoeken tegelijk.
- Bron: de publieke API van Foys, het boekingssysteem achter Peakz Padel:
  `https://api.foys.io/court-booking/public/api/v1/locations/search`
  met vaste ID's voor de organisatie en de locatie Zeehaenkade, en de speelduren 60, 90 en 120 minuten.
- Per veld komen alle tijdslots terug, met `isAvailable` en de prijs. Het veldtype bepaalt binnen (11) of buiten (12).
- Een mislukt verzoek wordt tot twee keer opnieuw geprobeerd, met een korte willekeurige pauze. Bij een fout in de 400-reeks niet.
- Elke dag verschijnt zodra hij binnen is. Dagen die niet lukken, staan in de statusregel.

### Verversen

- Opnieuw ophalen gebeurt via de knop Ververs, of vanzelf als je terugkomt naar de tab of app en de laatste keer meer dan 3 minuten geleden is.
- Er is geen automatische timer. De data staat alleen in het geheugen van de pagina.

### Van slots naar kalender

- `calc()` telt per half uur (07:00 tot 23:30) hoeveel velden je tegelijk kunt boeken met de gekozen minimale speelduur.
- De kalender toont dat als één schaal: een massief blok is vol, dichte strepen betekenen 1 vrij, dunne strepen 2 vrij, en leeg betekent 3 of meer vrij.
- Slots die er zijn maar niet boekbaar, tellen als bezet. Halve uren zonder enig slot tellen als dicht.
- Dicht en voorbij krijgen dezelfde rustige waas.
- De dagweergave gebruikt dezelfde logica per veld: een blok is bezet, open ruimte is vrij.

### Weer en daglicht

- Het weer komt van [Open-Meteo](https://open-meteo.com/), gratis en zonder sleutel: per uur temperatuur, regen en wind voor vandaag en 7 dagen vooruit.
- Zonsopkomst, zonsondergang en schemering worden niet opgehaald maar in de pagina berekend, met de NOAA-benadering voor de coördinaten van de Zeehaenkade. Ze kloppen dus voor elk jaar vanzelf.

### Wat er bewaard wordt

Alleen op het eigen toestel, in `localStorage`:

- `beachradar2`: de filters (binnen/buiten, minimale speelduur) en de naam en het aantal spelers voor het groepsbericht
- `beachradar-theme`: licht of donker
- `beachradar-lang`: Nederlands of Engels

### Boeken en delen

- Beachradar boekt zelf niets. "Boek bij Peakz" opent de reserveringspagina van Peakz met de dag, het veldtype en de speelduur al ingevuld.
- Een gedeelde link zoals `beachradar.nl/#19dec-1800-2000-veld2` zet dag, tijd en veld in de URL. Wie hem opent, krijgt precies dat blok te zien.

## Kanttekeningen

- **Onofficiële bron.** De Foys-API heet "public" en staat verzoeken van andere websites toe, maar er is geen openbare documentatie of gebruiksvoorwaarde voor derden gevonden. Verandert Foys de API of sluit hij hem af, dan werkt Beachradar niet meer, en daar komt geen waarschuwing voor.
- **Voorwaarden van Peakz.** In de algemene voorwaarden (versie 30 juni 2025) staat dat de website en de inhoud daarvan niet zonder schriftelijke toestemming mogen worden "opgeslagen in een geautomatiseerd gegevensbestand" of openbaar gemaakt (art. 4i). Voor de app geldt een verbod op commercieel gebruik (art. 3e). Beachradar slaat niets op en is niet commercieel, maar het toont wel hun beschikbaarheid opnieuw. Toestemming van Peakz of The Sport Box is daarom het nette pad.
- **Belasting.** Elke bezoeker doet zelf 28 verzoeken. Voor een groepsapp is dat verwaarloosbaar. Bij veel bezoekers zou een kleine cache ertussen beter zijn.
