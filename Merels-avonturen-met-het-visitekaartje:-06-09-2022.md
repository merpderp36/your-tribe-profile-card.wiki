Geen idee hoe formeel of informeel ik dit hoor te schrijven, dus ik ga voor mijn standaard: informeel maar wel met random fancy woorden (ook random Engels, maar dat is niet al te raar aangezien de programmeertalen Engels zijn natuurlijk). Ook geen idee hoe lang het moet, dus ik ga maar voor "Woeps dat was meer tekst dan ik dacht dat het was terwijl ik zat te schrijven".

Oke, laten we beginnen met de schetsen: Ik probeerde het mezelf niet al te moeilijk te maken en gebruikte zo veel mogelijk de lay-out die ons aangereikt was. Wees gewaarschuwd: slechte vogel-schetsen ahead! (zei zij, iets te enthousiast, waarna zij zich realiseerde dat ze niet begreep hoe ze foto's in moet voegen... )

![](https://raw.githubusercontent.com/merpderp36/your-tribe-profile-card/main/assets/onpraktisch1.jpg)

(Hij is reusachtig, woeps... Don't mind mijn etui die er vrolijk boven te zien is.) Dit was de eerste schets die ik gister heb gemaakt. Ik haalde hier overduidelijk zo veel mogelijk inspiratie uit het origineel en we zien hier ook een hoopvolle poging tot een voorstel-dingetje te maken... Ik had hier al het plan om als je op Molly (mijn grasparkiet's naam) te klikken je een klein fotootje van hem te zien zou krijgen en dat is intussen gelukt door CSS te gebruiken door _:active_ achter de class van de div waarin de naam staat te zetten gevolgd door de class van de span van de foto. Ik kom later terug op mijn oorlogsvoering met die divs...

![](https://raw.githubusercontent.com/merpderp36/your-tribe-profile-card/main/assets/onpraktisch2.jpg)

Hier zien we een waar meesterwerk (just joking, it ain't that great) van een tekening van Molly onderaan de pagina (mijn excuses, ik miste mijn vogel). 

En nu naar de daadwerkelijk nuttige informatie: Ik kwam hier op het idee om mijn voorstel-verhaaltje te verkorten en dat als je dan over woorden heen zou hoveren een klein divje erbij te zien zou krijgen met meer diepgaande informatie (houdt van gamen? Hovert over gamen heen: BOEM hier zijn wat games die ze leuk vindt!). Dit wil ik zeker nog toevoegen, maar daarvoor moet ik eerst een daadwerkelijk goed kennismakingsstukje schrijven, ik was nu nog te druk bezig met het ruzien met die divs...

![](https://raw.githubusercontent.com/merpderp36/your-tribe-profile-card/main/assets/onpraktisch3.jpg)

Hier hebben we de eerste pagina die ik vandaag heb gedaan! Ik heb inderdaad succesvol een leuk lettertype gevonden en als je over mijn naam heen hovert krijgt ie inderdaad een ander lettertype en een andere kleur dankzij een _:hover_!
Lettertype gaat via _font-family_, en de kleur... Welp, bij de gehoverde is het een simpele _color_, maar bij degene die je normaal ziet gebruikte ik (na het opgezocht te hebben)

```css    
  background: -webkit-linear-gradient(white, #f556f5);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
```
Het leek me leuk om een gradient te hebben en het werkt, dus ik ben gelukkig! Ik besloot om het niet te doen bij de gehoverde (waarbij ik het niet kon laten als _font-family_ Comic Sans te gebruiken) te doen omdat ik vond dat het lettertype de gradient niet verdiende.
Ik was erg enthousiast over de gradient hier, dus dacht erover om dat ook bij de achtergrond te doen (wat ik ook heb gedaan). Er was een fase waar ik achterhaalde hoe je foto's als achtergrond te zetten en omdat ik _hover_ om een of andere reden heel leuk vind maakte ik het door middel van een simpele _background-image: url("..assets/GoodBirbMolly.jpg")_ en had zo een tijdje een prachtige blauwe achtergrond tot je met je muis de html inkwam en dus over de html heen hoverde en BOEM VOGELS! Ik realiseerde me gelukkig na enige tijd dat we niet meet rond 2008 leven en honderde herhalende foto's als je achtergrond op hyves pagina zetten niet meer de esthetische norm is. Nu is het dus een mooie overgang van geel naar blauw!

![](https://raw.githubusercontent.com/merpderp36/your-tribe-profile-card/main/assets/onpraktisch4.jpg)

Tenslotte hebben we hier de laatste pagina van vandaag, waar ik godzijdank eindelijk besloot om die witte balk weg te halen omdat ik die eigenlijk helemaal niet zo mooi vond.
Nu komen we eindelijk aan bij het div-fiasco. Ik heb het grotendeels weten te troubleshooten (did I use that correctly?), maar ze zijn nog steeds een beetje funky...
Dus. Om Molly's naam leuke kleurtjes te geven en een klik-"hey daar is een vogel"-situatie te veroorzaken, besloot ik te gaan zoeken hoe dat zoal moet. Hier ging het nog goed. Ik begreep wat er stond en hoe het zou moeten werken! Ik begon de _divs_ en _spans_ toe te voegen, wat ik had afgekeken van de uitleg hoe je een uitklapmenu kan creeeren met html en css. Ik gaf mijn _divs_ namen (ik zie nu dat ik intussen sommige van de _classes_ kan veranderen in _ID's_, in eerste instantie gebruikte ik dezelfde class voor beiden namelijk en ben vergeten er IDs van te maken toen ik ze besloot verschillende namen te geven) en na door middel van dit meesterwerk (ziet er keurig uit in mijn code, hier daarentegen niet zo, mijn excuses hiervoor):


_.Molly1 {
  position: relative;
  float: right;
  display: block;
  background: -webkit-linear-gradient(#f5ef42, #05686b);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}_

_.Molly2 {
  position: relative;
  float: left;
  padding: 0 5 0 0;
  display: block;
  background: -webkit-linear-gradient(#f5ef42, #05686b);
  -webkit-background-clip: text;
  -webkit-text-fill-color: transparent;
}_

_.Molly-content {
 display: none;
 position: absolute;
 min-width: 200px;
 z-index: 1;
}_

_.Molly1:active .Molly-content {
  display: block;
}_

_.Molly2:active .Molly-content {
  display: block;
}_

lukte het mij (nu doen alsof er niet enorm veel kopieerwerk en daarna alleen de namen hoeven veranderen plaatsvond) om het fotootje van Molly te laten verschijnen! Ik had geluk dat de img-CSS die al in de template stond (het template? de template?) mij goed beviel, dus ik heb die styling gelaten voor wat het was.
Nu zat ik helaas met een probleem: de Molly-divs besloten zich beter te voelen dan de hele _p_ paragraaf waar ze middenin stonden. Ze namen enorm veel ruimte in en besloten allebei op hun eigen regel te willen staan (er was ook nog een incident met een achtergrond-kleur die ik in het verkeerde onderdeel had gezet waardoor de hele pagina er heel funky uitzag, maar dat was gelukkig snel verholpen). Ik realiseerde me na enige hannesen met _margin_ en _padding_ dat een groot deel van de problemen verholpen konden worden als ik van de _p_ ook gewoon een _div_maakte. Dit ging inderdaad stukken beter (ze waren nu in ieder geval deel van de tekst) maar deden nog steeds wat vreemd... Ik besloot uiteindelijk _float_ te gebruiken om ze op ietwat logische plekken te krijgen en heb het daar uiteindelijk maar bij gehouden (degene aan het begin van de zin staat prima, degene die right flowed daarentegen... yiesh...). 
Ik gaf Molly2 ook maar wat _padding_ aan zijn rechterkant omdat de spatie op mysterieuze wijze weigerde te verschijnen zodat het er nu in ieder geval uitziet alsof er een spatie is.

Toen ik de _p_ veranderde in een _div_ moest ik natuurlijk een deel van de styling bijwerken, zeker toen ik eindelijk besloot die mystrieuze witte balk te verwijderen en mijn tekst daardoor ineens onder mijn foto viel. Deze _div_, wiens ID "HelptDit" is, kreeg een _margin_ van me en nu staat ie weer keurig op de juiste plek, onder de foto... in plaats van... onder de foto...


**Geen idee of ik dit ook maar enigzins goed heb gedaan dus heb hier ook nog een versimpelde samenvatting:**

**- gebruikte _:hover_ om door middel van _font-family_, _color_ en _background: "-webkit-linear-gradient(white, #f556f5);", "-webkit-background-clip: text;"en  "-webkit-text-fill-color: transparent;_" het lettertype en de kleur van mijn naam te veranderen als je er met je muis overheen gaat.**

**- gebruikte _:active_ om door middel van het veranderen van de _display_ een foto van mijn vogel te laten verschijnen als je op zijn naam klikt.**

**- gebruikte _padding_ om de tekst die zich probeerde onder mijn foto te verstoppen weer op zijn goeie plek te krijgen**

**(dat is 2 selectors en twee properties, right? En ik heb de foto's van mn schetsen toegevoegd?)**