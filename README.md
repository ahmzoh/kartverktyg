# Sträckkarta

Kartapp för att rita, klassificera och exportera **sträckor** – t.ex. schakt, borrning och befintlig
ledning – direkt i webbläsaren. Byggd som en enda statisk HTML-fil (ingen server, ingen byggprocess).

Live: <https://strackkarta.pages.agenthotel.app/>

## Funktioner

- **Rita sträckor** genom att klicka på kartan (dubbelklick eller *Klar* avslutar). Dra i punkterna för att
  justera, dubbelklicka på linjen för att lägga till en punkt.
- **Tre typer** med egna färger: `Schakt` (orange), `Borrning` (blå), `Befintlig` (grå, streckad).
  Namn och anteckning per sträcka. Filter och summering av längd per typ.
- **Längdmätning** per sträcka (haversine) och totalt.
- **Bakgrundskartor:** OpenStreetMap, OpenTopoMap, satellit (Esri), CARTO ljus/mörk, ingen bakgrund,
  egen XYZ-URL, samt Lantmäteriet Topografi (kräver API-nyckel).
- **Kartläge:** Web Mercator (standard) eller **SWEREF99 TM (EPSG:3006)** via proj4leaflet.
- **Fastighetsgränser** från Lantmäteriets öppna API (*Fastighetsindelning Direkt*, OGC API Features) –
  linjer, ytor eller gränspunkter för området man tittar på. Kräver gratis API-nyckel som användaren
  klistrar in; nyckeln sparas bara i webbläsarens localStorage.
- **Street View** i en panel (Google Maps embed, ingen nyckel) med riktningsreglage och en **radar** som
  visar sträckorna runt punkten, roterade efter blickriktningen.
- **Import/export:** KML, KMZ och Shapefile (zip med shp/shx/dbf/prj, WGS84).
- **Autosparning** i localStorage (per domän).

## Publicera på GitHub Pages

1. Skapa ett tomt repo på GitHub, t.ex. `strackkarta` (public krävs för gratis Pages).
2. Ladda upp `index.html`, `preview.png` och `README.md` (Add file → Upload files).
3. Settings → Pages → Source: *Deploy from a branch* → `main` / `/ (root)` → Save.
4. Sidan blir tillgänglig på `https://<dittnamn>.github.io/strackkarta/` inom en minut.

Eller med git:

```bash
git init
git add index.html preview.png README.md
git commit -m "Sträckkarta"
git branch -M main
git remote add origin https://github.com/<dittnamn>/strackkarta.git
git push -u origin main
```

## Beroenden och nätverk

Sidan hämtar vid behov:

- Leaflet, proj4 och proj4leaflet från unpkg
- kartrutor från OpenStreetMap / OpenTopoMap / Esri / CARTO
- Street View från Google Maps embed
- fastighetsgränser från `api.lantmateriet.se`

Kräver alltså internet. För helt intern drift: lägg biblioteken lokalt i mappen och byt till interna
kartrutor.

## Integritet

Inga nycklar finns i filen. Lantmäteri-nyckeln skriver varje användare in själv och den lämnar aldrig
webbläsaren utom i anropet till Lantmäteriet. Sträckor sparas bara lokalt i webbläsaren – exportera KML
eller Shapefile för att dela dem.
