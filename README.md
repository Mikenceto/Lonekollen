# Lönekollen Lokförare

Kontrollera lönen mot kollektivavtalet. Allt räknas på din egen enhet och ingen data skickas någonstans.

## Webbapp (dator och Android)

Mappen `pwa/` är hela appen. Lägg den på valfri webbadress med https, till exempel GitHub Pages (se nedan).

- **Android (Chrome):** öppna adressen, tryck på menyn ⋮ och välj Installera app.
- **Dator (Chrome eller Edge):** klicka på installationsikonen i adressfältet.

Appen fungerar utan internet efter första besöket.

## Android-app (APK)

APK:n byggs av GitHub, så du behöver inget Android-verktyg på din dator.

1. Skapa ett gratis konto på github.com och ett nytt privat arkiv (repository).
2. Ladda upp allt i den här mappen (inklusive den dolda mappen `.github`).
3. Öppna fliken **Actions**, välj **Bygg Android-app (APK)** och tryck **Run workflow**.
4. När bygget är klart (några minuter) öppnar du körningen och laddar ner **lonekollen-apk**. Packa upp zip-filen.
5. Skicka `app-debug.apk` till telefonen, öppna den och tillåt installation från okända källor när Android frågar.

## Publicera webbappen på GitHub Pages

I arkivet: Settings, Pages, Source: **GitHub Actions**. Kör sedan **Publicera webbappen** under Actions. Adressen visas i körningen.

## Din data

Datan sparas lokalt på varje enhet. Använd **Spara säkerhetskopia** längst ned i appen för att flytta datan mellan telefon och dator, och läs in filen på den andra enheten. Rensas webbläsardata eller avinstalleras appen försvinner datan, så spara en kopia ibland.

## Skillnader mot versionen i Claude

- Ingen automatisk synk mellan enheter.
- Import från bild finns inte. PDF, iCal och text fungerar.
