# Labo 4 – Zoeken, filteren, reacties en gebruikersrollen

## 1. Inleiding

Voor labo 4 werd de bestaande WordPress-website **AutoPassion** uitgebreid.

De opdracht bestond uit vier onderdelen:

- Een zoekfunctie toevoegen waarmee bezoekers auto's kunnen zoeken.
- Auto's filteren op categorie.
- Bezoekers reacties laten plaatsen en deze reacties modereren.
- Verschillende gebruikersrollen aanmaken en hun rechten testen.

De website draait lokaal via Docker.

- Website: `http://localhost:8080`
- WordPress-dashboard: `http://localhost:8080/wp-admin`

Voor de aanpassingen werd verder gewerkt met de bestaande plugin `auto-catalogus`.

## 2. Zoekfunctie toevoegen

### 2.1 PHP-code

In het bestand `plugins/auto-catalogus/auto-catalogus.php` werd een zoekformulier toegevoegd.

De functie `autopassion_zoekformulier()` maakt het HTML-formulier aan:

```php
function autopassion_zoekformulier() {
    ob_start();
    ?>
    <form role="search" method="get"
          action="<?php echo esc_url(home_url('/')); ?>"
          class="autopassion-search">
        <input type="search"
               name="s"
               placeholder="Zoek een merk of model..."
               required>
        <input type="hidden" name="post_type" value="auto">
        <button type="submit">Zoeken</button>
    </form>
    <?php
    return ob_get_clean();
}
add_shortcode('auto_zoekformulier', 'autopassion_zoekformulier');
```

**Uitleg:**

- `method="get"` verstuurt de zoekterm via de URL.
- `name="s"` gebruikt de standaard zoekfunctie van WordPress.
- `post_type=auto` beperkt de zoekopdracht tot auto's.
- `required` verplicht de bezoeker een zoekterm in te vullen.
- De shortcode maakt het mogelijk om het formulier in een WordPress-template te plaatsen.

### 2.2 Shortcode in WordPress

In de Site Editor werd de template **Auto Archive** geopend.

Boven de catalogus werd een Shortcode-blok geplaatst met:

```text
[auto_zoekformulier]
```

Hierdoor verschijnt het zoekformulier boven de auto's.

### 2.3 CSS-opmaak

De zoekbalk werd aangepast aan de huisstijl van AutoPassion.

De gebruikte stijl bestaat uit:

- Een donkergrijs invoerveld.
- Witte tekst.
- Een rode zoekknop.
- Afgeronde hoeken.
- Een aangepaste weergave voor kleinere schermen.

De CSS werd toegevoegd in de plugin via een `wp_head`-actie.

## 3. Auto's filteren op categorie

### 3.1 Taxonomie

Voor het filteren werd de bestaande taxonomie `autoklasse` gebruikt.

De categorieën zijn:

- Sportwagen
- Supercar

Elke auto kan aan een passende categorie gekoppeld worden.

### 3.2 Categorieknoppen

In de template **Auto Archive** werden drie knoppen toegevoegd:

- Alle auto's
- Sportwagen
- Supercar

De knoppen verwijzen naar de volgende URL's:

| Knop | URL |
|---|---|
| Alle auto's | `/autos/` |
| Sportwagen | `/autoklasse/sportwagen/` |
| Supercar | `/autoklasse/supercar/` |

### 3.3 Categorie-template

WordPress gebruikt voor de categoriepagina's de template **Autoklasse Archive**.

In deze template werd ook een knop **Alle auto's** toegevoegd. Hiermee kan de bezoeker terugkeren naar het volledige auto-overzicht.

De zoekbalk en categorieknoppen geven bezoekers twee manieren om auto's terug te vinden.

## 4. Detailpagina's van auto's

De bestaande template **Single Item: Auto** werd verder gebruikt.

Deze template bevat:

- De titel van de auto.
- De uitgelichte afbeelding.
- De beschrijving.
- De categorie.
- De technische gegevens.
- De reacties.
- Het reactieformulier.

De technische gegevens worden weergegeven via de bestaande shortcode in de plugin.

## 5. Reacties inschakelen

### 5.1 Plugin aanpassen

Om reacties mogelijk te maken voor auto's, werd `comments` toegevoegd aan de ondersteuning van het aangepaste berichttype.

In `auto-catalogus.php`:

```php
'supports' => ['title', 'editor', 'thumbnail', 'comments'],
```

### 5.2 Reacties openen per auto

Bij het bewerken van een auto werd de instelling voor Discussie gecontroleerd.

Bij de Porsche 911 GT3 RS stond deze aanvankelijk op gesloten. Dit werd gewijzigd naar **Open**.

Zo kunnen bezoekers op de detailpagina van die auto reageren.

## 6. Reacties modereren

### 6.1 Handmatige goedkeuring instellen

In WordPress werd deze instelling geopend:

**Instellingen → Discussie**

Daar werd de optie **Reacties moeten handmatig worden goedgekeurd** ingeschakeld.

Nieuwe reacties verschijnen hierdoor eerst met de status **In afwachting**. Ze worden pas openbaar nadat een bevoegde gebruiker ze goedkeurt.

### 6.2 Reactieblokken toevoegen

In de template **Single Item: Auto** werden twee blokken geplaatst:

- **Comments:** toont bestaande reacties.
- **Comments Form:** toont het formulier om een reactie te plaatsen.

### 6.3 Reactie testen

In een incognitovenster werd de Porsche-detailpagina geopend.

Er werd een fictieve reactie geplaatst:

**Naam:** AutoFan

**E-mailadres:** autofan@example.com

**Reactie:**

> De Porsche 911 GT3 RS is een indrukwekkende sportwagen. Vooral het vermogen en het geluid van de atmosferische motor spreken me aan!

De reactie verscheen eerst als **In afwachting** in het WordPress-dashboard.

Daarna werd ze goedgekeurd via het menu **Reacties**. Na goedkeuring was de reactie zichtbaar op de website.

## 7. Gebruikersrollen aanmaken

Voor het testen van de gebruikersrechten werden twee accounts aangemaakt via:

**Dashboard → Gebruikers → Nieuwe gebruiker**

### 7.1 Editor

De eerste gebruiker kreeg de volgende gegevens:

- Gebruikersnaam: `editor`
- Rol: Editor

Een Editor kan inhoud beheren en reacties modereren.

**Test:**

1. Inloggen met AutoPassionEditor.
2. Het dashboard openen.
3. Het menu Reacties openen.
4. Een wachtende reactie goedkeuren.

**Resultaat:** de Editor kon het menu Reacties openen en een reactie goedkeuren.

### 7.2 Abonnee (Subscriber)

De tweede gebruiker kreeg de volgende gegevens:

- Gebruikersnaam: `subscriber`
- Rol: Abonnee (Subscriber)

Een Abonnee heeft beperkte rechten. Deze gebruiker kan inloggen en zijn profiel bekijken, maar kan geen reacties beheren.

**Test:**

1. Inloggen met AutoPassionBezoeker.
2. Het dashboard openen.
3. De beschikbare menu's controleren.

**Resultaat:** alleen het menu Profiel was zichtbaar. Het menu Reacties was niet beschikbaar.

### 7.3 Abonnee laat zelf een reactie achter

Daarna werd gecontroleerd of de Abonnee zelf een reactie kon plaatsen.

1. Inloggen met AutoPassionBezoeker.
2. De publieke website openen.
3. Een auto-detailpagina bezoeken.
4. Via het reactieformulier een reactie plaatsen.

Omdat de gebruiker ingelogd was, hoefde hij geen naam en e-mailadres opnieuw in te vullen.

**Resultaat:** de reactie kon geplaatst worden en verscheen in het dashboard met de status **In afwachting**.

Vervolgens werd opnieuw ingelogd als Editor. De Editor kon de reactie goedkeuren.