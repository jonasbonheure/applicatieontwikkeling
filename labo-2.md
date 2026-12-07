# Labo 2 – Ontwerp een bruikbare bezoekersroute

## 1. Doel van de website

Voor dit labo heb ik mijn bestaande WordPress-website **AutoPassion** verder uitgewerkt.

AutoPassion is een informatieve website voor autoliefhebbers en mensen die geïnteresseerd zijn in de wereld van auto's. De website behandelt verschillende soorten auto's, van exclusieve supercars tot compacte stadswagens.

**Doelgroep:** Autoliefhebbers en geïnteresseerden die meer willen leren over verschillende autotypes, hun kenmerken en eigenschappen.

**Bezoekersvraag:**

Welke soorten auto's bestaan er en welke eigenschappen maken elke autoklasse uniek?

Het doel is dat bezoekers snel begrijpen waarover de website gaat en gemakkelijk meer informatie kunnen vinden over verschillende soorten auto's.

## 2. Pagina's en bezoekersroute

Ik heb gewerkt met twee pagina's:

- **Startpagina:** Welkom bij AutoPassion
- **Infopagina:** Ontdek de verschillende soorten auto's

De bezoekersroute is als volgt:

1. De bezoeker opent de startpagina.
2. De bezoeker leest de introductie van AutoPassion.
3. De bezoeker klikt op de link naar de informatiepagina.
4. Op de informatiepagina ontdekt de bezoeker verschillende autotypes.
5. Via de navigatie kan de bezoeker terugkeren naar de startpagina.

**Pagina-URL's:**

- Startpagina: `http://localhost:8080/`
- Infopagina: `http://localhost:8080/?page_id=21`


## 3. Navigatie en gedeelde onderdelen

In het begin had mijn website nog geen navigatiebalk.

Ik heb via de WordPress-editor de navigatie toegevoegd aan de header. Ik heb links naar de startpagina en de informatiepagina toegevoegd.

Daarna heb ik gecontroleerd of de navigatie op beide pagina's zichtbaar was en of de links correct werkten.

De header wordt op beide pagina's gebruikt. Hierdoor herkennen bezoekers dezelfde website wanneer ze tussen de pagina's navigeren.

## 4. Inhoud van de website

De startpagina bevat een korte introductie over AutoPassion en verwijst bezoekers naar de informatiepagina.

Op de informatiepagina bespreek ik zes verschillende autotypes:

- **Supercars:** exclusieve auto's met indrukwekkende prestaties, krachtige motoren en opvallende ontwerpen.
- **Sportwagens:** auto's die gericht zijn op sportief rijgedrag en rijplezier.
- **SUV's:** grotere auto's met een hogere zitpositie en veel ruimte.
- **Gezinswagens:** praktische auto's met aandacht voor comfort, ruimte en veiligheid.
- **Compacte stadswagens:** kleine auto's die handig zijn in drukke steden.
- **Elektrische auto's:** auto's die volledig of gedeeltelijk elektrisch rijden.

De informatiepagina helpt bezoekers om de verschillen tussen de autotypes te begrijpen.

## 5. Gekozen thema en ontwerp

Ik heb gekozen voor een sportieve en moderne uitstraling die past bij een autowebsite.

De belangrijkste kleuren zijn:

| Achtergrond | Grijs |
| Tekst | Wit |
| Blokken | Donkergrijs |
| Accentkleur | Donkerrood |
| Knoppen | Donkerrood met witte tekst |

De grijze achtergrond zorgt voor een rustige basis. De donkergrijze blokken en rode accenten geven de website een sportieve uitstraling.

De witte tekst zorgt voor contrast met de donkere onderdelen.

## 6. Eigen CSS-aanpassing

Ik heb een eigen CSS-klasse toegevoegd aan het blok met de link naar de informatiepagina.

De CSS-klasse heet:

`auto-cta`

Ik heb deze klasse toegevoegd via de blokinstellingen onder **Geavanceerd → Aanvullende CSS-klasse(n)**.

Daarna heb ik de CSS toegevoegd via **Weergave → Editor → Stijlen → Extra CSS**.

De gebruikte CSS:

```css
/* AutoPassion - donker en sportief */
.auto-cta {
    background-color: #292929;
    border-left: 6px solid #B8323C;
    border-radius: 10px;
    padding: 24px;
    margin: 25px 0;
    color: #FFFFFF;
}

/* Stijlvolle dieprode knop */
.auto-cta a {
    display: inline-block;
    background: linear-gradient(135deg, #A92732, #7D1721);
    color: #FFFFFF;
    padding: 14px 25px;
    border: 1px solid #C64A53;
    border-radius: 8px;
    font-weight: bold;
    text-decoration: none;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.25);
    transition: all 0.25s ease;
}

/* Hover-effect */
.auto-cta a:hover {
    background: #C4454F;
    color: #FFFFFF;
    transform: translateY(-2px);
    box-shadow: 0 6px 14px rgba(0, 0, 0, 0.3);
}
```

**Waarom heb ik deze CSS gekozen?**

De link naar de informatiepagina moest duidelijker zichtbaar zijn. Daarom heb ik gekozen voor een donkergrijs blok met een donkerrode knop.

De kleuren passen bij het sportieve thema van AutoPassion. De knop valt op zonder te fel af te steken tegen de grijze achtergrond.

De CSS verandert alleen het blok waaraan ik de klasse `auto-cta` heb toegevoegd. Andere tekstblokken behouden hun gewone opmaak.

## 7. Test van de CSS

Na het toevoegen van de CSS heb ik de startpagina opnieuw geopend.

Ik heb gecontroleerd of:

- Het blok een donkergrijze achtergrond kreeg.
- De link een donkerrode knop werd.
- De knop bij het bewegen van de muis een lichtere rode tint kreeg.
- Een ander tekstblok zonder de CSS-klasse zijn oorspronkelijke opmaak behield.

**Resultaat:** De CSS werkte zoals verwacht. De knop paste na de kleurwijziging beter bij de grijze achtergrond van de website.


## 8. Toegankelijkheid en toetsenbordtest

Ik heb de website ook getest met het toetsenbord.

Daarbij heb ik de volgende toetsen gebruikt:

- `Tab` om naar het volgende onderdeel te gaan.
- `Shift + Tab` om terug te gaan.
- `Enter` om een geselecteerde link te openen.

**Mijn testresultaat:** [Noteer of alle links bereikbaar waren, of de focus zichtbaar was en of de volgorde logisch was.]

## 9. Ontwerpkeuze na het testen

Een belangrijke ontwerpkeuze was het opvallender maken van de link naar de informatiepagina.

Eerst had ik een felrode knop gebruikt. Na het bekijken van het resultaat vond ik dat deze te sterk afstak tegen de grijze achtergrond.

Daarom heb ik de knop aangepast naar een donkerrode kleur met een subtiel hover-effect.

Na deze aanpassing paste de knop beter bij de rest van de website. Ik heb deze ontwerpkeuze behouden.

## 10. Problemen en oplossingen

Tijdens het maken van de website had ik nog geen navigatiebalk.

Ik heb dit opgelost door via de WordPress-editor een navigatieblok aan de header toe te voegen.

Daarna heb ik zelf CSS toegevoegd via de optie Extra CSS. Ik heb ook een CSS-klasse aan het juiste blok gekoppeld zodat de opmaak alleen op dat onderdeel wordt toegepast.

Toen ik de achtergrondkleur van de website veranderde, bleef de tekst zwart. Ik heb daarom ook de tekstkleur aangepast naar wit.

Ten slotte heb ik de rode knop donkerder gemaakt zodat deze beter bij de grijze achtergrond paste.

## 11. Besluit

Met dit labo heb ik mijn WordPress-website AutoPassion gebruiksvriendelijker gemaakt.

Ik heb een duidelijke bezoekersroute gemaakt tussen de startpagina en de informatiepagina. Ook heb ik een navigatiebalk toegevoegd en eigen CSS gebruikt om de belangrijkste link te laten opvallen.

De website geeft informatie over verschillende soorten auto's, van supercars tot compacte stadswagens.

Daarnaast heb ik de kleuren aangepast aan het autothema en de website voorbereid op tests voor verschillende schermbreedtes en toetsenbordgebruik.

Het doel is dat bezoekers snel informatie over verschillende autotypes kunnen vinden en gemakkelijk door de website kunnen navigeren.