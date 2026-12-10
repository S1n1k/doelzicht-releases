# Klaskompas installeren

Klaskompas bestaat in twee versies. Ze doen hetzelfde en krijgen telkens dezelfde vernieuwingen. Het verschil zit in hoe de AI betaald wordt en waar je ze opent.

| | Windows-app | Klaskompas in Claude |
|---|---|---|
| Waar | Programma op je Windows-pc | Pagina in Claude, als app op je pc te installeren |
| AI | Eigen API-sleutel van Anthropic (betalen per gebruik) | Je eigen Claude-account, geen sleutel nodig |
| Proefversie | 15 gratis AI-aanvragen, daarna een licentiecode | Geen licentie: het verbruik telt mee in je Claude-abonnement |
| Je gegevens | Op je eigen pc | Op je eigen pc (als app geïnstalleerd), in de browser nergens |
| Spraak | Op je pc omgezet | Via Claude omgezet |

Heb je al een Claude-abonnement? Kies dan **Klaskompas in Claude**. Anders kies je de **Windows-app**.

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

## Privacy (beide versies)
- Wat je aan de AI vraagt (onderwerp, doelen, sjablonen, schooldocumenten) gaat naar Anthropic om de tekst op te stellen.
- Zet geen namen of gegevens van leerlingen in Klaskompas. Bij het klasprofiel gebruik je nummers ("Leerling 1").
- Voor het weersymbool gaat alleen de plaatsnaam naar Open-Meteo.

## Hulp nodig?
Gebruik **Instellingen › Feedback** in Klaskompas, of [maak een melding](https://github.com/S1n1k/klaskompas-releases/issues/new). Die pagina is openbaar: zet er geen gegevens van leerlingen in.
