# Klaskompas installeren

Klaskompas werkt in Claude. Je gebruikt je **eigen Claude-abonnement**: geen API-sleutel, geen licentiecode. Je gegevens blijven op je eigen pc.

> ⚠️ **Nooit namen van leerlingen.** Typ nergens in Klaskompas namen of andere gegevens van leerlingen: niet in het klasprofiel, niet in een opdracht, niet in een opgeladen document. Gebruik altijd **nummers** ("Leerling 1", "Leerling 2"). Wat je aan de AI vraagt, gaat naar Anthropic.

Vraag eerst toestemming aan de maker voordat je Klaskompas installeert (zie [Rechten](#rechten)).

## Wat heb je nodig?
- Een Claude-abonnement (Pro of hoger)
- De Claude-app voor Windows of Mac ([claude.ai/download](https://claude.ai/download)). Claude Code zit daarin, in de tab **Code**.

Meer heb je niet nodig: je hoeft geen extra programma's te downloaden. Claude downloadt en installeert Klaskompas zelf, met wat al in Windows of macOS zit. Ontbreekt er toch iets, dan installeert Claude het voor je en vraagt het eerst je toestemming.

## Installeren
1. Maak een lege map, bijvoorbeeld **Documenten\Klaskompas-installatie**. Gebruik niet de map **Klaskompas** in je gebruikersmap: daar komen later je gegevens.
2. Open de Claude-app, ga naar de tab **Code** en kies die map als werkmap.
3. Kopieer deze opdracht en plak ze in Claude Code:

   ```
   Zet Klaskompas in mijn Claude-account of werk het bij.
   1. Download https://github.com/S1n1k/klaskompas-releases/releases/latest/download/Klaskompas-Claude.zip en pak het uit in de map "klaskompas-code" in deze werkmap (vervang wat er al stond). Gebruik daarvoor wat al in Windows of macOS zit (PowerShell, curl of tar). Ontbreekt er toch een programma, installeer het dan zelf (op Windows met winget) en zeg me wat je installeerde.
   2. Publiceer die map met publish_files: elk bestand met zijn pad binnen die map als "as".
   3. Heb ik al een artifact met de titel "Klaskompas"? Publiceer dan een nieuwe versie daarvan. Anders: maak een nieuwe privé-artifact met de titel "Klaskompas" en het icoon "compass", en geef hem daarna de capabilities desktop, sample (met images), downloads en dictation.
   4. Geef me de link.
   ```
4. Claude vraagt onderweg toestemming, bijvoorbeeld om het bestand te downloaden en om te publiceren. Klik telkens op **Toestaan**. Dit duurt een paar minuten.
5. Open de link die Claude je geeft.
6. Claude vraagt of Klaskompas Claude mag gebruiken. Klik op **Toestaan**. Zonder die toestemming kan Klaskompas geen lesfiches of toetsen opstellen.
7. In de browser bovenaan staat: **"Je werkt in de browser: hier wordt niets bewaard."** Klik daar op **Installeer als app** en volg de stappen van Claude. Klaskompas wordt dan een app op je pc, en vanaf dan open je hem zoals elke andere app.
8. In de app bovenaan staat: **"Geef de app toegang tot je bestanden"**. Klik op **Geef toegang** en sta het toe. Je gegevens komen dan in de map **Klaskompas** in je gebruikersmap. Ze blijven alleen op je eigen pc.
9. Typ je naam in het welkomvenster en volg de rondleiding.
10. **Weer (optioneel):** vul bij **Instellingen › Weergave › Plaats voor het weer** je gemeente in. Laat je dat leeg, dan toont het symbooltje het weer in Brussel.

## Bijwerken
Is er een nieuwe versie, dan meldt je assistent het in de app. Klik op **Kopieer opdracht**, open Claude Code in dezelfde map als bij stap 2 en plak de opdracht. Daarna vraagt Klaskompas opnieuw toegang tot je bestanden: klik bovenaan op **Geef toegang**. Je naam en al je gegevens zijn er dan meteen weer. Typ niets opnieuw in voordat je toegang gaf.

Wil je ook een e-mail bij elke nieuwe versie? Klik op [de GitHub-pagina](https://github.com/S1n1k/klaskompas-releases) op **Watch › Custom › Releases** (je hebt daarvoor een GitHub-account nodig).

## Problemen
- **Claude Code kan geen artifact publiceren**: dat hangt af van je Claude-account. Vraag de maker om hulp.
- **De melding over een nieuwe versie komt niet**: ze verschijnt alleen in de geïnstalleerde app, en alleen als je pc internet heeft.
- **Je moet je naam opnieuw ingeven** of je lesfiches zijn weg: je hebt nog geen toegang gegeven, of je werkt in de browser in plaats van in de app. Klik bovenaan op **Geef toegang**. In de browser wordt nooit iets bewaard.
- **"Mag niet aan je bestanden"**: klik op **Wijzig de toestemming** en sta de toegang toe.
- **"De limiet van je Claude-abonnement is bereikt"**: wacht tot je limiet vernieuwd wordt, of vraag minder in één keer (minder vragen, een kortere les).
- **Werk je toch in de browser?** Maak dan een back-up via **Instellingen › Back-up** voordat je de pagina sluit. Een volgende keer zet je die terug via **Herstel back-up**.

## Privacy
- **Nooit namen of gegevens van leerlingen.** Gebruik in het klasprofiel en overal elders nummers ("Leerling 1"). Schrap namen ook uit documenten voordat je ze oplaadt.
- Wat je aan de AI vraagt (onderwerp, doelen, sjablonen, schooldocumenten) gaat naar Anthropic om de tekst op te stellen.
- Je gegevens staan alleen op je eigen pc, in de map **Klaskompas** in je gebruikersmap.
- Voor het weersymbool gaat alleen de plaatsnaam naar Open-Meteo.

## Hulp nodig?
Gebruik **Instellingen › Feedback** in Klaskompas, of [maak een melding](https://github.com/S1n1k/klaskompas-releases/issues/new). Die pagina is openbaar: zet er geen gegevens van leerlingen in.

## Rechten

© 2026 de maker van Klaskompas. Alle rechten voorbehouden.
Klaskompas is bedoeld voor eigen gebruik door de leerkracht die het van de maker kreeg. Kopiëren, doorsturen, verspreiden, wijzigen of verkopen, geheel of gedeeltelijk, mag alleen met schriftelijke toestemming van de maker. Vraag toestemming via [een melding](https://github.com/S1n1k/klaskompas-releases/issues/new).
