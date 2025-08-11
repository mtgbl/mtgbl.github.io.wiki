## Event-Datei finden
[Hier](https://github.com/mtgbl/mtgbl.github.io/tree/main/_events) die korrekte Event-Datei öffnen und dann oben rechts via Stift-Icon "Edit in place" auswählen.

<img width="913" alt="Screenshot 2024-09-23 at 15 32 52" src="https://github.com/user-attachments/assets/eb5ff6bc-2636-4c4b-9b0a-854ae59a7ca9">


## Turnierresultate eintragen
Für die Teilnehmerzahl stehen Platzhalter im Daten-Kopf bereit, Gewinner und Deck müssen "von Hand" hinzugefügt werden:

Vorher:
```markdown
---
type: draft
date: 2023-12-15 19:00:00
title: "Lost Caverns of Ixalan Draft / Commander"
location: Spielweltenfabrik
players:
  draft: 0
  commander: 0
---
```

Nachher:
```markdown
---
type: draft
date: 2023-12-15 19:00:00
title: "Lost Caverns of Ixalan Draft / Commander"
location: Spielweltenfabrik
winner: Fbtlhp
deck: https://moxfield.com/decks/YtKjLcCSMkCXv-Pt_ZmZsw
players:
  draft: 8
  commander: 4
---
```

## Änderungen als Pull Request einreichen
Nun kann man auf oben rechts "Commit changes..." klicken.

<img width="164" alt="Screenshot 2023-11-29 at 10 03 44" src="https://github.com/mtgbl/mtgbl.github.io/assets/621371/fa67f633-3ce7-43e0-a6f8-18b286271759">

Im nächsten Dialog setzt man eine aussagekräftige Commit message und eventuell noch mehr Erläuterungen in der "Extended description".
"Create a new branch for this commit and start a pull request" auswählen und mit "Propose changes" bestätigen.

<img width="495" alt="Screenshot 2023-11-29 at 10 04 34" src="https://github.com/mtgbl/mtgbl.github.io/assets/621371/17ff6d24-3991-4e21-b531-9e509413c6f7">

Nun landet man im Dialog um einen neuen Pull Request zu erzeugen. Titel und Beschreibung werden vom Commit von vorhin übernommen. Man muss nur noch "Create pull request" klicken.

<img width="911" alt="Screenshot 2023-11-29 at 10 04 50" src="https://github.com/mtgbl/mtgbl.github.io/assets/621371/df3e2142-5e54-4ed9-99b2-7f98410d32cc">

Nun wird die Änderung automatisiert überprüft. Falls alles gut aussieht, kann sie von jemanden mit den entsprechenden Rechten germerged werden, was bedeutet, dass die Änderung in der Hauptversion landet und automatisch als Webseite ausgerollt wird.