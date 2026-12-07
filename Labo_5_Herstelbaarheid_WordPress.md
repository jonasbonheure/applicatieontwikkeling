# Labo 5 --- Bewijs dat je site herstelbaar is

**Naam:** Jonas\
**Project:** Applicatieontwikkeling --- WordPress met Docker Compose\
**Platform:** Windows met Docker Desktop en PowerShell\
**Datum:** 7 december 2026

------------------------------------------------------------------------

## 1. Doel van het labo

Het doel van dit labo is aantonen dat de WordPress-website niet alleen
een back-up heeft, maar ook daadwerkelijk hersteld kan worden in een
afzonderlijke omgeving.

De oorspronkelijke opdracht verwijst naar een LXC-omgeving. Mijn project
draait echter op Windows met Docker Desktop en Docker Compose. Daarom
heb ik de hersteltest uitgevoerd met een tweede, afzonderlijke Docker
Compose-omgeving. De oorspronkelijke website bleef daarbij behouden.

## 2. Oorspronkelijke omgeving

De oorspronkelijke website bestaat uit twee containers:

  ----------------------------------------------------------------------------------------
  Onderdeel               Container                              Toegang
  ----------------------- -------------------------------------- -------------------------
  WordPress               `applicatieontwikkeling-wordpress-1`   `http://localhost:8080`

  MariaDB                 `applicatieontwikkeling-db-1`          Alleen intern
                                                                 Docker-netwerk
  ----------------------------------------------------------------------------------------

De website gebruikt de WordPress-plugin `auto-catalogus`. In de
catalogus staat onder andere een BMW M3 Competition met een afbeelding.

De oorspronkelijke Compose-configuratie gebruikt de volumes
`applicatieontwikkeling_db_data` en `applicatieontwikkeling_wp_data`.

## 3. Back-up maken

Voor de back-up heb ik de oorspronkelijke WordPress-container tijdelijk
gestopt. Daarna heb ik de database en de WordPress-bestanden
afzonderlijk veiliggesteld. Vervolgens heb ik de oorspronkelijke
WordPress-container opnieuw gestart.

### 3.1 Database-export

De database werd geëxporteerd met `mariadb-dump`:

``` powershell
docker exec applicatieontwikkeling-db-1 sh -c 'exec mariadb-dump -u root -p"$MARIADB_ROOT_PASSWORD" --single-transaction --routines --triggers --events "$MARIADB_DATABASE"' > .\herstelset\database.sql
```

Het bestand `database.sql` is ongeveer 4,7 MB groot.

### 3.2 WordPress-bestanden archiveren

De inhoud van het WordPress-volume werd gearchiveerd met een tijdelijke
Alpine-container. Het volume werd alleen-lezen aangekoppeld:

``` powershell
docker run --rm `
  -v applicatieontwikkeling_wp_data:/source:ro `
  -v "${PWD}\herstelset:/backup" `
  alpine sh -c "cd /source && tar czf /backup/wordpress-files.tar.gz ."
```

Het bestand `wordpress-files.tar.gz` is ongeveer 38 MB groot.

### 3.3 Plugin afzonderlijk bewaren

Ook het pluginbestand werd afzonderlijk gekopieerd:

``` powershell
Copy-Item .\plugins\auto-catalogus\auto-catalogus.php .\herstelset\auto-catalogus.php
```

Zo kan de plugin ook afzonderlijk gecontroleerd en teruggezet worden.

## 4. Integriteit van de back-up controleren

Voor de drie back-upbestanden werden SHA256-controlesommen berekend. De
waarden werden opgeslagen in `SHA256SUMS.csv` en opnieuw gecontroleerd.

  --------------------------------------------------------------------------------------------------------
  Bestand                             SHA256
  ----------------------------------- --------------------------------------------------------------------
  `database.sql`                      `CF0D1B3948A85589723743D55C2A0719B3C22D7CA56309D09B22625EC1439B7E`

  `wordpress-files.tar.gz`            `FAAA7FBA0C5EAB6A33838174CEC9F23D47E8C56DE7A32DF1F34DF0A4C48B5BD2`

  `auto-catalogus.php`                `2BD27FC39BCE3351924741639A96DE950D444A44147315ED7BDDFA6D287D18B5`
  --------------------------------------------------------------------------------------------------------

Bij de hercontrole kwamen de hashes overeen. Dit geeft aan dat de
gecontroleerde bestanden sinds het berekenen van de oorspronkelijke
hashes niet gewijzigd zijn.

## 5. Afgeschermde back-upkopie

Naast de map `herstelset` in het project werd een kopie gemaakt in:

``` text
C:\WordPress-Backup
```

De bestanden in deze map werden opnieuw op SHA256 gecontroleerd. De
hashes kwamen overeen met de bestanden in de projectmap.

De toegangsrechten van de map werden beperkt met:

``` powershell
icacls C:\WordPress-Backup /inheritance:r /grant:r "$($env:USERDOMAIN)\$($env:USERNAME):(OI)(CI)F" "*S-1-5-18:(OI)(CI)F" "*S-1-5-32-544:(OI)(CI)F"
```

De controle met `icacls C:\WordPress-Backup` toonde alleen de huidige
gebruiker, SYSTEM en Administrators met toegang.

**Beperking:** deze kopie staat buiten de projectmap en buiten de
Docker-volumes, maar nog steeds op dezelfde Windows-computer. Ze
beschermt dus tegen bepaalde project- of Docker-problemen, maar niet
tegen verlies of defect van de volledige computer. Voor een kopie buiten
het toestel moet de back-up ook naar een externe schijf of externe
opslag worden gekopieerd.

## 6. Afzonderlijke herstelomgeving opbouwen

Voor de hersteltest werd een tweede Compose-bestand gemaakt:
`docker-compose-herstel.yaml`. Ook werd `.env` gekopieerd naar
`.env.herstel`. De omgevingen gebruiken afzonderlijke Docker-volumes en
containers.

De herstelomgeving werd gestart met een eigen Compose-projectnaam:

``` powershell
docker compose -p herstel -f docker-compose-herstel.yaml --env-file .env.herstel up -d db
```

De herstelomgeving gebruikt: - databasecontainer: `herstel-db-1`; -
WordPress-container: `herstel-wordpress-1`; - databasevolume:
`herstel_herstel_db_data`; - WordPress-volume:
`herstel_herstel_wp_data`; - websitepoort: `8081`.

De oorspronkelijke website bleef op poort `8080` draaien.

## 7. Database en WordPress-bestanden terugzetten

### 7.1 Database herstellen

De SQL-back-up werd in de nieuwe database geïmporteerd. Omdat PowerShell
de invoeromleiding `<` niet op dezelfde manier ondersteunt als sommige
andere shells, werd de inhoud via een pipe doorgestuurd:

``` powershell
Get-Content .\herstelset\database.sql -Raw | docker exec -i herstel-db-1 sh -c 'mariadb -u root -p"$MARIADB_ROOT_PASSWORD" "$MARIADB_DATABASE"'
```

Daarna werden de tabellen gecontroleerd:

``` powershell
docker exec herstel-db-1 sh -c 'mariadb -u root -p"$MARIADB_ROOT_PASSWORD" "$MARIADB_DATABASE" -e "SHOW TABLES;"'
```

De controle toonde onder andere `wp_posts`, `wp_users`, `wp_options`,
`wp_postmeta` en de overige WordPress-tabellen.

### 7.2 WordPress-bestanden herstellen

Het nieuwe WordPress-volume werd aangemaakt:

``` powershell
docker volume create herstel_herstel_wp_data
```

Daarna werd het archief in het nieuwe volume uitgepakt:

``` powershell
docker run --rm `
  -v herstel_herstel_wp_data:/target `
  -v "${PWD}\herstelset:/backup:ro" `
  alpine sh -c "cd /target && tar xzf /backup/wordpress-files.tar.gz"
```

### 7.3 URL van de herstelwebsite aanpassen

De oorspronkelijke database bevatte de URL `http://localhost:8080`. Voor
de herstelomgeving moesten de waarden `siteurl` en `home` naar
`http://localhost:8081` verwijzen.

Dit werd uitsluitend in de hersteldatabase aangepast. De controle gaf
als resultaat:

``` text
home     http://localhost:8081
siteurl  http://localhost:8081
```

### 7.4 Permalinkinstelling corrigeren

Bij het testen van een catalogusitem bleek de herstelde
WordPress-installatie de permalinkstructuur `/%autos%/` te gebruiken.
Die instelling veroorzaakte een fout bij het openen van de URL.

De permalinkstructuur werd daarom in de hersteldatabase aangepast naar:

``` text
/%postname%/
```

Daarna werden de permalinkinstellingen opnieuw opgeslagen via
**WordPress-dashboard → Instellingen → Permalinks**. Vervolgens werkten
de pagina's en de cataloguslinks in de herstelomgeving.

## 8. Herstelwebsite starten en controleren

De WordPress-container van de herstelomgeving werd gestart met:

``` powershell
docker compose -p herstel -f docker-compose-herstel.yaml --env-file .env.herstel up -d wordpress
```

De status werd gecontroleerd met:

``` powershell
docker compose -p herstel -f docker-compose-herstel.yaml --env-file .env.herstel ps
```

Beide containers stonden op `Up`.

De herstelwebsite werd geopend via:

``` text
http://localhost:8081
```

De volgende onderdelen werden gecontroleerd: - de WordPress-website
opent; - aanmelden via `http://localhost:8081/wp-login.php` werkt; - de
catalogus is aanwezig; - de BMW M3 Competition is zichtbaar; - de
BMW-afbeelding wordt correct weergegeven; - de cataloguslinks werken na
het corrigeren van de permalinkinstelling.

Ook de oorspronkelijke website op `http://localhost:8080` bleef werken.

## 9. Onafhankelijkheid van de omgevingen testen

Om aan te tonen dat de herstelomgeving een eigen database gebruikt, werd
in de herstelomgeving een testbericht gepubliceerd met de titel:

``` text
HERSTELTEST - alleen herstelkopie
```

Het bericht was zichtbaar in **Berichten** in het WordPress-dashboard
van `http://localhost:8081`.

Daarna werd de berichtenlijst van de oorspronkelijke website op
`http://localhost:8080` gecontroleerd. Het testbericht stond daar niet
tussen.

De BMW M3 Competition staat in het afzonderlijke inhoudstype **Auto's**
van de plugin; het testbericht staat onder **Berichten**.

**Resultaat:** de wijziging in de herstelomgeving had geen invloed op de
oorspronkelijke website. Dit bevestigt dat de herstelomgeving
afzonderlijke databaseopslag gebruikt.

## 10. Beveiligingscontrole van de database

Met het volgende commando werden de actieve containers en hun
gepubliceerde poorten gecontroleerd:

``` powershell
docker ps
```

De relevante uitvoer was:

``` text
herstel-wordpress-1       0.0.0.0:8081->80/tcp
herstel-db-1              3306/tcp
applicatieontwikkeling-wordpress-1  0.0.0.0:8080->80/tcp
applicatieontwikkeling-db-1         3306/tcp
```

De WordPress-websites zijn bereikbaar via de hostpoorten 8080 en 8081.
Voor de MariaDB-containers wordt alleen `3306/tcp` vermeld. Er is geen
hostpoortmapping zoals `0.0.0.0:3306->3306/tcp`.

De databases zijn dus niet rechtstreeks via een gepubliceerde poort op
de Windows-host bereikbaar. WordPress kan de databases wel via het
interne Docker-netwerk bereiken.

## 11. Resultaten

  Test                                                 Resultaat
  ---------------------------------------------------- -----------------------
  Database-export aangemaakt                           Geslaagd
  WordPress-bestanden gearchiveerd                     Geslaagd
  Pluginbestand afzonderlijk bewaard                   Geslaagd
  SHA256-controles uitgevoerd                          Hashes kwamen overeen
  Afgeschermde lokale kopie aangemaakt                 Geslaagd
  Database in nieuwe omgeving geïmporteerd             Geslaagd
  WordPress-bestanden in nieuw volume hersteld         Geslaagd
  Herstelwebsite op poort 8081 gestart                 Geslaagd
  Catalogus en BMW-afbeelding gecontroleerd            Geslaagd
  Oorspronkelijke website op poort 8080 bleef werken   Geslaagd
  Testbericht alleen in herstelomgeving aangemaakt     Geslaagd
  MariaDB-poorten niet naar de host gepubliceerd       Geslaagd

## 12. Conclusie

De WordPress-website kon worden hersteld vanuit de gemaakte
database-export en de back-up van de WordPress-bestanden. De
herstelomgeving draait afzonderlijk van de oorspronkelijke omgeving op
poort `8081`, terwijl de oorspronkelijke website op poort `8080` bleef
werken.

De aanwezigheid van de catalogus en de BMW-afbeelding werd
gecontroleerd. Ook werd een testbericht uitsluitend in de
herstelomgeving gepubliceerd. Het bericht verscheen niet in de
oorspronkelijke omgeving. Daarmee is aangetoond dat de herstelomgeving
onafhankelijk werkt.

De databasecontainers publiceren hun MariaDB-poort niet naar de
Windows-host. Dat beperkt de rechtstreekse bereikbaarheid van de
databases.

**Aandachtspunt:** de extra back-upkopie staat op dezelfde computer.
Voor bescherming tegen verlies of defect van het volledige toestel moet
nog een kopie naar externe opslag worden gemaakt. De test werd
uitgevoerd met Docker Desktop op Windows en niet met LXC.

------------------------------------------------------------------------

## Bijlage: belangrijke bestanden

  -------------------------------------------------------------------------
  Bestand/map                           Doel
  ------------------------------------- -----------------------------------
  `herstelset\database.sql`             Database-export

  `herstelset\wordpress-files.tar.gz`   Archief van WordPress-bestanden

  `herstelset\auto-catalogus.php`       Afzonderlijke kopie van de
                                        catalogusplugin

  `herstelset\SHA256SUMS.csv`           SHA256-controlesommen

  `docker-compose-herstel.yaml`         Compose-configuratie van de
                                        herstelomgeving

  `.env.herstel`                        Omgevingsvariabelen voor de
                                        herstelomgeving

  `C:\WordPress-Backup`                 Afgeschermde lokale back-upkopie
  -------------------------------------------------------------------------

**Opmerking:** voeg geen wachtwoorden, databasewachtwoorden of andere
geheimen uit `.env` of `.env.herstel` toe aan het verslag.