# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Eén gebruiker: Eduard. Hij gebruikt de app op zijn iPhone in de sportschool, tussen sets door en vaak met één hand. De telefoon ligt tijdens de rust ook op de bank of de vloer.

## Product Purpose

De app toont de training die de Gezondheid-hub klaarzet en legt vast wat Eduard echt deed. Geslaagd is: snel en foutloos loggen, ook zonder bereik, en nooit een sessie kwijt.

## Positioning

De app is dom, de hub is slim. Er zit geen coaching, progressie of analyse in de app: die rekent de hub uit. De app vervangt Strong.

## Operating Context

- Vóór de training staat `plan/next.json` klaar; de app haalt het op en vult alles vooraf in.
- Tijdens de training: sets afvinken, kilo's en herhalingen bijstellen, rusten, RPE kiezen. Supersets gaan per ronde.
- Vaak loopt er een podcast en gaat het scherm op slot.
- Na de training gaat de sessie als JSON naar de privérepo `workout-data`.

## Capabilities and Constraints

- Geïnstalleerde PWA via "Zet op beginscherm". Vanilla HTML, CSS en JS, zonder build-stap, framework of dependencies.
- Werkt offline: een sessie staat eerst lokaal en synct zodra het kan.
- Het datacontract in `ARCHITECTUUR.md` is leidend.
- Alles blijft in kg bewaard; kabel- en gewichtenstapels mogen in lb getoond worden.
- De repo is openbaar: geen persoonlijke data en geen token in code of documentatie.

## Brand Commitments

- Nederlands, beknopt, ISO-datums.
- Altijd donker; een lichte modus is niet nodig (besluit 2026-12-20).

## Evidence on Hand

`app/voorbeeld-plan.json` is voorbeelddata. Echte plannen en sessies staan in de privérepo en horen hier niet in.

## Product Principles

1. De volgende tik moet zonder zoeken te vinden zijn.
2. Wat gelogd is, klopt: geen aanvullingen en geen verwisselde waarden.
3. Geen netwerk is een normale situatie, geen fout.
4. Nieuwe functies voegen geen tikken toe aan het afvinken van een set.

## Accessibility & Inclusion

Tikvlakken voor afvinken van minstens 44 px, tekstcontrast van minstens 4,5:1, en elke bediening noemt voor VoiceOver de oefening en het setnummer. Kleur is nooit het enige signaal.
