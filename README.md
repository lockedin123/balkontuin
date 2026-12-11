### Vrijdag 10 december

### Woensdag 9 December

### Dinsdag 8 december

Ik heb vandaag eindelijk mijn website succesvol schaalbaar gemaakt en doorgewerkt aan de vormgeving.
Het was eventjes lastig, want het werkte niet allemaal mee. Op het allergrootste scherm had ik het probleem dat
mijn foto niet werd aangesproken in de css, dus ook niet zichtbaar werd in het grote scherm. Ik heb hier een uur of twee moeten puzelen.
uiteindelijk heb ik ai moeten gebruiken om achter mijn fout te komen. Naast wat gemiste spelfouten, was het hoofdprobleem

main
display: contents;

In de code zetten, zonder dit stuk tekst kon de css niet de foto laten zien. Hierna werd het makkelijker om de website logisch schaalbaar te maken. Hiervoor heb ik ook een paar schetsen voor gemaakt in figma.

![Schets-vd-website-in-volledig-scherm](readme-images/CMD6-2schets-figma-layout.png)
![Schets-vd-website-in-ipad-scherm](readme-images/CMD6-2schets-figma-ipad-layout..png)

Deze schetsen zijn puur bedoeld om het kunenn visualiseren, en niet perse een eind product. ik heb verder gewerkt aan de wcag testen en vooral ook het corrigeren van paar onderdelen waaronder ook de bijschriften.

### Maandag 7 December

Aan het begin van de week zijn we begonnen met de tweede biweekly geek,
die ging over het handhaven van de wetgeving op het web. Wie beschermt ons namelijk van foute informatie?
We hebben gesproken over de Digital services act (DSA). We hebben zoals de eerste les wederom weer bijvragen bedacht
en onderzoeksmethodes toegelicht. zie deze hieronder.

![Bi-weekly-geek-welke-vragen-hebben-we](readme-images/CMD6-2biweeklygeek1.JPG)
![Bi-weekly-geek-Onderzoeksmethoden](readme-images/CMD6-2biweeklygeek2.JPG)

We gingen toen weer testen op toegankelijkheid. Testen met een screenreader ging redelijk maar er zijn wel paar
verbeteringspunten om aan te werken:

Schrijf tekst onder de iconen (emoji's) die ik momenteel gebruik als navigatie. Er is een bepaalde modus op
de screen reader waardoor hij niet de gehele tekst voorleest maar slechts gedeeltes. Verder moet ik er op
letten dat sommige elementen van de tekst een Engelse uitspraak hebben dus daarom ook een Engels lang element moet hebben.

Testen van de hoverstate heb ik bevonden dat er wel een fijne logische hoverstate is, maar het is nog niet bij alles
custom en eigen. dat moet ik nog aanpassen en aan sleutelen.

WCAG TEST
Tijdens het testen moest ik nog een paar dingen upgraden namelijk het valideren van mijn HTML.
Ik ben paar tags vergeten dus ik heb dat meteeen rechtgetrokken.

Heel eerlijk begreep ik wel al veel van de vragen die er stonden, echter was
het soms gewoon het geval dat sommige vragen niet toepasselijk waren voor mijn situatie

**Checkout**

Waar staat WCAG en A11y voor?

WCAG staat voor Web Content Accesibility Guidelines en stellen de norm voor toegankelijkehied op het web.
Deze wetten worden gehandhaaft en dient gevolgd te worden door organisaties met een website.
Deze officiële teksten zijn best langdradig, ingewikkeld en tekstueel. het A11y project zorgt er dus voor
dat deze wetten wordden omgezet in een simpelere checklist. Ook weet ik dat a11y staat voor trouw zijn aan, en
Acessability als codeer grapje. Ik weet niet hoe dat vertaalt.

Wat vind je lastiger, je laptop/websites alleen met een toetsenbord bedienen of met een screenreader?
Waarom? Waar moet je nog mee oefenen?

Persoonlijk vind ik het werken met een screenreader het lastigste omdat je als ontwerper
natuurlijk alles visueel ontwerpt, en daar hou je rekening mee. Een screenreader is in
dat geval alles wat je niet ziet, en dan is het lastig om rekening mee te houden.
Ik merk ook dat wanneer ik ontwerp vanuit her perspectief van iemand die slecht ziet, je ietsjes
meer verplaats in diens schoenen, en dan vallen er opeens heel veel extra dingen op.

Met welke beperking rekening houden vind je het meest lastig?
Het is soms inderdaad lastig om rekening te houden met mensen die een visuele
beperking ervaren, omdat wel invloed heeft op de vormgeving. Niet alleen met kleur maar ook met soorten
tekstgrootte, afstand etc.

Vind je dat je beperkt wordt in wat je kunt ontwerpen
Of heb je wellicht al manieren gevonden om vanuit een solide basis -
die voor iedereen toegankelijk is - allemaal leuke en mooie extra's toe te voegen als je
bezoekers dat goed vinden??
Tot een bepaald punt word ik wel beperkt, vooral als ik graag iets uniek wil
maken, het is nu door alle regels heel erg uniform en doorsnee, omdat je niet heel veel vrijheid
hebt met de restricties. Ik kan zeker nog steeds wel uniek ontwerpen maar het is wat lastiger.

Naast nadelen moet ik bekennen dat het met wel helpt met dingen waar je eigenlijk niet vaker over nadenkt,
zoals expressief schrijven zonder het gebruik van visuele metaforen. Hiermee bedoel ik: in plaats van
schrijven over een sombere dame met een blauwe trui, schrijvenn over een sombere dame met een trui zo diep blauw
dat het haar verdriet weerspiegelde.

### Vrijdag 4 December

We zijn deze les begonen met een HTML validator test. Ik was dus aan het coderen dus de errors die ik moest verbeteren hadden daar mee te maken.
Een probleem was dat er een tag ontbrak in een Article tag. dit heb ik verbeterd totdat er geen fouten meer waren. Omdat ik nog bezig ben,
en niet helemaal klaar. Ik zal deze test nog een keer runnen als ik meer code heb.

![html-testen-op-bruibaarheid](readme-images/CMD6_2Htmlchecker.png)

Ik heb ook kort gewerkt aan het aanpassen de code zodat het iets logischer is voor de beoordelingsgesprekken.

**feedback gesprek Vasilis**
Beperk de stappen voor jezelf en werk in kleinerer iteraties, werk ook met andere gemotiveerde zodat je betere dingen kan bereiken.
werk met mains ipv divs, en werk in articles. Werk van klein naar groot maar doe dat ook letterlijk. Werk het uit tot je tevreden bent.

**feedback gesprek Barbara**
Ik heb een nieuwe schets gemaakt voor mijn vormgeving, omdat ik niet tevreden was met mijn huidge vormgeving. Dit was omdat mijn vormgeving heel kitsch was, en de website ook nog niet heel mooi was. "Dat zorgde voor een überlelijk resultaaat". Barbara was enthousiast over mijn nieuwe richting maar vond het wel belangrijk om te focussen op de code.

De website is responsive, maar verder heb ik ook nagedacht over hoe de grote versie er uit zou zien. Ik had bedacht om een het zijwaarts uit te lijnen. Ook heb ik mijn idee van de nav besproken waarin je makkelijk van vorige naar volgende kan gaan die je volgt tijdens het lezen op de website.
Barbara stelde ook voor om horizontaal te scrollen. ik stelde toen voor om een horizontale layout te doen, maar om alsnog door te klikken via de nav.
ze was groot fan van mijn concept.

Wat is HTML validatie, waarom is het belangrijk en hoe heb je dat vandaag uitgevoerd?
HTML validatie is kijken of er foutjes of problemen zijn met de geschreven code. Deze oplossen zorgt ervoor dat de website beter bruikbaar is voor de website, maar ook voor mensen met een functie beperking.
Welke dingen vielen je op?
Ik had gelukkig maar een foutje waarbij ik een haakje verkeerd tagde, maar dat was snel opgelost.
Welke feedback heb je ontvangen tijdens het gesprek met je docenten?
zie hierboven.

![Opzet-schetsen-Barbara](readme-images/CMD6-2Barbaraschetsen.HEIC)

\*_Practicum Dialogs en Position_
Tijdens het practica hebben we gewerkt aan de positie van elementen. Je hebt vijf versies: Position Absolute, Position fixed, Position Relative , Static en Sticky. Tijdens het gebruiken van position relative is het verstandig om te kiezen voor translate ipv position omdat dit zorgt voor minder.

Position fixed en sticky zijn beide handig voor een cookie button, overlay etc. De sticky blijft op de positie in een grid maar volgt je mee zodra je voorbij de parent scrollt.

![Practica-dialogs-en-positions](readme-images/CMD6_2Prpositions_dialogs.png)

### Woensdag 2 december

We hebben deze les een uitleg gehad over het tekenen van wireflows. Wireflows zijn een combinatie van een flow en een wireframe. Als opdracht hadden we naar Ryanairs website gekeken, omdat deze laatst erg opviel tijdens het kijken voor vakantie. Het belangrijkste patroon wat telkens terugkomt op de pagina is fake scarcity. Bij elke pagina staat er nadrukkelijk bij dat er nog een paar aanwezig zijn. Een tweede probleem wat opduikt tijdens het boeken zijn de extra kosten die er later nog bij komen.

Ik heb hieronder zelf een schets gemaakt die deze problemen, en paar andere problemen proberen op te lossen.

![Ryan-Air-Redesign](readme-images/CMD6-2darkpatternsredesign.HEIC)

Tijdens de les hebben we besproken welke soorten handicaps je kunnen hinderen tijdens het surfen op het internet. We hebben meerdere testen gedaan waar we deze handicaps konden ervaren en een screenreader gebruikt.

![Beperkingen-ervaren](readme-images/CMD6-2beperkingen-ervaren.HEIC)

Wat is een wireflow en wat heb je er aan?
Een wireflow is een combinatie tussen de flow van je website en de wireframe. Het zijn lofi schetsen van hoe je navigeert door je website.
je maakt met deze schetsen duidelijk wat de beteknis van elk scherm.

Wat zijn dark UX patterns? Geef drie voorbeelden...
Dark patterns zijn patronen die voorkomen op websites die de gebruikers sturen in een kant wat wenselijk is voor de host, maar juist misleidend kan zijn voor de gebruiker.
voorbeelden van Dark patterns zijn Fake scarcity zoals "er zijn nog 3 beschikbaar" Tweede voorbeeld zijn verborgen kosten. De website adverteert met 30 euro, maar er komt nog 20 euro bovenop inclusief 20 euro administratiekosten en 10 euro verzendkosten.
het laatste voobeeld is Roach Motel, dat is het opzettelijk lastig maken van uitschrijven voor een service en of website.

**Practicum 2 december**

We hebben dit practicum gewerkt aan het maken van responsive grids. Dit verliep persoonlijk heel goeed, omdat het voor mezelf intuïtiever is dan de vorige methode. Ik heb de opdrachten gemaakt en doorwerkt in mijn website

![Tompouce-responsive-grids](readme-images/CMD6-2Responsivegrids.png)
![Vakantiefotos-responsive-grids](readme-images/CMD6-2Responsivegrids2.png)

### Maandag 30 november

De officiële start van de tweede blok. Dit blok gaan we ons vooral richten op de wetgeving die je moet kennen tijdens het ontwerpen van een website. De twee belangrijkste wetten zijn:

De online privacy wet, ook wel De Algemene Verordening Gegevensbescherming (AVG)
De Europese Toegankelijkheidswet (European Accessibility Act, EAA)

We hebben besproken hoe bedrijven om moeten gaan met data en wat de belangrijkste onderdelen zijn van een cookie melding. Hiervoor hebben we de website van Volkskrant en Paradiso.

![Cookie-Consent](readme-images/CMD6-2cookieconsent.heic)

De conclusie die ik kan trekken is dat Volkskrant niet duidelijk genoeg is

We hebben ook tijdens de les een presentatie gehad van Vasilis over verschillende HTML elementen en de functie daarvan. Toen hebben we ene opzet gedaan voor het formulier op onze website.

## Sprint 1

### Vrijdag 27 november

Het einde van sprint 1. Ik heb vandaag de Digal garden bijgewerkt en mijn voortgangsgesprek en retrospect gehad. Ik heb mijn zelfevaluatie en retrospective ingevuld deze les.
Ik heb aan het einde van het de dag een feedback gesprek gehad met Vasilis. de conclusie die ik trek bij dit gesprek was dat ik mijn planning beter op orde moest krijgen, en alleen moest werken met de code die uitgereikt was door de docenten. Verder was hij wel enthousiast, maar er was nog weinig om te laten zien.

Hieronder de opdracht van Charley met alle schetsen.
![Restrospect-1](readme-images/cmd6retrospect1.HEIC)
![Retrospect-3](readme-images/cmd6retrospect3.HEIC)
![Zelfevaluatie](readme-images/cmd6zelfevaluatie.HEIC)

### Donderdag 26 november

Vandaag heb ik mijn laatste voorbereidingen gedaan aan de retrospective. Ik moet heel eerlijk zijn in de learning log, dus dat zal ik ook zijn. Ik ben veelste laat begonnen met het schrijven in html en eigenlijk aangeven dat ik er geen bal van begrijp. Justus heeft me heel erg geholpen hirmee. Ik heb W3schools, webdev, en paar gemini searches gebruikt om de code beter te begrijpen. En eerlijk gezegd is het nog niet af, omdat het niet proper reageert maar ik heb wel wat gedaan, en daar ben ik al redelijk trots op. er valt nog veel te doen echter.

### Woensdag 25 november

Deze les hebben we gekeken naar de vaktermen en het belang van de visuele vormgeving. De kern van de presentatie ging over het belang van vorm, cohesie en balans.Dit kan je vooral bereiken door het gebruiken van een consistent ontwerp systeem. Ik heb deze les schetsen gemaakt en heb gekeken naar welke Gestalt-principes verwerkt kunnen worden in mijn eindproduct. Ik heb besloten dat ik eigenlijk al veel had gedaan wat betreft de 3 principes (contrast, hiërarchie en witruimte). In mijn ontwerp kies ik ervoor om op mobiel een heel compact ontwerp te maken en op een groter scherm juist veel witruimte over te laten.

Ook had ik een zinnig gesprek met Justus waar ik veel waarde aan hechtte, namelijk het sentiment om juist te beginenn en dan om te kijken hoe ver je komt.

![De-Originele-Schets](readme-images/CMD6originele-plan.HEIC)
![De-drie-schetsen](readme-images/CMD63schetsen.HEIC)

Noem 3 Gestalt- of Design-principes op en laat de ander uitleggen wat ze betekenen en doen.

1. Symmetrie, het spiegelen van foto’s en teksten. Een van de makkelijkste manieren om cohesie en rust op de website te creëren.
2. Ingevulde hiaten/Spelen met negatieve ruimte. Het suggereren van vormen die er niet daadwerkelijk zijn.
3. Balans. Het ervoor zorgen dat een pagina logisch opgemaakt is.
   Een grid biedt ruimte om te spelen (vrijheid), maar tegelijkertijd ook eenheid en structuur (vastigheid). Wat wordt hiermee bedoeld? 
   Werken in een grid geeft de ontwerper een vast ontwerpsysteem om in te bouwen. Dit zorgt voor een logische opstelling en geeft rust. Je bent echter wel vrij om te spelen met deze grid. Niet alles hoeft een perfect vierkant, en symmetrisch.
   Welk principe neem je mee in een laatste iteratie van je eigen Garden? 
   Ik denk dat het voor mij handig is om te werken in een grid, met meer aandacht voor de hiërarchie.

### Dinsdag 24 November

Deze dag heb ik vooral besteed aan het updaten van mijn readme. Ik heb foto's toegevoegd, en vooral paar teksten opnieuw gechreven. Ook heb ik de praticums waarop ik ahcterliep gedaan.

### Maandag 23 November

We begonnen vandaag met de bi-weekly geek. We hebben gediscussieerd over onderwerpen mbt. internet en de mens. We hebben een opdracht gemaakt waarin we vragen moeten stellen bij een hoofdvraag zodat we een meer genuanceerd antwoord kunnen vormen.
Het was voor deze opdracht ook belangrijk dat we wisten welke onderzoekmethodes het beste waren per vraag.

![Onze-team1-biweekly-geek](readme-images/cmd6biweeklygeek1.HEIC)
![Onze-team2-biweekly-geek](readme-images/CMD6biweeklygeek2.HEIC)
![Cheat-sheet-Onderzoeksmethodes](readme-images/cmd6onderzoek.HEIC)

Leg uit wanneer een website 'lelijk' wordt en geef voorbeelden wat je kan doen om deze 'lelijke' onderdelen te fixen?
Wanneer een website tekst bevat die niet schaalbaar is en van het scherm verdwijnt. Het is ook belangrijk dat de foto’s en andere dingen ook schaalbaar blijven. Dit doe je door een grid of layout te gebruiken.
Vertel welke volgende stap je neemt om je website responsive te maken.
Het lijkt mij verstandig om inderdaad te gaan werken vanuit een grid en of een lay-out zodat het scherm mee schaalt.
Kun je het ontwerp en de bouw van je eigen Garden (zo uit je hoofd)
onderbouwen in Webby vocabulair?

### Vrijdag 20 November

Feedback: Met 1 gek element werken, werkt heel goed. Laat de website echter niet afhankelijk zijn van één functie og ontwerp. Als deze funtie niet werkt, is de kans groot dat de rest van de website ook niet zal werken.

### Woensdag 18 November

Op de woensdag hebben we gewerkt aan de visual research naar mijn website. We hebben in de les daarvoor een template op een MIRO bord. De link van het bord staat onderaan de dag. We begonnen de dag met een presentatite/pitch gedaan over ons onderwerp. Mijn gekozen onderwerp is: 'De hercontextualisering van absurde internetcultuur: Memes & Brainrot" de sfeerwoorden die ik heb gekozen zijn "Ruw, Anarchisme, Counterculture, Chaos, Waanzin, Dada" deze woorden heb gekozen omdat internetcultuur veel regels van bestaande kunstvormen over neemt. Het volgt geen regels, het vouwt geen doekjes en iedereen kan iets betekenen voor de scène. Memes en brainrot baseren zich op popcultuur, controverses, en op het absurde. Deze regels gelden ook voor het internet.

![Visual Research Stap 1: Directe visuale beelden. ](readme-images/CMD6VisualResearchstap1.png)
![Visual Research Stap 2: Abstracte Visuele vertaling. ](readme-images/CMD6visualresearch2.png)
![Visual Research Stap 3: Uitgangspunten opschrijven](readme-images/CMD6Visualresearch3.png)

![Crazy 8](readme-images/Crazy8cmd6.HEIC)

Deze crazy 8 heb ik gemaakt op basis van mijn sfeerwoorden namelijk Chaos en Waanzin. De beste ideën in de crazy 8 zijn idee 4 en idee 8. Een logisch schermbouwen met een of 2 absurde elementen. De uitgangspunten waren opzich wel te herleiden, aldus Claudia en Teun.
Is het idee online te vertalen? Hoe zouden vorm/ kleur of typografie in een schermontwerp kunnen worden getoond?
De gepresenteerde concepten zouden vertaald kunnen worden naar css, maar ik durf niet met zekerheid te zeggen hoe gemakkelijk dit is.
Wat betreft nieuwe technieken leren, is het antwoord ja. Ik leer bij elk stukje css iets nieuws, omdat ik vrijwel niks ken van html noch css.

![Crazy-eight](crazy8cmd6.HEIC)
![]
Checkout

1. Leg uit waar het Visual Research in 3 stappen naartoe werkt?
   -Analyseer je oorspronkelijke inspiratie, kijk wat je hebt gekozen en waarom
   -Abstraheer je inspiratie, zoek foto’s die aansluiten bij je originele idee
   -Schrijf je uitgangspunten op en kijk met wat je kan gaan ontwerpen.
1. Vertel in 2 zinnen waar jouw Garden over gaat, en met welke content je dat gaat doen (beeld, tekst, sound, animatie enz).
   Mijn onderwerp is de hercontextualisering van absurde internetcultuur: Memes & Brainrot, waarin ik foto’s van het internet opnieuw ga ontleden op een zinvolle en interessante manier. Tekst/foto’s
1. Vertel kort welk idee van de Crazy 8 je het liefst zou willen uitvoeren/ verder zou willen onderzoeken.Ik zou het liefste plan 4 en 8 uit willen werken.

Miro Link
https://miro.com/app/board/uXjVEPsWKDc=/?share_link_id=481559051952

### Dinsdag 17 November

### Maandag 16 November

Vandaag gingen we met de grote groep aan de slag met de betekenis achter een Digitale tuin. We gingen begrijpend lezen, en een artikel systematisch scannen. Verder hebben we websites geanalyseerd vanuit verschillende webringen om te beoordelen welke Webby zijn, en welke niet. Dit was nuttig,. omdat ik meteen kon oriënteren wat ik graag wou maken. Hier na hebben we onze eigen verkenning gedaan naar wat we graag zouden willen maken.

Ik heb hier al kort over nagedacht. Ik vond het vroeger ontzettend leuk om nieuwe dingen te leren en dan vooral via "buzzfeed" achtige lijstjes, waarin ze info op een tijdlijn, lijstje of ranking zetten. of andere dingen te beoordelen. Ik heb een grote intresse voor het internet. Waarschijnlijk ga ik zo iets maken.

Het onderwerp wat ik heb gekozen is het hercontextualisering van internet cultuur zoals memes en brainrot. De reden dat ik dit onderwerp heb gekozen is omdat ik dit aanschouw als een zeldzame intressante hobby. Tijdens doomcsrollen op verschillende platformen verzamel ik intressante media die ik zou kunnen schilderen. Ik ben namelijk van mening dat er een bepaalde kunst zit achter het maken van deze onzin. Door een combinatie van pop cultuur, ai, herkenbre thema's en photbashing resulteert in een absurde cultuur.

![Analyse-webby-websites](readme-images/Analysewebsitescmd6.HEIC)
![Analyse-webby-websites2](readme-images/analysewesbite2cmd6.HEIC)

Checkout

1. Een digital Garden is een experimentele website wat tussen een website en blog is zit. De reden waarom het anders is dan die twee, is omdat een Blog lineair werkt, en omdat een website af is. Een DIgital garden is dat niet. Het is een altijd evoluerend concept wat elk moment uitgebreid zou kunnen worden.
2. Een webby website is een toegankelijke website voor mensen met een beperking, maar ook toegankelijk voor iedereen. HEr is een zelf ingerichte gevarieerde website. Het moet ook zich kunnen aanpassen aan de gebruikers instellingen. De websites die me gek genoeg het meeste inspireerde waren de websites die het gekste waren en juist niet aan de regels voldoen van een normale commerciële website. Katten met laserogen, prints en allerlei andere dingen. Het web is anarchistisch en wild, en de mogelijkheid om alles te maken motiveert erg.
3. Wat mij het meeste inspireerde waren ook de grote digitale collecties van informatie die mensen hebben. Collecties van furry art, kralenkettingen en busfoto's.
   ik ben geïnteresseerd om het zelfde te doen en een collectie maken van de kennis die ik bezit. Natuurlijk wel met een extra element, zodat het leuk blijft.
   De oneindige mogelijkheden zijn het meest motiverende element.

## Sprint 0

### 13 november

Ik heb deze dag gewerkt aan Schetsen en Interactie gedaan. Ik heb eerst schetsen gedaan, omdat de Docent voor interactie afwezig was. Het schetsen was niet nieuw voor mij, omdat ik al een achtergrond heb in illustratie. Toch was het even fijn om aan de slag te gaan en paar regels mee te nemen. Wat ik meeneem van het schetsen is het maken van duidelijke omlijningen, en het belang van annotaties bij schetsen. Meeste schetsen hebben annotaties nodig, behalve als ze heel, heel goed zijn.

Hieronder staan de schetsen die we hebben gemaakt als opdracht. Meeste van deze schetsen heb ik nog wat bij gekras, uit vermaak. Daarom zien de schetsen er waarschijnlijk ietsjes anders uit.

![Rechte-lijnen-trekken](readme-images/Rechtelijnentrekkenoefening.HEIC)
![Vierkanten-tekenen](readme-images/Vierkantentekenen.HEIC)
![Telefoon-schetsen](readme-images/Telefoontekenen.HEIC)
![schetsen-app9292](readme-images/9292Demoschets.HEIC)

### 11 November 2026

Het is zover, we beginnen echt met de code. Het programma voor vandaag was Praktische CSS en Fonts met kleur en effect. Ik heb meegevolgd met de eerste opdracht, deze was makkelijk te volgen en te begrijpen. De code werd goed uitgelegd en ik denk dat ik wel een paar stukken code kan overnemen voor mijn eigen website. Bij Fonts en kleuren ging het wat moeilijker, omdat ik zelf code moest typen. Ik heb aan de hand van de uitleg mezelf proberen uit te leggen wat code doet en waarom.
Code gaat voor mij niet vanzelf, dus ik zal dit blok beter moeten bijbenen en onderzoek doen om hetzelfde resultaat als andere te krijgen.

### 9 November 2026

Vandaag was de launch van Het Web is voor iedereen. Ik vind dit wel ontzettend spannend omdat het blok veel om coderen draait, en ik dat nog niet zo goed kan. Ik sta wel open om het te leren. Het opzetten van de editor en website verliep al lastig, maar dat was omdat ik het verkeerd las.

Checkout
1 Een sourcehosting platform is een server (platform) waarop je je files, en uiteindelijk je website kan hosten. IK ehb er voor gekozen om Github te gebruiken omdat deze het meeste voor de hand lagen.
2 De domeinnaam die ik heb gekozen is "Mattijshuis.ml" Omdat dat ten eerste mijn naam is, maar ten tweede omdat ik nog niet zeker ben wat voor website ik wil bouwen. Ik wil niet "MattijsBouwbedrijven.nl" hebben, en dan er achter komen dat ik graag toch over bloemen wil schrijven.

# Einde van de log, heel erg bedankt voor het lezen :->
