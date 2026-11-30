# Wijzigingen

Alle belangrijke wijzigingen in IJC_UI2, per versie.
Het versienummer is `<version>` in `pom.xml`.
De opzet volgt [Keep a Changelog](https://keepachangelog.com/nl/).

## [Nog niet uitgebracht]

### Toegevoegd

### Gewijzigd

### Opgelost

## [2.0.2.6] - 2026-11-30

### Toegevoegd

- Auto-indeling balanceert wedstrijdgroepen met een oneven spelersaantal wanneer de ronde een oneven aantal series heeft. De richting (degraderen of promoveren) is instelbaar.

### Gewijzigd

- Afhankelijkheden bijgewerkt naar nieuwere stabiele versies: Groovy (4.0.33 → 6.0.1), Gson (2.14.0 → 2.15.0), Weka (3.8.6 → 3.8.7), POI & POI-OOXML (5.5.1 → 6.0.0), ObjectDB (2.9.5 → 2.9.6_02), FlatLaf (3.7.2 → 3.8), JUnit Jupiter (5.14.4 → 6.1.3), en commons-lang3 (3.20.0 → 3.22.0).

### Opgelost

- De hoogste wedstrijdgroep eindigt niet langer met één speler wanneer een aangrenzende lagere groep beschikbaar is.

## [2.0.2.5] - 2026-10-14

### Gewijzigd

- Afhankelijkheden bijgewerkt naar nieuwere stabiele versies: Groovy (4.0.24 → 4.0.33), Gson (2.11.0 → 2.14.0), POI & POI-OOXML (5.4.1 → 5.5.1), ObjectDB (2.9.0 → 2.9.5), org.json (20240303 → 20260814, inclusief CVE-2026-59171 fix), JUnit Jupiter (5.11.3 → 5.14.4), commons-lang3 (3.16.0 → 3.20.0), en log4j-api (2.24.3 → 2.26.1).

## [2.0.2.4] - 2026-10-09

### Toegevoegd
- *Exporteer systeem...* in het Bestand-menu: maakt een ZIP-bestand met de volledige systeemstaat (status.json, configuratie.json, keystore.ks, en alle rondemappen). De standaardbestandsnaam bevat datum en tijd, zodat meerdere exports onderscheidbaar zijn.
- *Importeer systeem...* in het Bestand-menu: importeert een eerder geëxporteerd ZIP-bestand, controleert de versiecompatibiliteit, en vraagt bevestiging voordat alle huidige gegevens worden vervangen. Na een succesvolle import wordt het systeem herladen met de nieuwe gegevens.
- 13 JUnit-tests voor export en import: testen van ZIP-inhoud, versiecompatibiliteit, onvolledige data, en ongeldige bestanden.

## [2.0.2.3] - 2026-10-09

### Toegevoegd
- Help-menu met drie onderdelen: *Over IJC_UI* toont een dialoog met versie- en auteursinformatie, *Gebruiksaanwijzing* opent de GitHub-repository in de browser, en *Contact* opent de GitHub Issues-pagina.
- *Controleer op updates...* in het Help-menu: haalt het nieuwste versienummer op via de GitHub Releases API en vergelijkt het met de lokale versie. Bij een beschikbare update wordt gevraagd of de downloadpagina geopend moet worden. Het controleren gebeurt op de achtergrond met een voortgangsbalk, en alleen op verzoek van de gebruiker (geen achtergrondverkeer).
- `.github/SECURITY.md` met het beveiligingsbeleid: meldingsprocedure voor kwetsbaarheden, ondersteunde versies, en beveiligingsaspecten van de applicatie (lokale opslag van spelersgegevens, versleutelde wachtwoorden, geen telemetrie).

### Gewijzigd

### Opgelost

## [2.0.2.2] - 2026-10-09

### Gewijzigd
- Code-opschoning: alle 37 `ActionListener`-anonyme klassen in `Hoofdscherm` zijn omgezet naar lambda-expressies (±164 regels korter). Functionaliteit ongewijzig (72 tests slagen). Ongebruikte imports `ActionListener` en `ActionEvent` verwijderd; popup-menu-lambdas gebruiken `evt` om shadowing van de omliggende `MouseEvent e` te vermijden.
- Klassen-Javadoc van `Hoofdscherm` bijgewerkt: van een verouderde Engelse omschrijving naar een Nederlandse beschrijving van de BorderLayout-structuur.
- `AGENTS.md` toegevoegd met Maven-build- en testcommando's, inclusief de IntelliJ-bundelde Maven 3.9.16.
- De kopregels boven de tabellen in het hoofdscherm zijn nu vetgedrukt, gecentreerd en iets groter (13pt), zodat ze beter opvallen. De tekst boven het speelschema luidt nu "Indeling van wedstrijden in de" in plaats van "Wedstrijden in de".

### Toegevoegd
- Waarschuwingsmelding in het popupmenu van de spelers-tabel: *Speler naar hogere groep* en *Speler naar lagere groep* tonen een mededeling als de speler al in de laagste respectievelijk hoogste groep zit, in plaats van stilletjes niets te doen.

### Opgelost
- De # kolom in de wedstrijdgroep-tabel was te smal voor nummers groter dan 9; de breedte is nu gelijk aan de ID kolom in het speelschema.
- De "ZW Balans" tekst in de panelen heeft de oorspronkelijke stijl (niet vetgedrukt of vergroot), zodat deze niet verward wordt met de kopregels.

## [2.0.2.1] - 2026-10-09

### Gewijzigd
- Code-opschoning: ongebruikte methode `fixedComponentSize` in `Hoofdscherm` verwijderd (relic uit de responsive-layoutaanpassing). `Utils.fixedComponentSize` blijft gebruikt door andere schermen.

### Toegevoegd

### Opgelost

## [2.0.2.0] - 2026-10-09

### Toegevoegd
- Bevestiging gevraagd bij acties die niet ongedaan gemaakt kunnen worden: *Volgende ronde*, *Reset punten*, *Reset KEI punten*, *Wis Zwart/Wit voorkeur*, *Doorschuiven* en *Terugschuiven* van een speler, *Wis alles* in het speelschema en het verwijderen van een API-koppeling. "Nee" is steeds de standaardknop.
- *Volgende ronde* meldt nu wat er moet gebeuren als de uitslagen nog niet verwerkt zijn, in plaats van niets te doen.

### Gewijzigd
- Modern uiterlijk met [FlatLaf](https://www.formdev.com/flatlaf/) 3.7.2, inclusief betere weergave op schermen met vergroting.
- Rustiger tabellen: lichtere streepkleur, en de kolommen *Punten*, *Afk* en *Uitslag* zijn breed genoeg voor hun inhoud.
- Het hoofdscherm schaalt mee met het venster, ook gemaximaliseerd. De drie kolommen worden even breed, de tabellen tonen meer rijen, en alleen de naamkolommen groeien mee (tot een maximum, zodat namen dicht bij hun rating en punten blijven). Het venster kan niet kleiner worden dan 1150×670, zodat alles leesbaar blijft.
- De kopregels boven de tabellen kunnen niet meer per ongeluk bewerkt worden of de focus krijgen.
- *Test request* in het menu *Overig* is alleen zichtbaar als het logniveau op FINE of gedetailleerder staat (Instellingen → Debug). *!!! Admin - Delete users API* is verwijderd; die functie deed niets.
- Foutmeldingen tonen een begrijpelijke tekst met een foutpictogram; de technische details staan in `IJC_UI.log` in plaats van een Java-stacktrace in beeld.
- *Bewerk speler*: de dialoog past zijn grootte aan de inhoud aan, heeft de titel "Nieuwe speler" bij het toevoegen, en de knop heet *Annuleren*. Enter bevestigt.

### Opgelost
- Het programma crashte bij het opstarten (zonder melding) als de configuratie precies zoveel groepsnamen had als groepen en de status minder groepen had: er werd één groep te veel aangemaakt.
- *Bewerk speler*: een letter in een getalveld (rating, punten, witvoorkeur, KEI, KNSB) liet het programma vastlopen. Nu verschijnt een melding en blijft de dialoog open.
- *Bewerk speler*: wijzigingen in *Tegenstanders historie* en *Afwezigheidspunt* werden niet opgeslagen.
- Uitslagen invoeren: een ongeldige toets (letter, of 3 t/m 6) kon het programma laten vastlopen of wiste stilletjes de uitslag. Alleen 0, 1, 2 en 7, 8, 9 worden nog geaccepteerd, ook in de uitslagkolom van de wedstrijdtabel.
- Tabbladen: titel en tooltip hoorden niet altijd bij de groep die op het tabblad getoond wordt.
- Foutmeldingen toonden het pictogram van een mededeling in plaats van een fout.
- Java 24 en nieuwer gaven bij het starten de waarschuwing *"A restricted method in java.lang.System has been called"*, omdat FlatLaf een native bibliotheek laadt. De jar (`Enable-Native-Access` in het manifest) en de installer (`--enable-native-access=ALL-UNNAMED`) staan dit nu expliciet toe.

## [2.0.1.9] - 2026-10-09

### Toegevoegd
- **Windows-installer** `IJC_UI2-setup-<versie>.exe`, met Java ingebouwd: Java hoeft niet meer apart geïnstalleerd te worden.
  - Installeert zonder beheerdersrechten, met een Nederlandstalige wizard en snelkoppelingen in het Startmenu en (optioneel) op het bureaublad.
  - Gegevens komen in `Documenten\IJC_UI2` en blijven bewaard bij een update of verwijdering. Aangepaste sjablonen worden niet overschreven.
  - Bouwen met `mvn -Prelease,installer package`.
  - Elke release bevat de installer ook onder de vaste naam `IJC_UI2-setup.exe`, zodat [deze downloadlink](https://github.com/oxygenius/IJC_UI2/releases/latest/download/IJC_UI2-setup.exe) altijd de nieuwste versie geeft.
  - De installer van 2.0.1.8 is achteraf (ongetekend) aan die release toegevoegd.
- Releases worden automatisch gebouwd en gepubliceerd door GitHub Actions bij het pushen van een tag `v<versie>`.
- Privacyverklaring in de README: welke menuopdrachten gegevens via internet versturen.
- `LICENSE` met de volledige tekst van de GPL v3.

### Gewijzigd
- De installer en `IJC_UI2.exe` zijn niet ondertekend; de README legt uit hoe je de SmartScreen-waarschuwing van Windows wegklikt.

### Opgelost
- Build: `mvn clean` faalde na het bouwen van de installer, omdat `jpackage` alleen-lezen bestanden maakt. Dat kenmerk wordt nu direct na `jpackage` verwijderd.

## [2.0.1.8] - 2026-10-08

### Toegevoegd
- De release-build controleert dat de zip en de jar geen club- of spelersgegevens bevatten (`configuratie.json`, `status.json`, keystore, spelersdatabase, rondemappen). Anders wordt de release afgebroken.
- `CHANGELOG.md` zit nu in de release-zip.
- `Template.xlsx` (sjabloon voor de Excel-export) gaat mee in de release-zip als het in de projectmap staat.
- De release-build ruimt jars en zips van eerdere versies op in `Release/`. Lokale gegevens zoals `configuratie.json`, `status.json` en `keystore.ks` blijven staan.
- Test `VersieTest`: controleert dat de changelog een sectie heeft voor de huidige versie.
- Test `FixturesAnoniemTest`: controleert dat alle testfixtures geanonimiseerd zijn.

### Gewijzigd
- Het versienummer staat nog maar op één plek: `<version>` in `pom.xml`. Het programma leest het via `version.properties` (klasse `Versie`). `appVersion` in `Hoofdscherm.java` hoeft niet meer met de hand te worden bijgewerkt.
- De map `Release/` staat niet meer in git: `release-info.txt`, `IJC_UI.cmd` en `Leeg.docx` daarin worden bij elke release-build opnieuw gemaakt.
- README herschreven, met installatie, gebruik op de clubavond, problemen melden en ontwikkeling.
- Changelog vertaald naar het Nederlands.
- Releases worden gepubliceerd bij [GitHub Releases](https://github.com/oxygenius/IJC_UI2/releases). De zips staan niet meer in de repository.

## [2.0.1.7] - 2026-10-08

### Toegevoegd
- Tabblad **Debug** in het instellingenscherm om het logniveau te kiezen, van OFF via SEVERE, WARNING, INFO, CONFIG, FINE, FINER en FINEST tot ALL.
  - Het niveau wordt in `configuratie.json` bewaard als `debugLevel`, met INFO als standaard.
  - Het werkt direct na OK en wordt opnieuw toegepast bij het laden van de instellingen.
- JUnit-testset `GroepenIndelerTest` voor de standaardindeler: volledig trio, half trio, kleine groepen, 5 spelers over twee series, de doorschuifregels (derde doorschuiver, afwezige spelers) en het volledige speelschema.

### Gewijzigd
- Logniveaus in de hele applicatie herzien:
  - INFO alleen voor betekenisvolle gebeurtenissen.
  - CONFIG voor het laden en opslaan van de instellingen.
  - WARNING voor fouten, met stacktrace.
  - FINE en FINER voor details van de indeling.
  - FINEST voor matrices, UI-gebeurtenissen en API-antwoorden.
  - Zware debuguitvoer (bijvoorbeeld matrixdumps) wordt alleen opgebouwd als dat niveau aan staat.
- Alle uitvoer van `System.out.println` en `printStackTrace()` gaat nu via de logger en komt dus in `IJC_UI.log`.
- Tokens en de inhoud van API-berichten worden alleen op FINEST gelogd.
- De release-zip bevat geen `configuratie.json` en `status.json` meer, omdat daarin clubgegevens staan.

### Opgelost
- **Half trio** (oneven aantal spelers bij een oneven aantal series): de derde speler van het trio werd overgeslagen en de eerste speler werd twee keer ingedeeld. Nu speelt iedere speler precies één keer.
- Kleine groepen: de grenzen voor het minimale en maximale ratingverschil konden groter zijn dan de groep, waardoor er geen serie werd ingepland. Ze worden nu begrensd op de groepsgrootte.
- Markering in het speelschema: de controle op oneven groepen gebruikte het aantal tabelrijen in plaats van de groepsgrootte. Groepen met te weinig spelers voor het aantal series worden nu volledig gemarkeerd.
- Verminkte tekens in "één" in commentaar en logmeldingen van de indeler.

## [2.0.1.6] - 2026-10-07

### Toegevoegd
- JUnit 5-testset `GroepenIndelerFuzzyTest` voor de fuzzy indeler:
  - Golden tests spelen drie echte rondes na (P1R4–P1R6) en controleren dat de indeling overeenkomt met wat er echt gespeeld is.
  - Regeltests controleren dat iedere speler één keer en nooit tegen zichzelf is ingedeeld, dat de invoer ongewijzigd blijft, even en oneven groepsgroottes, 5 spelers zonder `fuzzyOneven`, geen herhaling tegen de vorige tegenstander, en de wit/zwart-voorkeur.
- Geanonimiseerde testgegevens, plus `src/test/tools/anonymize_status.py` om nieuwe te maken. Het script vervangt namen, KNSB-nummers en UUID's maar behoudt de initialen, omdat de indeler die nodig heeft.
- Build: `junit-jupiter` 5.11.3 en `maven-surefire-plugin` 3.5.2 toegevoegd.

## [2.0.1.5] - 2026-10-07

### Opgelost
- Fuzzy indeler: een voorwaarde voor de weging van doorschuivers kon nooit waar zijn. Een speler uit de groep zelf tegen een doorgeschoven speler kreeg daardoor nooit die weging, en de wegingsmatrix was niet symmetrisch.
- Fuzzy indeler: de logregel "ZW balans" werd alleen geschreven als de series van 5 spelers niet werden samengevoegd.

### Toegevoegd
- Startbestand `Release/IJC_UI.cmd`.

## [2.0.1.4] - 2026-10-07

### Gewijzigd
- Verouderde API-aanroepen verwijderd, zoals `new Integer(...)`, `new Double(...)`, `getMenuShortcutKeyMask()` en `Date.getMonth()`, en Java 17-constructies toegepast.
- De standexport heeft een expliciete optie "omgekeerd". De groepen staan met de hoogste bovenaan, en doorschuivers komen altijd uit de juiste lagere groep.

### Bekende problemen
- `Release/run.cmd` werd verkeerd aangemaakt. In 2.0.1.5 is het vervangen door `IJC_UI.cmd`.

## [2.0.1.3] - 2026-10-07

### Toegevoegd
- Logging naar bestand: `IJC_UI.log` (UTF-8, wordt bij 5 MB vervangen, elke regel met tijdstip, niveau en klasse), ingesteld via `LoggingConfig` en `logging.properties`.
- Maven-releaseprofiel: `mvn -Prelease package` bouwt een zelfstandige jar, `release-info.txt`, een startbestand en een distributie-zip in `Release/`.

### Gewijzigd
- Vereist **Java 17** (was Java 8).
- `pom.xml` is volledig: de afhankelijkheden zitten in de jar en zijn bijgewerkt (Groovy 4.0.24, Gson 2.11.0, JFreeChart 1.5.6, org.json 20240303).

### Opgelost
- Sorteren werkt weer (het stond uit sinds 2.0.1.2):
  - spelers op punten, met rating als tiebreak en extra weging voor KNSB-leden in de laagste groep;
  - groepen op niveau.
- Uitslagen worden per groep verwerkt, van laag naar hoog niveau. De tabbladen in het hoofdscherm tonen de groepen van hoog naar laag niveau.
- Standexport: doorschuivers werden uit de verkeerde aangrenzende groep gehaald.
- Standexport: controle op null toegevoegd aan de "kampioen"-regel voor één doorschuiver.

## [2.0.1.2] - 2026-08-27

### Verwijderd
- Sorteren tijdelijk helemaal uitgezet om een terugkerende sorteerfout te omzeilen. Daardoor:
  - Klikken op de kolom rating of punten sorteert niet meer.
  - Spelers en groepen blijven in de opgeslagen volgorde staan.

### Gewijzigd
- Kleine opschoning van de code voor de Plone 5.2-API, zonder verandering in gedrag.

## [2.0.1.0] - 2025-06-06

### Gewijzigd
- Apache POI bijgewerkt van 5.2.5 naar 5.4.1 (beveiligingsupdates).
- Groepen worden standaard gesorteerd op punten, aflopend. De standexport, de uitslagverwerking en het laden van de status gebruiken altijd deze volgorde, welke sortering er op het scherm ook is gekozen.
- Bij de volgende ronde wordt de ronde niet meer in de spelershistorie-database geïmporteerd.

### Opgelost
- Sorteerroutine: de sorteerrichting op punten was verkeerd, en een andere sortering op het scherm veranderde ook de volgorde in de geëxporteerde stand.
- Standexport: de groepen worden opnieuw gesorteerd voordat de doorschuivers worden bepaald.
- Een statusbestand zonder wedstrijdgroepen laden geeft geen crash meer.
- De velden voor de wit/zwart-balans geven geen NullPointerException meer als een wedstrijdgroep ontbreekt.
- In automatische modus wordt bij sorteren op punten opnieuw ingedeeld en het scherm ververst.

## [2.0.0.3] - 2024-09-10

### Toegevoegd
- Maven-build (`pom.xml`).
- `LesTekstDialoog`: de lestekst aanpassen voordat die via de externe API wordt gepubliceerd. Met Annuleren wordt de export overgeslagen.
- De doorschuiverstekst onder de standexport wordt afgebroken op 80 tekens.

### Gewijzigd
- De Plone 5.2-API werkt echt. Inloggen, de clubavondpagina aanmaken en publiceren, en gebruikers opvragen en verwijderen versturen nu echte HTTP-verzoeken. De lestekst komt uit het API-sjabloon.
- De standexport begint met de hoogste groep.
- Nieuwe doorschuifroutine:
  - De groepen worden op niveau doorlopen.
  - Er schuift één speler minder door als de laatste kandidaat afwezig is.
  - Eén speler schuift alleen door als die niet meer in te halen is (meer dan 4 punten voor op nummer 2), tenzij "laatste ronde doorschuiven altijd" aan staat.
  - De laatste doorschuiver gaat alleen door als de ontvangende groep daardoor even wordt.
- Klikken op de kolom rating of punten wisselt tussen oplopend en aflopend. In automatische modus wordt dan opnieuw ingedeeld.

### Opgelost
- Sorteren op punten sorteerde in werkelijkheid op rating.
- Groepen worden nu gesorteerd na het laden van een statusbestand.
- Exporteren via de API gaat niet meer door als het inloggen geen token opleverde.

## [2.0.0.2] - 2024-08-28

Eerste versie in deze repository, gebaseerd op IJC_UI van Leo van der Meulen en Lars Dam.

- Beheer van de interne jeugdcompetitie als ladder- of Keizercompetitie, verdeeld in groepen, perioden en rondes.
- Spelers: toevoegen, importeren, bewerken, doorschuiven of terugschuiven, en de historie bekijken in een ObjectDB-spelersdatabase met grafieken.
- Indelen: een standaardindeler en een fuzzy indeler, het speelschema maken en bewerken, externe spelers, en uitslagen invoeren.
- Exporteren: stand, uitslagen, speelschema, intekenlijst, Excel, KNSB, OSBO, KEI-punten en trainingsgegevens voor het neurale netwerk.
- Uitslagvoorspelling (neuraal netwerk met Weka).
- Publiceren via een Plone 5.2-API (in deze versie nog niet werkend).
- Wachtwoorden versleuteld opgeslagen in een keystore.
