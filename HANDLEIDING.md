# Klaskompas installeren

Klaskompas bestaat in twee versies: een Windows-app en Klaskompas in Claude. Ze doen hetzelfde en krijgen telkens dezelfde vernieuwingen. Het verschil zit in hoe de AI betaald wordt en waar je ze opent.

| | Windows-app | Klaskompas in Claude |
|---|---|---|
| Waar | Programma op je Windows-pc | Pagina in Claude, als app op je pc te installeren |
| AI | Eigen API-sleutel van Anthropic (betalen per gebruik) | Je eigen Claude-account, geen sleutel nodig |
| Proefversie | 15 gratis AI-aanvragen, daarna een licentiecode | Geen licentie: het verbruik telt mee in je Claude-abonnement |
| Je gegevens | Op je eigen pc | Op je eigen pc (als app geïnstalleerd), in de browser nergens |
| Spraak | Op je pc omgezet | Via Claude omgezet |

Heb je al een Claude-abonnement (Pro of hoger)? Zet Klaskompas dan zelf in je Claude-account (**deel C**). Anders kies je de **Windows-app** (deel A).
Deel B is voor wie Klaskompas in Claude al via een link kreeg, binnen dezelfde Claude-organisatie.

---

## A. De Windows-app

### Wat heb je nodig?
- Windows 10 of 11 (64-bit)
- Internet voor de AI-functies
- Een API-sleutel van Anthropic (zie stap 5)

### Stappen
1. Ga naar [de nieuwste versie](https://github.com/S1n1k/klaskompas-releases/releases/latest) en klik onder **Assets** op `Klaskompas-Setup-x.y.z.exe`.
2. Open het gedownloade bestand. Windows waarschuwt misschien dat de uitgever onbekend is: de installer is nog niet digitaal ondertekend. Klik op **Meer informatie** en dan op **Toch uitvoeren**.
3. Kies **Alleen voor mij** en laat de voorgestelde map staan. Klik op **Installeren** en daarna op **Voltooien**.
4. Klaskompas start. Typ je naam in het welkomvenster. De rondleiding toont je daarna de belangrijkste schermen.
5. **API-sleutel:**
   1. Maak een account op [console.anthropic.com](https://console.anthropic.com/settings/keys) en zet er wat tegoed op.
   2. Klik op **Create Key** en kopieer de sleutel. Die begint met `sk-ant-`.
   3. Plak hem in Klaskompas bij **Instellingen › AI-sleutel**.

   De sleutel wordt versleuteld op je pc bewaard. Een Claude-abonnement (Pro/Max) werkt hier niet: dat is een andere rekening.
6. **Licentie:** na 15 AI-aanvragen ontgrendel je de volledige versie met een licentiecode via **Instellingen › Licentie**. De code hoort bij je pc: geef daarvoor de **toestelcode** door die daar staat.

### Updates
Klaskompas zoekt zelf naar nieuwe versies. Als er een klaarstaat, meldt je assistent het. Klik op **Herstart nu**, of sluit de app: de update wordt dan vanzelf geïnstalleerd. Je gegevens blijven staan.

### Problemen
- **"Fout bij het schrijven naar bestand"** tijdens het installeren: je koos een map waarvoor beheerdersrechten nodig zijn. Breek af en installeer opnieuw met **Alleen voor mij** in de voorgestelde map.
- **Je gegevens** staan in `%APPDATA%\Klaskompas`. Maak geregeld een back-up via **Instellingen › Back-up › Maak back-up**.

---

## B. Klaskompas in Claude

### Wat heb je nodig?
- Een Claude-account (claude.ai)
- Om je werk te bewaren: de Claude-app voor Windows of Mac ([claude.ai/download](https://claude.ai/download))

### Stappen
1. Open de link naar Klaskompas die je gekregen hebt en meld je aan bij Claude.
2. Claude vraagt of Klaskompas Claude mag gebruiken. Klik op **Toestaan**. Zonder die toestemming kan Klaskompas geen lesfiches of toetsen opstellen.
3. In de browser bovenaan staat: **"Je werkt in de browser: hier wordt niets bewaard."** Klik daar op **Installeer als app** en volg de stappen van Claude. Klaskompas wordt dan een app op je pc, en vanaf dan open je hem zoals elke andere app.
4. In de app bovenaan staat: **"Geef de app toegang tot je bestanden"**. Klik op **Geef toegang** en sta het toe. Je gegevens komen dan in de map **Klaskompas** in je gebruikersmap. Ze blijven alleen op je eigen pc.
5. Typ je naam in het welkomvenster en volg de rondleiding.
6. **Weer (optioneel):** vul bij **Instellingen › Weergave › Plaats voor het weer** je gemeente in. Laat je dat leeg, dan toont het symbooltje het weer in Brussel.

### Na een nieuwe versie
Klaskompas in Claude werkt zichzelf bij telkens je het opent. Na elke nieuwe versie vraagt Claude opnieuw toestemming voor je bestanden. Klik bovenaan op **Geef toegang**: je naam en al je gegevens zijn er dan meteen weer. Typ niets opnieuw in voordat je toegang gaf.

### Problemen
- **Je moet je naam opnieuw ingeven** of je lesfiches zijn weg: je hebt nog geen toegang gegeven, of je werkt in de browser in plaats van in de app. Klik bovenaan op **Geef toegang**. In de browser wordt nooit iets bewaard.
- **"Mag niet aan je bestanden"**: klik op **Wijzig de toestemming** en sta de toegang toe.
- **"De limiet van je Claude-abonnement is bereikt"**: wacht tot je limiet vernieuwd wordt, of vraag minder in één keer (minder vragen, een kortere les).
- **Werk je toch in de browser?** Maak dan een back-up via **Instellingen › Back-up** voordat je de pagina sluit. Een volgende keer zet je die terug via **Herstel back-up**.

---

## C. Klaskompas zelf in je Claude-account zetten

Zo gebruik je Klaskompas met je **eigen Claude-abonnement**, zonder API-sleutel en zonder licentiecode. Je laat Claude Code de app in je eigen account zetten. Vraag eerst toestemming aan de maker (zie [Rechten](#rechten)).

### Wat heb je nodig?
- Een Claude-abonnement (Pro of hoger)
- De Claude-app voor Windows of Mac ([claude.ai/download](https://claude.ai/download)). Claude Code zit daarin, in de tab **Code**.

### Stappen
1. Maak een lege map, bijvoorbeeld **Documenten\Klaskompas-installatie**. Gebruik niet de map **Klaskompas** in je gebruikersmap: daar komen later je gegevens.
2. Open de Claude-app, ga naar de tab **Code** en kies die map als werkmap.
3. Kopieer deze opdracht en plak ze in Claude Code:

   ```
   Zet Klaskompas in mijn Claude-account of werk het bij.
   1. Download https://github.com/S1n1k/klaskompas-releases/releases/latest/download/Klaskompas-Claude.zip en pak het uit in de map "klaskompas-code" in deze werkmap (vervang wat er al stond).
   2. Publiceer die map met publish_files: elk bestand met zijn pad binnen die map als "as".
   3. Heb ik al een artifact met de titel "Klaskompas"? Publiceer dan een nieuwe versie daarvan. Anders: maak een nieuwe privé-artifact met de titel "Klaskompas" en het icoon "compass", en geef hem daarna de capabilities desktop, sample (met images), downloads en dictation.
   4. Geef me de link.
   ```
4. Claude vraagt onderweg toestemming, bijvoorbeeld om het bestand te downloaden en om te publiceren. Klik telkens op **Toestaan**. Dit duurt een paar minuten.
5. Open de link die Claude je geeft. Ga verder met **stap 2 van deel B** (Toestaan, Installeer als app, Geef toegang, je naam).

### Bijwerken
Is er een nieuwe versie, dan meldt je assistent het in de app. Klik op **Kopieer opdracht**, open Claude Code in dezelfde map als bij stap 2 en plak de opdracht. Daarna vraagt Klaskompas opnieuw toegang tot je bestanden: klik op **Geef toegang**. Je gegevens blijven gewoon staan.

Wil je ook een e-mail bij elke nieuwe versie? Klik op [de GitHub-pagina](https://github.com/S1n1k/klaskompas-releases) op **Watch › Custom › Releases** (je hebt daarvoor een GitHub-account nodig).

### Problemen
- **Claude Code kan geen artifact publiceren**: dat hangt af van je Claude-account. Gebruik dan de Windows-app (deel A).
- **De melding over een nieuwe versie komt niet**: ze verschijnt alleen in de geïnstalleerde app, en alleen als je pc internet heeft.

---

## Privacy (alle versies)
- Wat je aan de AI vraagt (onderwerp, doelen, sjablonen, schooldocumenten) gaat naar Anthropic om de tekst op te stellen.
- Zet geen namen of gegevens van leerlingen in Klaskompas. Bij het klasprofiel gebruik je nummers ("Leerling 1").
- Voor het weersymbool gaat alleen de plaatsnaam naar Open-Meteo.

## Hulp nodig?
Gebruik **Instellingen › Feedback** in Klaskompas, of [maak een melding](https://github.com/S1n1k/klaskompas-releases/issues/new). Die pagina is openbaar: zet er geen gegevens van leerlingen in.

## Rechten

© 2026 de maker van Klaskompas. Alle rechten voorbehouden.
Klaskompas is bedoeld voor eigen gebruik door de leerkracht die het van de maker kreeg. Kopiëren, doorsturen, verspreiden, wijzigen of verkopen, geheel of gedeeltelijk, mag alleen met schriftelijke toestemming van de maker. Vraag toestemming via [een melding](https://github.com/S1n1k/klaskompas-releases/issues/new).
