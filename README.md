# FarmVille Cosy – Alpha 0.5

## Starten
Open `index.html` in je browser. Voor PWA/offline-functionaliteit host je de map via HTTPS, bijvoorbeeld GitHub Pages.

## Nieuwe productieketens
- **Dieren voeren:** dieren produceren alleen wanneer een cyclus met het juiste voer gestart wordt. Dubbelklik op een dier om te voeren; dubbelklik opnieuw wanneer het product klaar is om te verzamelen.
- **Kippen:** 1 pluimveevoer per cyclus; pluimveevoer maak je in de voermolen met 2 maïs + 1 haver → 4 voer (15 min).
- **Koeien:** 2 basisvoer per cyclus; basisvoer maak je met 3 tarwe → 3 voer (10 min).
- **Schapen:** 1 basisvoer per cyclus.
- **Varkens:** 2 basisvoer per cyclus.
- **Zuivelhuis:** 2 melk → 1 boter (15 min); 3 melk → 1 kaas (30 min).
- **Voermolen:** 2 tarwe → 2 bloem (20 min), naast de twee voerrecepten.
- Productie loopt door wanneer de browser gesloten is.
- Elk productiegebouw heeft één productieslot tegelijk.
- Productie controleert de vrije schuurcapaciteit voordat grondstoffen worden verbruikt.

## Andere functies
- Direct slepen van dieren en gebouwen.
- Uitbreidbaar boerderijterrein.
- Levelgebonden ontgrendeling van gebouwen.
- Schuur met 100 opslagplaatsen; opslagschuur voegt 75 toe.
- Savegames van eerdere versies worden waar mogelijk gemigreerd.
- Eigen SVG-sprites en eenvoudige dierlijke idle-bewegingen.

## Besturing
- Selecteren: tik op akker, dier of gebouw.
- Akkers / Zaaien / Oogsten: sleep over meerdere tegels.
- Verplaatsen: selecteer het gereedschap en sleep een dier of gebouw.
- Dieren: dubbelklik om een productiecyclus te starten met voer; dubbelklik opnieuw als het product klaar is.
- Voorraad: start recepten en verkoop afgewerkte producten.

## Opmerking
De productie- en groeitijden zijn prototypewaarden en kunnen later gebalanceerd worden. Alpha 0.5 is een singleplayer cosy-game; geen multiplayer of premiumfuncties.


## Alpha 0.6 – Boerderijwinkel en economie
- Volledige winkel met zaden, dieren, gebouwen en gronduitbreidingen.
- Alle winkelproducten zijn vanaf het begin beschikbaar; er zijn geen levelvereisten.
- De winkel toont prijzen, groeiduur, verkoopwaarde, XP en productinformatie.
- Aankopen zijn economisch gestuurd: dieren en gebouwen zijn fors duurder, en gronduitbreiding volgt een steile exponentiële prijscurve.
- De zaadprijs wordt nog steeds per ingezaaide akker betaald; de winkelknop selecteert het gewas.
- Gronduitbreiding kost achtereenvolgens ongeveer 250, 438, 766, 1.340, 2.345, 4.104 en 7.182 munten.
