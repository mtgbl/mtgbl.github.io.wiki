## Neue Event-Datei erzeugen
[Hier klicken](https://github.com/mtgbl/mtgbl.github.io/new/main/_events)

## Dateiname ausfüllen
<img width="826" alt="Screenshot 2023-11-29 at 09 49 30" src="https://github.com/mtgbl/mtgbl.github.io/assets/621371/4314a967-3ed4-4e0f-85c1-d050750dbbec">


Namensschema:
`{ Datum: YYYY-MM-DD }-{ Turniername }.markdown`

Beispiel:
`2023-11-10-prerelease.markdown`

## Eventdaten erfassen

Schema:
```markdown
---
type: { Turnierformat, bsp: draft, sealed, commander, modern, special }
date: { Datum mit Zeit, Format: "YYYY-MM-DD HH:MM:SS"}}
title: { Eventtitel }
location: { Name einer bereits erstellten Location }
winner: { Hier kann man später den Bären eintragen. Diese Eigenschaft kann man aber weglassen. }
deck: { Link zum gewinner-Deck, optional }
players:
  draft: { Anzahl Draft/Sealed-Spieler }
  commander: { Anzahl Commander-Spieler }
---
{ Beschreibung, in Markdown }
```

Beispiel:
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

Bitte über [WhatsApp-Gruppe](https://chat.whatsapp.com/HQ7IINFrZB63esDNRqsIUw) anmelden, damit der Event stattfinden kann.
```

`winner`und `deck` werden nach dem Turnier hinzugefügt.

## Änderungen als Pull Request einreichen
Wenn die Event-Datei einen Namen hat und mit den richtigen Daten befüllt ist, kann man auf oben rechts "Commit changes..." klicken.

<img width="164" alt="Screenshot 2023-11-29 at 10 03 44" src="https://github.com/mtgbl/mtgbl.github.io/assets/621371/fa67f633-3ce7-43e0-a6f8-18b286271759">

Im nächsten Dialog setzt man eine aussagekräftige Commit message und eventuell noch mehr Erläuterungen in der "Extended description".
"Create a new branch for this commit and start a pull request" auswählen und mit "Propose changes" bestätigen.

<img width="495" alt="Screenshot 2023-11-29 at 10 04 34" src="https://github.com/mtgbl/mtgbl.github.io/assets/621371/17ff6d24-3991-4e21-b531-9e509413c6f7">

Nun landet man im Dialog um einen neuen Pull Request zu erzeugen. Titel und Beschreibung werden vom Commit von vorhin übernommen. Man muss nur noch "Create pull request" klicken.

<img width="911" alt="Screenshot 2023-11-29 at 10 04 50" src="https://github.com/mtgbl/mtgbl.github.io/assets/621371/df3e2142-5e54-4ed9-99b2-7f98410d32cc">

Nun wird die Änderung automatisiert überprüft. Falls alles gut aussieht, kann sie von jemanden mit den entsprechenden Rechten germerged werden, was bedeutet, dass die Änderung in der Hauptversion landet und automatisch als Webseite ausgerollt wird.


## Nützliche Links
- [Markdown-Syntax](https://www.markdownguide.org/basic-syntax/) für Text-Formatierung
- [Locations](https://github.com/mtgbl/mtgbl.github.io/tree/main/_locations)