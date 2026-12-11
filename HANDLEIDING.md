# KrijtLijn installeren

Eerste keer? Volg het **[stappenplan met schermafbeeldingen](STAPPENPLAN.md)**.

KrijtLijn werkt in Claude. Je gebruikt je **eigen Claude-abonnement**: geen API-sleutel, geen licentiecode. Je gegevens blijven op je eigen pc.

> ⚠️ **Nooit namen van leerlingen.** Typ nergens in KrijtLijn namen of andere gegevens van leerlingen: niet in het klasprofiel, niet in een opdracht, niet in een opgeladen document. Gebruik altijd **nummers** ("Leerling 1", "Leerling 2"). Wat je aan de AI vraagt, gaat naar Anthropic.
>
> Als extra vangnet: zet de namen van je leerlingen in de **namenlijst** (Instellingen › Gegevens en hulp › Privacy). Je kunt ze ook inlezen uit een Excel-, CSV-, PDF- of Word-bestand, of in de geïnstalleerde app uit een foto of scan. De lijst blijft op je pc. Elke naam uit die lijst wordt [leerling] in alles wat naar Claude gaat. Foto's en scans krijg je altijd eerst te zien: de geïnstalleerde app maakt de namen die ze herkent zwart, en je sleept zelf zwarte vakken over wat nog weg moet.

Vraag eerst toestemming aan de maker voordat je KrijtLijn installeert (zie [Rechten](#rechten)).

## Wat heb je nodig?
- Een Claude-abonnement (Pro of hoger)
- De Claude-app voor Windows of Mac ([claude.ai/download](https://claude.ai/download)). Claude Code zit daarin, in de tab **Code**.

Meer heb je niet nodig: je hoeft geen extra programma's te downloaden. Claude downloadt en installeert KrijtLijn zelf, met wat al in Windows of macOS zit. Ontbreekt er toch iets, dan installeert Claude niets zelf: het zegt je wat er ontbreekt.

## Installeren
1. Maak een lege map, bijvoorbeeld **Documenten\KrijtLijn-installatie**. Gebruik niet de map **KrijtLijn** in je gebruikersmap: daar komen later je gegevens.
2. Open de Claude-app, ga naar de tab **Code** en kies die map als werkmap.
3. Kopieer deze opdracht en plak ze in Claude Code:

   ```
   Zet KrijtLijn in mijn Claude-account of werk het bij.
   1. Download https://github.com/S1n1k/krijtlijn-releases/releases/latest/download/KrijtLijn-Claude.zip en pak het uit in de map "krijtlijn-code" in deze werkmap (vervang wat er al stond). Gebruik daarvoor wat al in Windows of macOS zit (PowerShell, curl of tar). Ontbreekt er een programma, installeer dan niets: stop en zeg me wat er ontbreekt.
   2. Publiceer die map met publish_files: elk bestand met zijn pad binnen die map als "as".
   3. Heb ik al een artifact met de titel "KrijtLijn", "Doelzicht" of "Klaskompas" (oude namen)? Publiceer dan een nieuwe versie daarvan, met de titel "KrijtLijn"; heeft hij nog de capability dictation, declareer daarna desktop, sample (met images) en downloads zonder dictation. Anders: maak een nieuwe privé-artifact met de titel "KrijtLijn" en het icoon "pencil", en geef hem daarna de capabilities desktop, sample (met images) en downloads. Geen dictation (geen spraak: stemmen kunnen namen bevatten).
   4. Open de link meteen in mijn standaardbrowser (Windows: start "" "<link>", macOS: open "<link>") en geef me de link. Zeg er in één zin bij wat ik nog moet doen: was KrijtLijn nieuw, klik dan in de browser op "Installeer als app" en daarna in de app op "Geef toegang"; was het een update, open dan de app en klik op "Geef toegang".
   ```
4. Claude vraagt onderweg toestemming, bijvoorbeeld om het bestand te downloaden en om te publiceren. Klik telkens op **Toestaan**. Dit duurt een paar minuten.
5. De link gaat vanzelf open in je browser. Gebeurt dat niet, klik dan op de link die Claude je geeft.
6. Claude vraagt of KrijtLijn Claude mag gebruiken. Klik op **Toestaan**. Zonder die toestemming kan KrijtLijn geen lesfiches of toetsen opstellen.
7. In de browser bovenaan staat: **"Je werkt in de browser: hier wordt niets bewaard."** Klik daar op **Installeer als app** en volg de stappen van Claude. KrijtLijn wordt dan een app op je pc, en vanaf dan open je hem zoals elke andere app.
8. In de app bovenaan staat dat de app toegang tot je bestanden nodig heeft. Klik op **Geef toegang** en sta het toe. Je gegevens komen dan in de map **KrijtLijn** in je gebruikersmap. Ze blijven alleen op je eigen pc.
9. Typ je naam in het welkomvenster. Daarna neemt KrijtLijn je mee door de volledige rondleiding (13 stappen): begin bij de Uploadzone en klik telkens op **Volgende**. Sluit je de app halverwege, dan begint de rondleiding de volgende keer opnieuw. Later start je ze opnieuw bij **Instellingen**.
10. **Weer (optioneel):** vul bij **Instellingen › Weergave › Plaats voor het weer** je gemeente in. Het weersymbool staat naast KrijtLijn, bovenaan links. Laat je de plaats leeg, dan toont het het weer in Brussel.
11. **Open laten na sluiten (optioneel):** klik bij **Instellingen › Sluiten** op **Zet in het systeemvak** en sta het toe. KrijtLijn krijgt dan een icoon rechts onderaan bij de klok. Sluit je het venster, dan blijft KrijtLijn meestal open op de achtergrond; klik op het icoon om het terug te halen. Echt afsluiten: rechtsklik op het icoon en kies **Exit**.

## Claude in Chrome (optioneel, voor Skore)
Wil je punten, feedback of rapportcommentaar automatisch laten invullen in **Skore** van Smartschool? Dan heb je de Chrome-extensie **Claude in Chrome** nodig.
1. Open Google Chrome en ga naar [claude.ai/chrome](https://claude.ai/chrome). Klik op **Toevoegen aan Chrome** en bevestig.
2. Klik rechtsboven in Chrome op het puzzelstukje en zet **Claude** vast. Meld je aan met hetzelfde Claude-account als voor KrijtLijn.
3. In KrijtLijn ga je naar **Toetsen › Skore**, kies je het veld en klik je op **Kopieer opdracht voor Claude in Chrome**.
4. Open Skore in Chrome, open Claude in Chrome en plak de opdracht. Claude controleert eerst of de volgorde en de punten kloppen.

De opdracht bevat nooit namen, alleen leerlingnummers en punten. Kijk het resultaat altijd na voordat je iets publiceert in Skore.

## Bijwerken
Had je de app al als Doelzicht of Klaskompas? Dan werk je hem gewoon bij zoals hieronder: hij krijgt de nieuwe naam en neemt je gegevens bij het eerste openen over uit de oude map Doelzicht of Klaskompas.

KrijtLijn kijkt bij elk openen of er een nieuwe versie is. Is die er, dan staat je assistent in vuur en vlam, met het label **Nieuwe versie!**, en zwaait hij naar je. Klik op **Kopieer opdracht**, open Claude Code in dezelfde map als bij stap 2 en plak de opdracht. Daarna vraagt KrijtLijn opnieuw toegang tot je bestanden: klik bovenaan op **Geef toegang**. Je naam en al je gegevens zijn er dan meteen weer. Typ niets opnieuw in voordat je toegang gaf.

**Opmerkingen in Claude**: Claude laat je op elke artifact opmerkingen geven door ergens in de pagina te klikken. Dat is een functie van Claude, niet van KrijtLijn: je hebt ze niet nodig. Vraag je Claude om die opmerkingen uit te voeren, dan past hij alleen jouw eigen exemplaar aan. Bij de volgende update wordt dat overschreven. Fouten of wensen meld je dus beter aan de maker, dan krijgt iedereen ze.

Wil je ook een e-mail bij elke nieuwe versie? Klik op [de GitHub-pagina](https://github.com/S1n1k/krijtlijn-releases) op **Watch › Custom › Releases** (je hebt daarvoor een GitHub-account nodig).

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
- Je gegevens staan alleen op je eigen pc, in de map **KrijtLijn** in je gebruikersmap.
- Voor het weersymbool gaat alleen de plaatsnaam naar Open-Meteo.

## Hulp nodig?
Gebruik **Instellingen › Feedback** in KrijtLijn, of [maak een melding](https://github.com/S1n1k/krijtlijn-releases/issues/new). Die pagina is openbaar: zet er geen gegevens van leerlingen in.

## Rechten

© 2026 de maker van KrijtLijn. Alle rechten voorbehouden.
KrijtLijn is bedoeld voor eigen gebruik door de leerkracht die het van de maker kreeg. Kopiëren, doorsturen, verspreiden, wijzigen of verkopen, geheel of gedeeltelijk, mag alleen met schriftelijke toestemming van de maker. Vraag toestemming via [een melding](https://github.com/S1n1k/krijtlijn-releases/issues/new).
