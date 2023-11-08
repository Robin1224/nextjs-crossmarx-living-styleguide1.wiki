# Dark mode

Een van de eerste dingen waar ik aan gewerkt heb is een _dark mode_ functie. Dit leek mij erg belangrijk, omdat ik in mijn eindproduct ook een dark mode wil hebben. Dit betekent dat het belangrijk is voor de styleguide om aan te tonen hoe componenten en kleuren er uit zien in light mode èn in dark mode.

## Tailwind kleuren

<img src="https://github.com/Robin1224/nextjs-crossmarx-living-styleguide1/assets/81151231/e7afb1f5-6d08-40ab-8cb1-b3266343098f" align="left" width="400" >


Om mijn styling consistent te houden, heb ik een kleurenpalet samengesteld in Tailwind. Dit betekent dat ik mijn kleuren op 1 centrale plek kan veranderen, en dat dit vervolgens overal op mijn website gereflecteerd wordt. 

Ik importeer bovenin het bestand eerst een aantal Radix Color scales. Ik heb ervoor gekozen om Radix Colors te gebruiken, omdat ik dan een aantal kleurschalen heb die speciaal gemaakt zijn om accessible te zijn, en alle contrast-checks te doorstaan. Dit scheelt mij werk, zo kan ik gewoon de kleuren gebruiken voor de doelen waar zij bedoeld voor gemaakt zijn, zonder mij druk te hoeven maken over accessibility.

Ik importeer hier twee kleurschalen, Olive & Grass. Olive is een neutrale schaal. Het zijn verschillende tinten grijs, maar met een subtiele groene kleur. Deze schaal gebruik ik voor achtergronden, en andere neutraal gekleurde elementen zoals tekst. Grass is een fellere schaal, die bedoeld is voor elementen die daadwerkelijk kleurrijk zijn. Hover effecten, selecties, highlights, nadruk en dergelijken worden allemaal gekleurd met verschillende niveaus op de Grass schaal.

Voor iedere kleur die ik nodig heb, maar ik een Tailwind alias aan. Zo kan ik dan mijn tekst gewoon de class 'text-text-1' of 'text-text-2' geven, en weet ik dat het de juiste kleur krijgt. Ook kan ik zo mijn kleuren via de alias aanpassen en weet ik dat het vervolgens overal op de website goed komt te staan.

Daarnaast is te zien dat ik voor iedere kleur een extra alias aanmaak met de prefix `dark-`. Dit zijn - big surprise - de kleuren die te zien zijn als de dark mode aanstaat. Iedere schaal van Radix Colors heeft een bijbehorende Dark schaal, en dit zijn dan ook de kleuren die ik voor mijn dark mode heb gebruikt.

Ook is te zien dat ik in mijn Tailwind config `darkMode: class` heb staan. Dit zorgt ervoor dat ik vervolgens mijn elementen classes kan geven voor mijn dark mode door er `dark:` voor te zetten. Tailwind doet vervolgens de rest.

## Server components vs client components

Het grootste probleem waar ik tegenaan liep bij het maken van de dark mode functionaliteit is dat Next veel werkt met _server components_. Eigenlijk is het de bedoeling dat je zo veel mogelijk server components gebruikt, zodat je pagina (grotendeels) kan renderen op de server. Dit zorgt er dan uiteindelijk voor dat je pagina sneller laadt, beter de indexeren is door zoekmachines en dat de javascript dat naar de client gestuurd wordt kleiner is.

Het probleem is echter dat een server component geen interactiviteit kan hebben. React functies als State en Context Hooks werken ook niet. Dit is een probleem in mijn situatie omdat de dark mode wel via state (en een context) veranderd en bijgehouden wordt. Je kunt in Next client components gebruiken om toch de functionaliteit van state en dergelijken te hebben, maar om van de hele pagina een client component te maken is ook niet handig. Daarbij zou ik de voordelen van server components compleet verliezen (en zou ik dan eigenlijk net zo goed zonder Next kunnen werken).

### De oplossing

Ik heb veel moeten inlezen en uitproberen om de relatie tussen server en client components goed te begrijpen en tot een passende oplossing te komen, maar uiteindelijk is het mij gelukt.

De oplossing voor mijn probleem ligt in het feit dat server componenten en client componenten door elkaar gebruikt kunnen worden, en dat client componenten nog steeds gerenderd worden op de server (zonder de interactiviteit natuurlijk, en zonder een aantal andere eigenschappen die ik nog steeds niet volledig begrijp, maar dat terzijde). 

Ik was van de veronderstelling dat wanneer er een client component gebruikt wordt, ieder component hieronder in de component tree ook vervolgens als client component gezien wordt. Dit is echter niet het geval. Zolang een client component de `children` prop van react gebruikt om als wrapper te functioneren, kunnen er nog steeds server components onder staan in de component tree. Wanneer de server de components rendert, is het dan alleen belangrijk wat de locatie is van de server components binnen de client component. De daadwerkelijke functionaliteit van de client component is niet van toepassing; de server hoeft alleen te weten wat de relatie is tussen de client component en de server components binnen de client component.

De server rendert dan de pagina, inclusief client components, maar zonder de daadwerkelijke functionaliteit van die components. Deze render wordt vervolgens gestuurd naar de client, die de pagina 'hydrateert', en daarmee de functionaliteit van de client components toevoegt.

### Toepassing in mijn project

<img src="https://github.com/Robin1224/nextjs-crossmarx-living-styleguide1/assets/81151231/3ee8a2cb-d18b-451c-a0eb-dd77563b3c52" align="right" width="600" >

In mijn project betekent dit in principe dat ik mijn pagina nog steeds (grotendeels) als server components kan schrijven. De functionaliteit voor mijn dark mode plaats ik in een context wrapper die ik om mijn pagina heen zet in de `layout.tsx` (dit is code die iedere pagina deelt), waardoor al mijn pagina's dus binnen in de dark mode context staan. 

Mijn context zelf is een client component, wat te zien is aan de `"use client"` lijn bovenin het bestand. In dit component maar ik een context provider aan via een library genaamd `next-themes`.

## Next-themes

Ik gebruik in mijn project de library [next-themes](https://github.com/pacocoursey/next-themes) voor het beheren van mijn dark mode context. Dit scheelt mij een hele hoop werk, omdat het een heel aantal edge cases oplost. Daarnaast lost het ook een veelvoorkomend probleem op bij het maken van een dark mode met Next; een flikkerende pagina wanneer deze inlaadt. 

Dit probleem komt voor omdat de pagina eerst gerenderd wordt op de server, waarbij er geen thema toegepast wordt (de server weet natuurlijk niet of je dark of light mode gekozen hebt, omdat er geen interactiviteit is op server components). De website in HTML vorm zoals het verstuurd wordt naar de client is dus altijd in light mode. Wanneer de client deze versie ontvangt, wordt de javascript uitgevoerd en wordt de pagina 'gehydrateerd'. Dit betekent echter, dat als de javascript het gekozen thema uit de localStorage haalt en dit dark mode blijkt te zijn, dat het de ontvangen pagina (die overigens wit is) van de server meteen omzet naar een dark mode versie.

Deze hydratatie duurt een aantal milliseconden, en daarom krijgt de gebruiker eerst een witte pagina te zien, die vervolgens bijna meteen omgezet wordt naar een donkere pagina. Vandaar het 'flikkerende' effect. 

Next-themes lost dit probleem dus op, door een script te injecteren in `next/head` die ervoor zorgt dat het html element van de pagina geupdate wordt met het juiste thema vòòrdat de rest van de pagina laadt. 

Aan de context provider van next-themes geef ik twee attributen mee: `attribute="class"` & `enableSystem={false}`.

* attribute="class"

  > Het attribuut `attribute="class"` moet meegegeven worden omdat ik in mijn project werk met Tailwind.
  > De dark mode functionaliteit van Tailwind werkt door middel van een 'dark' css class. Dit betekent dat wanneer de dark mode enabled wordt, het `html` element van de pagina een nieuwe class genaamd `dark` krijgt. In de stylesheet worden vervolgens selectors gebruikt die dus op deze `dark` class werken, waardoor de dark mode styling toegepast wordt wanneer deze class toegevoegd wordt.

* enableSystem={false}

  > Het attribuut `enableSystem={false}` zorgt ervoor dat er niet gekeken wordt naar de systeeminstellingen om het thema van de pagina te bepalen.
  > Normaal zou ik dit wel aanzetten, maar het zorgde voor onnodige complexiteit bij het maken van het toggle element wat de dark mode aan- of uitzet. Daarnaast leek het mij bij deze pagina specifiek minder belangrijk, omdat de pagina bedoeld is om in light mode èn dark mode gebruikt te worden, om zo te zien hoe de elementen in de styleguide er in beide gevallen uitzien.

## Toggle element

<img src="https://github.com/Robin1224/nextjs-crossmarx-living-styleguide1/assets/81151231/4aaf8782-dd7a-4502-b5bb-9ed902e504c6" align="left" width="500" >

Ten slotte moest ik nog een element maken om de dark mode aan en uit te zetten. Hierbij heb ik wederom een client component gebruikt, omdat het een interactief element is wat de theme context beinvloedt. 

Bij het maken van dit element kwam ik een paar problemen tegen. Het eerste probleem was dat ik errors kreeg vanuit de server wanneer het probeerde dit element te renderen. Dit omdat de server natuurlijk geen idee heeft wat de 'theme' is. Dit heb ik uiteindelijk opgelost door de aangeraden oplossing te gebruiken vanuit next-themes zelf; namelijk een `useEffect` hook waarbij een Mounted state veranderd wordt, en op basis van deze state het element te renderen.

`useEffect` wordt alleen uitgevoerd op de client, en niet op de server. Dit betekent dat het state variabel isMounted als _false_ geinitialiseerd wordt, en dat dit op de server dus ook _false_ blijft. Op de cient wordt echter de code in de `useEffect` hook uitgevoerd, waardoor het isMounted variabel veranderd wordt naar _true_. Vervolgens renderen we het element alleen als het isMounted variabel true is, wat dus betekent dat het op de server niet gerenderd wordt, maar op de client wel.

Voor de knop zelf heb ik een klein library gebruikt genaamd `react-toggle-dark-mode`. Dit is een knop met een voorgemaakte animatie, zodat ik dit niet zelf hoefde te maken.

Ik liep bij het gebruiken van deze library echter tegen mijn volgende probleem aan: het element accepteert een `checked` prop en een `onChange` prop, en deze verwachten beiden een Boolean type variabel. Next-themes gebruikt echter geen booleans, maar string, om aan te geven welk thema geselecteerd is. 

Daarom heb ik een nieuw state variabel gemaakt, genaamd `checked`. Wanneer deze geïnitialiseerd wordt, kijkt het of het thema 'light' is. Als dat het geval is, dan wordt het variabel veranderd naar `true`. Zoniet, dan wordt het variabel `false`. Dit `checked` variabel wordt dan gegeven aan het toggle element.

Dit betekent ook dat het toggle element dus alleen het `checked` variabel verandert. Daarom heb ik daarnaast ook een side effect gemaakt met `useEffect` met `checked` als dependency. Dit betekent dat wanneer `checked` veranderd wordt, de code binnen deze `useEffect` hook wordt uitgevoerd. Deze code kijkt vervolgens of `checked` true of false is, en verandert dan het theme in next-themes. Dit wordt gedaan met de `useTheme` hook van next-themes.