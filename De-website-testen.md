# Test data
Om de website makkelijk te kunnen testen is het handig om test data in de database te hebben. Deze test data kan gegenereerd worden met het `gentestdata.php` script dat [hier](https://github.com/jszanto/gewisweb-test-data/tree/master) te vinden is. Het gebruik hiervan gaat als volgt:

1. Clone de git repo
2. Voer `gentestdata.php module_name` uit, waarbij module_name de naam is van de module waarvoor je test data wil genereren (op dit moment kan dat voor Company, Education, Photo en User andere modules zullen toegevoegd worden zodra te code daarvoor beschikbaar is in gewisweb/master)
3. Er zal een lange reeks SQL queries als output verschijnen, importeer deze in de database.

Voor een aantal modules zijn er wat bijzonderheden:
### Photo
Behalve een SQL dump wordt er ook een map genaamd `photo` gegenereerd, deze bevat de foto bestanden en moet geplaatst worden in `public/data/`. Verder worden er voor albums geen covers gegenereerd, deze kunnen echter vanaf [`47e819b`](https://github.com/jszanto/gewisweb/commit/47e819bb2964409f35178132d23f04f83f52d7b9) gewoon in de admin interface gegenereerd worden.

### User
Alle gegenereerde gebruikers hebben het wachtwoord `password` om mee in te loggen.

### Company
Op dit moment worden er enkel bedrijven en vacatures gegenereerd. Logo's worden niet gegenereerd.

# Modules testen

### Activity
Url: `/activity`
### Company
Url: `/company`
Admin: `/admin/company`
### Education
Url: `/education`
### Photo
Url: `/photo`
Admin: `/admin/photo`
### User
Url: `/`