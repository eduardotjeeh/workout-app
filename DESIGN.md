---
name: Schijven
colors:
  achtergrond: "#211e24"
  kaart: "#2d2931"
  vlak: "#3d3843"
  vlak-op: "#574f5f"
  diep: "#19161c"
  rand: "#8d8394"
  tekst: "#f8f3ec"
  gedempt: "#bfb5c1"
  actie: "#f8f3ec"
  op-kleur: "#1c191f"
  goed: "#6fd196"
  let-op: "#ffab70"
  fout: "#ff9b8f"
  schijf-blauw: "#5b9bff"
  schijf-geel: "#ffc63d"
  schijf-groen: "#52c483"
rounded:
  kaart: "24px"
  veld: "14px"
  rond: "999px"
---

# Design: Schijven

Gekozen op 2026-12-20 (W23) uit drie richtingen. De tokens hierboven staan als variabelen bovenaan `app/style.css`; dat bestand is leidend.

## Idee

Trainen met gekleurde halterschijven. Elke oefening heeft een eigen schijfkleur en houdt die overal: vinkvak, A1/A2-label, gekozen RPE en de stang. Zo zijn de twee oefeningen van een superset niet te verwisselen.

## Kleur

- **Schijfkleuren** zijn identiteit, geen betekenis. Blauw, geel, groen op volgorde in de training (`kleur-0` t/m `kleur-2`, daarna opnieuw). `--k` is de volle kleur; `--k-stil` is dezelfde kleur voor wat nog moet.
- **Crème** is de actie: hoofdknop, timerbalk, focusring. Niet gebruiken als versiering.
- **Goed, let op, fout** kleuren alleen tekst en de afgelopen timer, nooit een vinkvak of label.
- Vlakken scheiden met toon (`achtergrond` → `kaart` → `vlak` → `vlak-op`), niet met lijnen. Alleen invoervelden hebben een rand.
- Kleur is nooit het enige signaal: er staat altijd een label, vinkje, naam of vorm bij.
- De app is altijd donker.

## Letter

`ui-rounded`, op de iPhone SF Pro Rounded, in de hele app. Geen download. Cijfers die verspringen krijgen `tabular-nums`. Kleinste tekst is 0,8 rem.

## Vorm

- Knoppen en steppers zijn pilvormig, icoonknoppen en vinkvakken rond, kaarten 24 px, velden 14 px.
- Iconen zijn SVG in één lijnstijl (`ICONEN` in `app/app.js`). Geen losse tekens of emoji als icoon.

## Vinkvak

| Toestand | Vorm |
|---|---|
| Open | dunne ring met een gat, in `--k-stil`; in een superset staat A1 of A2 erin |
| Volgende | dikke ring in `--k`, en lichtere steppers |
| Gedaan | dichte schijf in `--k` met vinkje; steppers zonder vlak |
| Overgeslagen | gestreepte grijze ring; waarden doorgestreept |

## De stang

Het ene herkenbare element, bovenin. Eén schijf per werkset, met wat ruimte tussen oefeningen. Laag is nog te doen, volle hoogte is gedaan, plat en grijs is overgeslagen. Opwarmsets tellen niet mee.

Hij blijft bovenin staan tijdens het scrollen (W25) en is één knop: een tik brengt de volgende set in beeld, of de sessienotitie als er niets meer open staat. De schijven zelf zijn geen losse knoppen; daar zijn ze te smal voor.

## Beweging

Alleen om een toestand te laten zien: de schijf die omhoog komt op de stang, de timerbalk en het oplichten van de syncstatus. Geen animatie op de setlijst: die wordt bij elke tik opnieuw opgebouwd. `prefers-reduced-motion` zet alles uit.

## Maten

Afvinken is minstens 44 × 44 px. De stepperknoppen zijn 44 px hoog en op 375 px breed scherm 37 px breed. Tekstcontrast is minstens 4,5:1, ringen minstens 3:1.
