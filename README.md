# Klaskompas

Klaskompas is een Windows-app voor Vlaamse leerkrachten. Je bereidt er je lessen mee voor en houdt je planning bij, met hulp van AI (Claude van Anthropic).

**[⬇ Download de nieuwste versie](https://github.com/S1n1k/klaskompas-releases/releases/latest)**

## Wat kun je ermee?

- **Lesfiches** met differentiatie, afgestemd op je klas
- **Toetsen en examens** met verbetersleutel, en bestaande toetsen in bulk omzetten naar je eigen vaste opbouw
- **Rubrics en feedback**
- **Jaarplanning** op basis van je uurrooster en de schoolkalender
- **Schoolagenda**, studietaken en hybride lessen
- **Leerplannen en schooldocumenten** waar de AI rekening mee houdt
- **Export** naar Word, PDF, Excel en CSV
- Een **persoonlijke assistent** die tips geeft op basis van je eigen lessen

## Installeren

1. Download `Klaskompas-Setup-x.y.z.exe` bij [de nieuwste versie](https://github.com/S1n1k/klaskompas-releases/releases/latest).
2. Start het bestand. Windows kan waarschuwen dat de uitgever onbekend is (de installer is nog niet digitaal ondertekend): klik op **Meer informatie** en dan **Toch uitvoeren**.
3. Kies **Alleen voor mij** en laat de voorgestelde map staan.

Krijg je de melding "Fout bij het schrijven naar bestand"? Dan koos je een map waarvoor beheerdersrechten nodig zijn (bv. in `Program Files`). Breek af, sluit Klaskompas en installeer opnieuw met **Alleen voor mij** in de voorgestelde map.

## Wat heb je nodig?

- Windows 10 of 11 (64-bit)
- Een internetverbinding voor de AI-functies
- Een eigen **API-sleutel van Anthropic** ([console.anthropic.com](https://console.anthropic.com/settings/keys)). Het verbruik wordt afgerekend op je Anthropic-account; een Claude-abonnement (Pro/Max) kun je hiervoor niet gebruiken.

## Proefversie en licentie

De proefversie bevat 15 AI-aanvragen. Daarna ontgrendel je de volledige versie met een licentiecode via **Instellingen › Licentie**. Alles wat geen AI gebruikt (planning, rooster, export) blijft werken.

## Updates

Klaskompas zoekt zelf naar nieuwe versies en installeert ze wanneer je de app afsluit. Alle versies vind je bij [Releases](https://github.com/S1n1k/klaskompas-releases/releases).

## Privacy

- Je gegevens staan alleen op je eigen pc; de API-sleutel wordt versleuteld bewaard.
- Wat je naar de AI stuurt (onderwerp, doelen, sjablonen, documenten) gaat naar Anthropic om de tekst op te stellen.
- Zet geen namen of gegevens van leerlingen in de app.
- Voor het weersymbool gaat alleen een plaatsnaam naar Open-Meteo.

## Feedback of een fout gevonden?

Gebruik **Instellingen › Feedback** in de app, of [maak hier een melding](https://github.com/S1n1k/klaskompas-releases/issues/new). Deze pagina is openbaar: zet er geen gegevens van leerlingen in.

---

Deze repository bevat alleen de installers en updates; de broncode is niet openbaar.
