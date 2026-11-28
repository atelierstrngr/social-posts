# CLAUDE.md — Instagram-posts Atelier Strngr

Deze repo host de afbeeldingen van de Instagram-posts (via Metricool ingepland met raw.githubusercontent.com-links).
De volledige huisstijl staat in het Claude-project "Atelier strngr", document `claude/huisstijl-instagram.md`.

## Bij elke nieuwe post: deze 3 stappen zijn verplicht

1. **Originele foto's bewaren** (onbewerkt, zoals Ian ze stuurde) op de Mac in
   `Atelier strngr /sociale media/📸 originelen/JJJJ-MM-DD klant/` als `foto1`, `foto2`, …
   Zonder toegang tot de Mac: vraag Ian om ze daar zelf te zetten, en meld dat de website-stap daarop wacht.
2. **Post publiceren**: slides als JPEG in `posts/JJJJ-MM-DD-klant/`, pushen naar `main`, inplannen via Metricool
   (eerst als concept, pas na Ians ok).
3. **Website bijwerken** (repo `atelierstrngr/atelierstrngrwebsite`), meteen na Ians ok op de post:
   - Kies **1** originele foto: werk het duidelijkst en mooist in beeld. **Nooit** een slide met rand, ballon of mascotte.
   - Geen bewerking: alleen EXIF rechtzetten en verkleinen (max. 1200 × 1600 px, JPEG ~84).
   - Opslaan als `projecten/<klant>-<onderwerp>.jpg` en als eerste `<figure>` toevoegen in `.sp-gallery`
     van de juiste dienstpagina:
     raamstickers / autobelettering / werkkleding / banners / drukwerk-stickers / ontwerp / websites`.html`.
   - Engels bijschrift in `lang.js` (`sp.ph.<bestandsnaam>`), max. 6 foto's per pagina,
     `lastmod` in `sitemap.xml` bijwerken, controleren op desktop en gsm, pushen naar `main`,
     Cloudflare-build controleren.
   - Ian in één zin laten weten welke foto op welke pagina kwam.

Details: zie `projecten/README.md` in de website-repo.
