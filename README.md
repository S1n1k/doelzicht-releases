# Klaskompas

Klaskompas is een Windows-app voor Vlaamse leerkrachten. Je bereidt er je lessen mee voor en houdt je planning bij, met hulp van AI (Claude van Anthropic).

**[⬇ Download de nieuwste versie](https://github.com/S1n1k/klaskompas-releases/releases/latest)**

Nieuwste versie: **0.2.3** (10 december 2026). [Wat is er nieuw?](CHANGELOG.md)

📘 **[Handleiding: Klaskompas installeren](HANDLEIDING.md)** (Windows-app en Klaskompas in Claude)

![Lesfiche in Klaskompas](screenshots/lesfiche.png)

## Wat kun je ermee?

- **Lesfiches** met differentiatie, afgestemd op je klas
- **Toetsen en examens** met verbetersleutel, en bestaande toetsen in bulk omzetten naar je eigen vaste opbouw
- **Kwaliteitscheck** van toetsen en lesfiches naast het referentiekader voor onderwijskwaliteit (OK) van de inspectie
- **Doelenoverzicht** met alle evaluaties per klas en vak chronologisch, klaar om te exporteren
- **Rubrics en feedback**
- **Jaarplanning** op basis van je uurrooster en de schoolkalender
- **Schoolagenda**, studietaken en hybride lessen
- **Leerplannen en schooldocumenten** waar de AI rekening mee houdt
- **Export** naar Word, PDF, Excel en CSV
- Een **persoonlijke assistent** die tips geeft op basis van je eigen lessen

## Zo ziet het eruit

| Toetsen en examens | Jaarplanning |
|---|---|
| ![Toetsen](screenshots/toetsen.png) | ![Jaarplanning](screenshots/jaarplanning.png) |

| Schoolagenda |
|---|
| ![Schoolagenda](screenshots/agenda.png) |

De schermafbeeldingen tonen verzonnen voorbeeldgegevens.

## Installeren

De volledige uitleg, ook voor Klaskompas in Claude, staat in de **[handleiding](HANDLEIDING.md)**. Kort voor de Windows-app:


1. Download `Klaskompas-Setup-x.y.z.exe` bij [de nieuwste versie](https://github.com/S1n1k/klaskompas-releases/releases/latest).
2. Start het bestand. Windows kan waarschuwen dat de uitgever onbekend is (de installer is nog niet digitaal ondertekend): klik op **Meer informatie** en dan **Toch uitvoeren**.
3. Kies **Alleen voor mij** en laat de voorgestelde map staan.

Krijg je de melding "Fout bij het schrijven naar bestand"? Dan koos je een map waarvoor beheerdersrechten nodig zijn (bv. in `Program Files`). Breek af, sluit Klaskompas en installeer opnieuw met **Alleen voor mij** in de voorgestelde map.

## Wat heb je nodig?

- Windows 10 of 11 (64-bit)
- Een internetverbinding voor de AI-functies
- Een eigen **API-sleutel van Anthropic** ([console.anthropic.com](https://console.anthropic.com/settings/keys)). Het verbruik wordt afgerekend op je Anthropic-account; een Claude-abonnement (Pro/Max) kun je hiervoor niet gebruiken.

## Klaskompas in Claude

Heb je een Claude-abonnement (Pro of hoger)? Dan kun je Klaskompas met Claude Code in je eigen Claude-account zetten: je gebruikt je eigen abonnement, zonder API-sleutel of licentie, en je gegevens blijven op je eigen pc. Vraag eerst toestemming aan de maker. Hoe het werkt, staat in [deel C van de handleiding](HANDLEIDING.md#c-klaskompas-zelf-in-je-claude-account-zetten).

## Proefversie en licentie

De proefversie bevat 15 AI-aanvragen. Daarna ontgrendel je de volledige versie met een licentiecode via **Instellingen › Licentie**. Alles wat geen AI gebruikt (planning, rooster, export) blijft werken.

## Updates

Klaskompas zoekt zelf naar nieuwe versies en installeert ze wanneer je de app afsluit. Alle versies vind je bij [Releases](https://github.com/S1n1k/klaskompas-releases/releases), wat er per versie veranderde in [CHANGELOG.md](CHANGELOG.md).

## Privacy

- Je gegevens staan alleen op je eigen pc; de API-sleutel wordt versleuteld bewaard.
- Wat je naar de AI stuurt (onderwerp, doelen, sjablonen, documenten) gaat naar Anthropic om de tekst op te stellen.
- Zet geen namen of gegevens van leerlingen in de app.
- Voor het weersymbool gaat alleen een plaatsnaam naar Open-Meteo.

## Feedback of een fout gevonden?

Gebruik **Instellingen › Feedback** in de app, of [maak hier een melding](https://github.com/S1n1k/klaskompas-releases/issues/new). Deze pagina is openbaar: zet er geen gegevens van leerlingen in.

---

Deze repository bevat alleen de installers en updates; de broncode is niet openbaar.

## Rechten

© 2026 de maker van Klaskompas. Alle rechten voorbehouden.
Klaskompas is bedoeld voor eigen gebruik door de leerkracht die het van de maker kreeg. Kopiëren, doorsturen, verspreiden, wijzigen of verkopen, geheel of gedeeltelijk, mag alleen met schriftelijke toestemming van de maker. Vraag toestemming via [een melding](https://github.com/S1n1k/klaskompas-releases/issues/new).

