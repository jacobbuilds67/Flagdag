# Flagdag

Dansk, installerbar PWA til flagdage, flagningslog og årsstatistik. Appen er statisk og kræver ingen konto, server eller cloudtjeneste. Data gemmes lokalt i browseren på telefonen.

## Funktioner

- Officielle danske flagdage og Forsvarets 11 mærkedage. 9. april og 5. september er også med; 5. juni vises som både officiel og militær anledning.
- Påskedag, Kristi Himmelfartsdag og Pinsedag beregnes hvert år. 2. påskedag er en helligdag, men står ikke på Justitsministeriets officielle flagdagsliste.
- Egne engangsdage og gentagne mærkedage.
- Stationært Dannebrog, som står oppe, på halv stang eller nede efter registreringen.
- Kalender, liste over kommende dage for ti kalenderår og årsstatistik.
- Lokal lagring og manuel JSON-backup.
- JM Microapps-logo.

## Backup og gendannelse

Åbn **Indstillinger → Opret backup** og gem JSON-filen i Filer. Vælg **Gendan backup** for at importere filen igen, eksempelvis efter telefonskift. Import erstatter appens lokale flagdage, mærkedage og historik. Backup-filen ligger dér, hvor du selv gemmer den; appen uploader den ikke.

Hvis Safari/iOS rydder webstedsdata, kan appens lokale data forsvinde. Gem derfor backup med jævne mellemrum.

## GitHub Pages

Appen består af statiske filer. Læg filerne fra denne mappe i roden af GitHub-repositoriet, og slå GitHub Pages til for `main` / `/(root)` under **Settings → Pages**. Åbn derefter Pages-adressen i Safari på iPhone og vælg **Del → Føj til hjemmeskærm**. Når siden er indlæst én gang, kan service workeren cache appskallen til offlinebrug.

## Test

Kør `node calendar.test.cjs` fra denne mappe. Kontrollen dækker påskeberegning, de officielle bevægelige flagdage, samtlige 11 militære mærkedage, kategori-overlap, egne datoer og den tiårige kommende liste.

## Kilder

- [Justitsministeriet: Cirkulæreskrivelse om officielle flagdage, 19. december 2024](https://www.retsinformation.dk/eli/retsinfo/2024/10155)
- [Justitsministeriet: Vejledning om flagning](https://www.justitsministeriet.dk/temaer/flagning/)
- [Flag.nu: Forsvarets flagdage](https://flag.nu/officielle-flagdage/)
- [Dannebrogs-Samfundet: Forsvarets flagdage](https://www.dannebrogs-samfundet.dk/se-flagdage/)
- [Forsvaret: Flagdag for Danmarks udsendte](https://www.forsvaret.dk/en/side/danish-national-flag-day/about-the-flag-day/)

Appen indeholder ikke serverbaserede pushpåmindelser. De kræver en server, som sender Web Push, så de er udeladt i den lokale version.
