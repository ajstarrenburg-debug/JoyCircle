# JoyCircle — productplan
Vastgelegd 15 december 2026. Goedgekeurde ideeën; volgorde en technische uitwerking zijn voorstellen.

## Productprincipes
- Sociale app waarin mensen elkaar helpen, geen projectmanagementtool.
- Vertrouwde kringen van familie, vrienden en buren; besloten als standaard.
- Nederlands, warm, volwassen, toegankelijk. Behoud het goedgekeurde kleurrijke boomlogo met drie personen. Zacht perzik (#FFF0E8) als voorgestelde achtergrond met subtiele warme verlopen, oranje/turquoise accenten, donkerblauwe tekst.
- Vijf vaste tabs: Vandaag, Kringen, Nieuw, Agenda, Potjes. Extra functies contextueel, geen extra hoofdmenu's.
- Hulp vragen en aanbieden altijd gemakkelijk bereikbaar. Optionele checklists, geen verplichte projectadministratie.
- Geen competitieve ranglijsten of schuldgevoel. Proactieve hulp met toestemming.
- Alleen fictieve gegevens in openbare demo. Geen echte betalingen of privacygaranties zolang de backend ontbreekt.

## Roadmap
### 3.2 — presentatie en rust
- Automatische Spotlight-carrousel bovenaan: inspiratie, acties vanuit JoyCircle, goede doelen/instanties, relevante gesponsorde inhoud, actuele hulpvragen en foto's van afgeronde projecten.
- Voorgesteld: 6 seconden per kaart, pauzeknop, handmatig swipen, respecteer reduced motion, maximaal 20% gesponsorde kaarten en duidelijke reclamevermelding.
- Horizontale carrousels voor kringen, hulpvragen en steunpotjes; altijd toegang tot volledig overzicht.
- Warmere achtergrond, subtiele schaduw, fotografie, consistente typografie.
### 3.3 — sociale interactie en vertrouwen
- Foto's bij hulpvragen en afgeronde projecten; Samen gelukt; persoonlijke bedankjes; voortgangsupdates.
- Steunpotjes: optioneel bewijs van aankoop en resultaatfoto, bedankbericht, inzagerechten, afsluiten en verantwoorden. Geen gevoelige gegevens in openbare bewijsstukken.
- Even inchecken zonder hulpvraag; discreet hulp vragen; persoonlijk overzicht eigen bijdragen zonder competitie.
- Privéberichten, groepschat, uitnodigingen via WhatsApp/QR, notificatiecentrum. Demo simuleert deze zolang backend ontbreekt.
- Spullen lenen/uitlenen; gezamenlijke activiteiten (klusdag, buurtborrel, vrijwilligerswerk).
### 3.4 — matching en planning
- Vaardigheden daadwerkelijk koppelen aan hulpvragen; beschikbaarheid en datumprikker.
- Terugkerende hulpvragen, meerdere kringen selecteren met expliciete zichtbaarheid.
- AI-assistent optioneel: gesproken verhaal naar hulpvraag, voorgestelde kleine checklist, relevante helpers en materialen. Gebruiker bevestigt voorstellen.
- Proactieve suggesties voor hulp, opt-in en beheersbare notificaties.
### 3.5 — echte samenwerking
- Unieke gebruikers-ID's, authenticatie, database, server-side autorisatie per kring, uitnodigingsbeheer, privéberichten, veilige foto-opslag, privacyinstellingen, verwijderen/exporteren, blokkeren/melden.
- Alleen bevoegde organisator mag potje publiceren of afsluiten; expliciete toestemming voor delen buiten de kring.
- Echte accounts en beveiliging zijn een harde voorwaarde voor echte persoonlijke gegevens, gedeelde foto's, berichten en betalingen. Technische basis kan parallel eerder worden voorbereid; geen uitstel van beveiliging tot na livegebruik.
- Donatieprivacy en echte betalingsintegratie apart valideren voor lancering.
### 3.6 — samenwerking en verdienmodel
- Goede doelen, instanties, relevante professionele hulp (Werkspot-achtig), product- en materiaalvoorstellen met transparante commerciële labels.
- Extern delen van steunpotjes via echte links pas na veilige backend en betalingscontrole.
- Geen reclame in gevoelige hulpvragen; geen verkoop van persoonlijke hulpgegevens.

## Werkwijze
- Main blijft stabiele mobiele testdemo op GitHub Pages; ontwikkelbranch per versie, kleine commits, review en merge na test.
- Eén centrale backlog; nieuwe ideeën eerst toetsen op nut, eenvoud, privacy en aansluiting op bestaande schermen.
- Per release: afgebakende scope, acceptatiecriteria, changelog, regressietests en herstelmogelijkheid. Bewaar bestaande lokale demogegevens via compatibele migraties; reset alleen met toestemming.
- Test op mobiele breedtes en echte Safari/iPhone waar mogelijk, toetsenbord, contrast, fout- en lege toestanden, swipe/scroll en reduced motion.
- Meet in gebruikerstest: zelfstandig hulpvraag plaatsen, hulp aanbieden, afspraak maken, bijdrage simuleren, resultaat terugvinden. Streef naar weinig stappen zonder verborgen essentiële keuzes.
- Publiceer geen nieuwe productiefuncties met echte persoonsgegevens of geld zonder afzonderlijke veiligheidscontrole.
- Huidige implementatie: statische demo met lokale opslag; echte samenwerking en nieuwe roadmapfuncties zijn niet geleverd door dit document.
