# Stappenplan: KrijtLijn installeren en gebruiken

Dit stappenplan neemt je stap voor stap mee: van installeren tot je eerste lesfiche. Reken op een kwartier.
KrijtLijn is gemaakt door **Thomas L.**, leerkracht.
KrijtLijn is gratis. Helpt het je? [♥ Trakteer op een koffie](https://ko-fi.com/krijtlijn) (nooit verplicht).

> ⚠️ **Nooit namen van leerlingen.** Typ nergens in KrijtLijn namen of andere gegevens van leerlingen. Gebruik altijd nummers ("Leerling 1"). Wat je aan Claude vraagt, gaat naar Anthropic.

**Inhoud**
1. [Wat heb je nodig?](#1-wat-heb-je-nodig)
2. [KrijtLijn installeren](#2-krijtlijn-installeren)
3. [De eerste keer openen](#3-de-eerste-keer-openen)
4. [Je documenten toevoegen in de Uploadzone](#4-je-documenten-toevoegen-in-de-uploadzone)
5. [Rooster, leerplannen en instellingen nakijken](#5-rooster-leerplannen-en-instellingen-nakijken)
6. [Aan de slag](#6-aan-de-slag)
7. [Bijwerken naar een nieuwe versie](#7-bijwerken-naar-een-nieuwe-versie)
8. [Goed om te weten](#8-goed-om-te-weten)

De schermafbeeldingen tonen een voorbeeldleerkracht (Sarah) van een voorbeeldschool.

---

## 1. Wat heb je nodig?

- Een **Claude-abonnement** (Pro of hoger). KrijtLijn gebruikt je eigen abonnement: geen API-sleutel, geen licentiecode.
- De **Claude-app** voor Windows of Mac: download ze op [claude.ai/download](https://claude.ai/download) en meld je aan.
- **Toestemming van de maker** (zie [Rechten](HANDLEIDING.md#rechten)).

Meer niet. Claude downloadt en installeert KrijtLijn zelf.

---

## 2. KrijtLijn installeren

**Stap 1. Maak een lege map.**
Bijvoorbeeld `Documenten\KrijtLijn-installatie`. Gebruik **niet** de map `KrijtLijn` in je gebruikersmap: daar komen later je gegevens.

**Stap 2. Open Claude Code.**
Open de Claude-app, klik bovenaan op de tab **Code** en kies de map van stap 1 als werkmap.

**Stap 3. Plak de opdracht.**
Kopieer deze opdracht volledig (knop rechtsboven in het grijze vak) en plak ze in Claude Code. Druk op Enter.

```
Zet KrijtLijn in mijn Claude-account of werk het bij.
1. Download https://github.com/S1n1k/krijtlijn-releases/releases/latest/download/KrijtLijn-Claude.zip en pak het uit in de map "krijtlijn-code" in deze werkmap (vervang wat er al stond). Gebruik daarvoor wat al in Windows of macOS zit (PowerShell, curl of tar). Ontbreekt er een programma, installeer dan niets: stop en zeg me wat er ontbreekt.
2. Publiceer die map met publish_files: elk bestand met zijn pad binnen die map als "as".
3. Heb ik al een artifact met de titel "KrijtLijn", "Doelzicht" of "Klaskompas" (oude namen)? Publiceer dan een nieuwe versie daarvan, met de titel "KrijtLijn"; heeft hij nog de capability dictation, declareer daarna desktop, sample (met images) en downloads zonder dictation. Anders: maak een nieuwe privé-artifact met de titel "KrijtLijn" en het icoon "pencil", en geef hem daarna de capabilities desktop, sample (met images) en downloads. Geen dictation (geen spraak: stemmen kunnen namen bevatten).
4. Open de link meteen in mijn standaardbrowser (Windows: start "" "<link>", macOS: open "<link>") en geef me de link. Zeg er in één zin bij wat ik nog moet doen: was KrijtLijn nieuw, klik dan in de browser op "Installeer als app" en daarna in de app op "Geef toegang"; was het een update, open dan de app en klik op "Geef toegang".
```

**Stap 4. Klik op Toestaan.**
Claude vraagt onderweg een paar keer toestemming, bijvoorbeeld om het bestand te downloaden en om te publiceren. Klik telkens op **Toestaan**. Dit duurt een paar minuten.

**Stap 5. KrijtLijn opent in je browser.**
Als Claude klaar is, gaat KrijtLijn vanzelf open in je browser. Gebeurt dat niet, klik dan op de link die Claude je geeft.
Claude vraagt of KrijtLijn Claude mag gebruiken: klik op **Toestaan**. Zonder die toestemming kan KrijtLijn geen lesfiches of toetsen opstellen.

**Stap 6. Installeer KrijtLijn als app.**
Bovenaan staat een balk: *"Je werkt in de browser: hier wordt niets bewaard."* Klik rechts op **Installeer als app** en volg de stappen van Claude. Vanaf nu open je KrijtLijn zoals elke andere app op je pc.

![In de browser: klik op Installeer als app](screenshots/stappen/01-browser.png)

**Stap 7. Geef toegang.**
In de app staat bovenaan een balk die vraagt om toegang tot je bestanden. Klik op **Geef toegang** en sta het toe. Je gegevens komen in de map `KrijtLijn` in je gebruikersmap en blijven op je eigen pc.

![In de app: klik op Geef toegang](screenshots/stappen/02-geef-toegang.png)

> Typ niets in voordat je toegang gaf: anders wordt het niet bewaard.

---

## 3. De eerste keer openen

**Stap 8. Typ je naam.**
Het welkomvenster vraagt hoe KrijtLijn je mag noemen. Typ je naam en klik op **Aan de slag**.

![Welkomvenster](screenshots/stappen/03-welkom.png)

**Stap 9. Doorloop de rondleiding.**
Meteen daarna start de rondleiding: 13 korte stappen langs alle schermen. Klik telkens op **Volgende** tot **Aan de slag!**. De eerste keer kun je ze niet overslaan: zo weet je zeker waar alles staat. Sluit je de app halverwege, dan begint de rondleiding de volgende keer opnieuw. Later start je ze opnieuw bij **Instellingen › Start de rondleiding opnieuw**.

![Rondleiding, stap 1: de Uploadzone](screenshots/stappen/04-rondleiding.png)

---

## 4. Je documenten toevoegen in de Uploadzone

De **Uploadzone** (menu links, onderaan bij *School*) is de plek waar KrijtLijn al zijn informatie haalt. Alles wat Claude maakt, houdt zich aan wat hier staat.

**Stap 10. Sleep je documenten in het vak.**
Sleep je bestanden naar **Sleep je documenten hierheen**, of klik erop om ze te kiezen. PDF, Word, Excel, tekst en foto's werken allemaal. Begin met:
- je **uurrooster**, de **schoolkalender** en eventueel het **examenrooster**: die worden meteen ingelezen voor je agenda en jaarplanning;
- je **leerplan** of doelenkader;
- de documenten van je school: evaluatiebeleid, schoolafspraken, ROK-kader, didactische fiches, toetssjabloon…

Tip: je kunt een bestand vanuit elk scherm op **Uploadzone** in het menu slepen.

**Stap 11. Kijk de checklist na.**
Links staat de checklist: **groen ✓** = toegevoegd, **rood ✗** = ontbreekt nog. Heb jij iets niet nodig (bijvoorbeeld de TOP-X checklist)? Vink het rechts uit: het wordt grijs en telt niet meer mee.

![Uploadzone met checklist](screenshots/stappen/05-uploadzone.png)

**Stap 12. Kijk bij elk document de soort na.**
Onder het vak staat de lijst van je documenten. KrijtLijn raadt de **soort** uit de bestandsnaam. Klopt die niet, kies dan de juiste: elke soort is een puntje van de checklist. Bij **Geldt voor** vink je aan waarvoor Claude het document gebruikt (lesfiches, toetsen, examens, opdrachten, TOP-X, jaarplanning).

![Documenten: soort en Geldt voor](screenshots/stappen/06-documenten.png)

---

## 5. Rooster, leerplannen en instellingen nakijken

**Stap 13. Rooster en kalender nakijken.**
Open **Rooster en kalender**. Kijk het ingelezen uurrooster en de kalender na en pas aan wat niet klopt. Vul verderop per klas het **aantal leerlingen** in.

![Rooster en kalender](screenshots/stappen/07-rooster.png)

**Stap 14. Leerplan koppelen.**
Open **Leerplannen**. Kijk de doelen na (codes en formulering moeten overeenkomen met het officiële leerplan) en vink aan voor welke **klassen** het leerplan geldt.

![Leerplannen](screenshots/stappen/08-leerplannen.png)

**Stap 15. Over jou.**
Open **Instellingen › Jij en je klassen**. Vul je naam in, en je **afkorting** zoals op de roosters van je school: dan haalt Claude alleen jouw lessen uit een schoolrooster. Vink de vakken aan die je geeft.

![Instellingen: Over jou](screenshots/stappen/09-instellingen.png)

**Stap 16. Scholenkoepel.**
Kies iets verderop bij **Standaardwaarden** je **scholenkoepel**. Claude volgt dan de leerplannen en de visie van die koepel.

![Scholenkoepel](screenshots/stappen/11-koepel.png)

**Stap 17. Naam en logo van je school (optioneel).**
Open **Instellingen › Weergave**. Vul bij *Persoonlijke assistent* de naam van je school in en kies je **schoollogo**. Het logo staat daarna klein naast *Instellingen* in het menu.

![Naam en logo van je school](screenshots/stappen/10-school-logo.png)

---

## 6. Aan de slag

**Stap 18. Je eerste lesfiche.**
Open **Lesfiche**. Kies klas en vak, typ een onderwerp, kies eventueel doelen uit het leerplan en duid kenmerken van de klas aan (zonder namen). Klik op **Maak lesfiche**. Na een minuutje staat ze rechts. Je kunt rechtstreeks in het blad typen.
Met **Kopieer voor Smartschool** (oranje knop) plak je ze in je Smartschool-planner. Met de knoppen ernaast bewaar je ze als **Word**, **Excel**, **PDF** of **ZIP**.

![Lesfiche](screenshots/stappen/12-lesfiche.png)

**Stap 19. Het vinkje.**
Na het maken leest Claude de lesfiche meteen na, naast het referentiekader voor onderwijskwaliteit (en het ROK-kader uit je Uploadzone). In de lijst *Mijn lesfiches* zie je dan:
- een **groen ✓**: geen werkpunten;
- een **oranje ⚠** met een getal: zoveel werkpunten. Open de fiche en kijk onderaan bij *Kwaliteitscheck* wat je kunt verbeteren.

Dat gebeurt ook bij toetsen en examens. Uitzetten kan bij **Instellingen › Claude**.

![Groen vinkje en oranje werkpunt](screenshots/stappen/13-vinkje.png)

**Stap 20. Toetsen en evaluatie.**
Open **Toetsen en evaluatie**. Kies de soort (formatieve of summatieve toets, examen, opdracht), de leerstof en de klas. Je krijgt de toets met puntenverdeling per doel, verbetersleutel en (als je dat aanvinkt) meteen een rubric. In de tabbladen bovenaan vind je ook *Rubric en feedback* en *Resultaten uit Skore*.

![Toetsen en evaluatie](screenshots/stappen/14-toetsen.png)

**Stap 21. Jaarplanning.**
Open **Jaarplanning**. Kies klas en vak, het leerplan en eventueel wensen, en klik op **Stel jaarplanning voor**. Claude verdeelt je lessen over het schooljaar volgens je rooster en de schoolkalender. Valt er een les weg, dan schuift alles mee.

![Jaarplanning](screenshots/stappen/15-jaarplanning.png)

**Stap 22. Leerlijn per graad (optioneel).**
Onderaan links bij **Leerlijn per graad** kies je een leerplan en een graad en klik je op **Maak leerlijn**. Claude toont welke doelen in welk jaar aan bod komen en hoe ze opbouwen. De leerlijn komt ook in je Uploadzone (bij Leerlijnen).

![Leerlijn per graad](screenshots/stappen/16-leerlijn.png)

**Stap 23. Schoolagenda.**
De **Schoolagenda** toont je week volgens je uurrooster: per lesuur je les uit de jaarplanning, je lesfiches, toetsen en notities. Klik op een lesuur om een notitie toe te voegen.

![Schoolagenda](screenshots/stappen/17-agenda.png)

---

## 7. Bijwerken naar een nieuwe versie

KrijtLijn kijkt bij elk openen of er een nieuwe versie is. Is die er, dan staat je assistent rechtsonder **in vuur en vlam** met het label **Nieuwe versie!**

1. Klik op **Kopieer opdracht**.
2. Open Claude Code in **dezelfde map als bij stap 1** (de map waarin `krijtlijn-code` staat) en plak de opdracht.
3. Klik op **Toestaan** als Claude het vraagt.
4. Open daarna de app en klik op **Geef toegang**. Je naam en al je gegevens zijn er meteen weer.

![Melding van een nieuwe versie](screenshots/stappen/18-update.png)

---

## 8. Goed om te weten

- **Je gegevens** staan alleen op je eigen pc, in de map `KrijtLijn` in je gebruikersmap. Maak af en toe een back-up via **Instellingen › Gegevens en hulp › Back-up**.
- **Hulp in de app**: klik op een **?** naast een titel voor korte uitleg.
- **Opmerkingen in Claude**: Claude laat je op elke pagina opmerkingen geven. Dat heb je voor KrijtLijn niet nodig. Fouten of wensen meld je beter via **Instellingen › Feedback** of [een melding op GitHub](https://github.com/S1n1k/krijtlijn-releases/issues/new) (openbaar: geen gegevens van leerlingen).
- **Problemen?** Kijk bij [Problemen in de handleiding](HANDLEIDING.md#problemen).
- **KrijtLijn steunen?** KrijtLijn is gratis. Wil je toch iets teruggeven, dan kan dat met [een koffie op Ko-fi](https://ko-fi.com/krijtlijn). Nooit verplicht.
