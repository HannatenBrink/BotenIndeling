# Boten indeling

Een webpagina om roeiers per dag in te delen in boten.

Open de pagina via GitHub Pages: https://hannatenbrink.github.io/BotenIndeling/

## Gebruik

1. **Leden**: voeg leden toe of laad een ledenbestand (`.txt`) via *Laad uit bestand*.
2. **Boten**: de standaard boten komen uit `boten.json`. Iedereen kan ze daarna in de pagina aanpassen; *Zet standaard boten terug* laadt `boten.json` opnieuw.
3. **Indeling**: vink aan wie er is (of plak de tekst van afspreken.nl), kies eventueel voorkeursboten en klik op *Maak indeling*.

## Privacy

Alle gegevens (leden, voorkeuren) blijven in de browser van je eigen toestel.
Er wordt niets naar GitHub of een andere server gestuurd.
Zet ledenbestanden dus **niet** onversleuteld in deze repository.
Wel mag `leden.enc`: dat is het ledenbestand versleuteld met een wachtwoord
(maak het in de pagina bij Leden → *Ledenbestand met wachtwoord maken*).
Indelers laden het met *Laad leden van de wouw* en het wachtwoord. Kies een lange zin van 4 à 5 woorden en geef die persoonlijk door.
Maak af en toe een back-up met *Download leden als .txt*.

## Standaard boten aanpassen

Pas `boten.json` aan (direct op GitHub met het potloodje), of:
stel de boten in de pagina goed in, kies *Download boten als .txt*,
hernoem dat bestand naar `boten.json` en upload het naar deze repository.
Nieuwe gebruikers krijgen dan automatisch deze boten.

## Icoontje

`icon.svg`, `icon-180.png` en `icon-192.png` zijn het icoontje (wit roeibootje op rood) voor de bladwijzer
of het beginscherm van een telefoon. Zet ze naast `index.html` in deze repository.
