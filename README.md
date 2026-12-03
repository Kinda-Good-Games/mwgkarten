# Das MWG Sammelkarten-Spiel — Website

## Aufbau

```
index.html        ← die gesamte Website (eine Datei)
data.json         ← zentrale Konfiguration für E-Mail und Karten
cards/            ← lege hier alle Karten-Bilder rein
  lehrer_mueller.jpg
  mensa_koenig.png
  ...
```

---

## Karten hinzufügen

1. Lege deine Kartenbilder in den Ordner `cards/` (JPG, PNG, GIF oder WebP).
2. Öffne `data.json` in einem Texteditor.
3. Lege deine Karten in Sets an. Jedes Set hat einen Namen und eine `cards`-Liste:

```json
{
  "contactEmail": "abi2027.mwg@outlook.de",
  "rarities": {
    "Common": {
      "borderColor": "#64748b",
      "glowColor": "rgba(100, 116, 139, 0.22)"
    },
    "Rare": {
      "borderColor": "#3b82f6",
      "glowColor": "rgba(59, 130, 246, 0.24)"
    },
    "Legendary": {
      "borderColor": "#f59e0b",
      "glowColor": "rgba(245, 158, 11, 0.28)"
    }
  },
  "sets": [
    {
      "name": "Set 1: The beginnings",
      "description": "Der erste Drop.",
      "cards": [
        {
          "path": "cards/lehrer_mueller.jpg",
          "name": "Herr Müller",
          "rarity": "Common"
        },
        {
          "path": "cards/mensa_koenig.png",
          "name": "Mensa-König",
          "rarity": "Rare"
        }
      ]
    },
    {
      "name": "Set 2: Electric Boogaloo",
      "description": "Das zweite Set.",
      "cards": [
        {
          "path": "cards/abitur_hero.jpg",
          "name": "Abi Hero",
          "rarity": "Epic"
        }
      ]
    }
  ]
}
```

Fertig! Der Kartenname und die Rarität werden direkt in der Karte angezeigt. Wenn `name` fehlt, wird der Dateiname (ohne Endung) als Fallback genutzt.  
`_` und `-` werden als Leerzeichen dargestellt, der erste Buchstabe wird großgeschrieben.

Im Kartenalbum werden die Karten nach Set gruppiert und oben kannst du zwischen den Sets filtern.

Die Kartenränder werden je Rarität aus `rarities` eingefärbt. Dort kannst du `borderColor` und optional `glowColor` anpassen.
---

## Teaser-Modus und verborgene Karten

Über `teaser` in `data.json` steuerst du die Vorschau auf der Startseite und im Kartenalbum:

```json
"teaser": {
 "enabled": true,
 "showVideoWithoutTeaser": false,
 "hideSpecialCards": true
}
```

Wenn `enabled` auf `true` steht, werden nur Karten mit `"teaser": true` angezeigt und das Startseitenvideo wird eingeblendet. Bei `false` werden alle Karten angezeigt; das Video bleibt standardmäßig ausgeblendet. Mit `showVideoWithoutTeaser` kannst du das Video unabhängig vom Teaser-Modus einblenden. Die Option `hideSpecialCards` verbirgt die Bilder von Karten der Seltenheiten `Full Art` und `Gold`; die Karten selbst bleiben mit Namen und Details sichtbar.
Während der Vorschau werden die Seiten `Produkte bestellen`, `Turnier` und `Spielen` vollständig deaktiviert und sind nicht erreichbar. Die wichtige Info zur Ausgabe an der Schule auf der Startseite wird dann ebenfalls ausgeblendet.

Mit der globalen Option `showCardImages` in `data.json` kannst du alle Kartenbilder auf der Website aus- oder einblenden:

```json
"showCardImages": false
```

Bei `false` wechselt die Kartenübersicht in einen kompakten Textkatalog mit Namen, Typ und Seltenheit; die Kartenbilder werden nicht geladen. Setze den Wert auf `true`, um die normale Bildansicht wiederherzustellen. Die separate Option `teaser.hideSpecialCards` kann weiterhin Gold- und Full-Art-Bilder ausblenden.

## Countdown auf der Startseite

In `data.json` kannst du auf der Startseite einen Countdown für ein Ereignis einblenden:

```json
"homepageCountdown": {
  "enabled": true,
  "eventName": "Verkaufsstart",
  "eventDate": "2026-12-01T12:00:00+01:00",
  "description": "Ab diesem Zeitpunkt sind die neuen Karten erhältlich."
}
```

Setze `enabled` auf `false`, um den Countdown auszublenden. `eventDate` verwendet das ISO-Format mit Datum, Uhrzeit und Zeitzone. Angezeigt werden die verbleibenden Tage, Stunden, Minuten und Sekunden.

## Seitenbereiche ein- und ausblenden

Über `sectionVisibility` in `data.json` kannst du jeden markierten Seitenbereich unabhängig ein- oder ausblenden. Setze den Wert für einen Bereich auf `false`, um den gesamten Bereich samt Überschrift und Inhalt zu verbergen:

```json
"sectionVisibility": {
  "home-trailer": true,
  "home-hero": true,
  "home-sales-schedule": true,
  "home-news-teaser": true,
  "home-features": true,
  "home-important-info": true,
  "news-main": true,
  "rules-main": true,
  "cards-main": true,
  "tournament-main": true,
  "spielen-main": true,
  "order-heading": true,
  "order-info": true,
  "order-sales-schedule": true,
  "order-products": true,
  "order-form": true,
  "pack-heading": true,
  "pack-contents": true
}
```

Zum Beispiel blendet `"home-features": false` den gesamten Abschnitt „Was steckt dahinter?“ auf der Startseite aus. Nicht aufgeführte Bereiche bleiben sichtbar.
Wenn alle Bereiche `order-heading`, `order-info`, `order-sales-schedule`, `order-products` und `order-form` auf `false` stehen, wird außerdem der Link „Produkte bestellen“ in der Navigation sowie die Bestell-Schaltflächen auf der Startseite ausgeblendet.

Die Spielregeln stehen auf einer eigenen Seite (`rules.html`), die über „Spielregeln“ in der Navigation erreichbar ist. Die Zusammenfassung kennzeichnet die zugrunde liegende Version 2026.2.2 als vorläufig.

## Wiederkehrende Verkaufstermine

Mit `recurringSales` lässt sich ein wiederkehrender Verkaufstermin auf der Start- und Bestellseite anzeigen. Die Wochentage verwenden `0` für Sonntag bis `6` für Samstag. Die Uhrzeit ist im 24-Stunden-Format; die Zeitzone berücksichtigt auch die Sommerzeit:

```json
"recurringSales": {
  "enabled": true,
  "daysOfWeek": [2],
  "time": "09:00",
  "timeZone": "Europe/Berlin",
  "label": "Nächster Kartenverkauf"
}
```

Das Beispiel zeigt jeden Dienstag um 09:00 Uhr den nächsten Termin. Der Eintrag ist in der aktuellen Konfiguration zunächst deaktiviert, bis ein tatsächlicher Verkaufstermin feststeht. Diese Anzeige informiert über Termine, sie öffnet oder schließt nicht das Bestellformular.

## Turnierseite

Die Website hat zusätzlich eine Seite für das Schulturnier. Dort werden die Brackets als Stufen angezeigt, damit man direkt sieht, wer in welcher Phase ist.

Über `tournament.view` in `data.json` kannst du per Boolean zwischen der Turnieransicht und einem Platzhalter wechseln:

```json
"tournament": {
  "view": false
}
```

Verwende `true` für die Brackets oder `false` für die Anzeige `Coming soon...`.

In `data.json` steuerst du das über `tournament`:

```json
{
  "upcoming": true,
  "title": "Turnier-Brackets",
  "description": "Hier siehst du die aktuellen Brackets, Stufen und Paarungen des Schulturniers.",
  "stages": [
    {
      "name": "Vorrunde",
      "status": "Stage 1",
      "participants": ["Team Alpha", "Team Beta"],
      "matches": [
        {
          "label": "Spiel 1",
          "left": "Team Alpha",
          "right": "Team Beta"
        }
      ]
    }
  ]
}
```

Wenn `upcoming` auf `true` steht, erscheint oben auf der Turnierseite zusätzlich ein `Coming soon`-Hinweis.

### Optik der Brackets anpassen

Die visuelle Darstellung der Turnierseite wird direkt in `index.html` über CSS gesteuert. Wenn du die Boxen größer oder kleiner machen willst, ändere zuerst die CSS-Variable `--tournament-box-width` im `:root`-Block.

Für das Aussehen der einzelnen Bereiche sind diese Klassen wichtig:

- `.tournament-prize-ladder` für den Preis-Block oben
- `.tournament-prize-card` für die einzelnen Preis-Karten
- `.bracket-columns` für die Spalten der Bracket-Ansicht
- `.bracket-match` für die Match-Kästchen in der Bracket-Ansicht
- `.tournament-stage` für die großen Stage-Boxen mit Details

Wenn du Farben, Abstände, Rahmen oder Schatten ändern willst, bearbeite diese CSS-Regeln direkt in `index.html`. Damit alle Boxen weiterhin gleich breit bleiben, sollten die jeweiligen `width`- und `max-width`-Werte zusammen mit `--tournament-box-width` angepasst werden.

---

## Newsseite

Die Website hat jetzt zusätzlich eine News-Seite im Blog-Stil. Dort werden einzelne Markdown-Dateien aus dem Ordner `blogs/` geladen und nacheinander angezeigt. Auf der Startseite erscheint außerdem ein kurzer Hinweis auf die neuesten News.

Damit neue Beiträge angezeigt werden, brauchst du zwei Dinge:

1. Lege eine Markdown-Datei in `blogs/` an, zum Beispiel `blogs/mein-beitrag.md`.
2. Trage die Datei in `blogs/index.json` ein.

Beispiel:

```json
{
  "posts": [
    {
      "file": "mein-beitrag.md",
      "title": "Mein neuer News-Beitrag",
      "date": "2026-05-05",
      "excerpt": "Eine kurze Zusammenfassung des Beitrags."
    }
  ]
}
```

Im Markdown kannst du normale Überschriften, Listen, Zitate, Links und Codeblöcke verwenden. Die Seite rendert die Beiträge automatisch im Blog-Stil.

---

## Produkte hinzufügen

`data.json` enthält auch die bestellbaren Produkte. Dort kannst du Booster-Packs, Kartensammelhefte, Bundles oder weitere Artikel definieren.

Jedes Produkt braucht mindestens diese Felder:

```json
{
  "id": "kartensammelhefte",
  "name": "Kartensammelhefte",
  "description": "Sammelhefte zum Einordnen und Aufbewahren deiner Karten.",
  "unitLabel": "Heft(e)",
  "price": 7,
  "minQuantity": 1,
  "maxQuantity": 20,
  "defaultQuantity": 1
}
```

`id` wird intern verwendet, `name` erscheint im Formular, `description` erklärt das Produkt, `unitLabel` steuert die Mengenanzeige und `price` ist der Stückpreis in Euro.

Für Booster-Produkte kann zusätzlich `packContents` mit fünf einzelnen Kartenplätzen hinterlegt werden. Die Produktkarte verlinkt dann auf eine Unterseite mit den Kartenpools und Wahrscheinlichkeiten für eine bestimmte Karte auf einem bestimmten Kartenplatz. Die Booster-Konfiguration in `data.json` zeigt zwei Lehrkraftkarten, zwei weitere Karten und einen letzten Platz mit 75 % Holo Normal und 25 % Gold/Full Art. Ein Pool kann über `cardPaths` bestimmte Karten als Varianten aufnehmen, ohne deren Seltenheit im Kartenalbum zu ändern. Im Beispiel enthält Holo Normal die Lehrkraftkarten 1–33 als Holo-Varianten ihrer normalen Karten. Die Einzelkarten-Chancen setzen eine gleichmäßige Auswahl aus den jeweiligen passenden Karten voraus.

---

## Bestellformular

Das Bestellformular sendet die Reservierung direkt über einen E-Mail-Formular-Dienst an die Adresse aus `data.json`.  
Oben im Formular gibt es eine horizontale Produkt-Schiene, in der du mehrere Produkte gleichzeitig auswählen und jeweils die Menge setzen kannst.  
Es wird kein lokales E-Mail-Programm geöffnet. Wenn du die E-Mail ändern willst, passe einfach `contactEmail` in `data.json` an.

Im Warenkorb werden außerdem die Gesamtkosten der Bestellung angezeigt.

---

## Hosting

Die Website besteht aus statischen HTML-, CSS-, JavaScript- und JSON-Dateien — kein Server nötig.
Lade die HTML-Seiten, `site.css`, `site.js`, `data.json` und die benötigten Asset-Ordner gemeinsam auf einen Webspace.

Kostenlose Optionen: **GitHub Pages**, **Netlify**, **Vercel**.
