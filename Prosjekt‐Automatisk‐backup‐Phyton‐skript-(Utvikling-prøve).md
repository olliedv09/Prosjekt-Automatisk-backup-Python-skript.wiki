# Prosjekt: Automatisk-backup Phyton-skript

![Python](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSODkyig0adNB9urMOqeem25QSoC0eRzXeTOG1ng9qYK3N8Syb7EKooJ14&s=10)

Dette prosjektet er et **enkelt Phyton-verktøy** designet for å ta _automatisk_ _sikkerhetskopi_ av valgte mapper på en lokal server.

## Funksjoner og krav

#### Følgende funksjoner er inkludert i nåværende versjon:

- Automatisk komprimering via [Phyton Zipfile-library](https://docs.python.org/3/library/zipfile.html)
- Loggføring av alle handlinger til en tekstfil.
- Varsling på e-post dersom du får en feil.

## Installasjon og oppstart

#### Følg disse trinnene:

1. Klon kildekoden fra GitHub.
2. Installer nødvendige avhengigheter
3. Kjør skript i terminalen.

## Eksempel på kjøring:

Kommando i terminal:

    phyton backup.py --source /data --target /backup