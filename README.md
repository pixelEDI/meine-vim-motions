# Beste Vim Motions (ohne Plugins)

Zum Nachmachen. Alle Beispiele laufen in normalem Vim/Neovim ohne Plugins.

## 1) Direkt zu einer Zeile springen

- Zu Zeile 35: `35G`
- Zum Dateiende: `G`
- Zum Dateianfang: `gg`

Nuetzlich bei Fehlern wie: `error at line 35`.

## 2) Count-Motions: schnell viele Zeilen springen

Du kannst vor viele Bewegungen eine Zahl setzen.

- `26j` = 26 Zeilen nach unten
- `12k` = 12 Zeilen nach oben
- `5w` = 5 Woerter nach vorn

Sinnvolles Demo:
1. Cursor oben in der Datei starten.
2. `26j` druecken, um sofort in den unteren Bereich zu springen.
3. Mit `3k` leicht nachkorrigieren.

## 3) `f` suchen und schnell wiederholen

`f<char>` springt in der aktuellen Zeile zum naechsten Zeichen.

Beispielzeile:

```txt
Reverse-Flash races from meintolleswort City to Coast City. | 
```

- `fC` springt zum `C` in `meintolleswort`
- `;` wiederholt die letzte `f`-Suche vorwaerts (naechstes `C`, also `Coast`)
- `,` wiederholt rueckwaerts

Wichtig:
- `;` und `,` wiederholen die letzte `f`/`F`/`t`/`T`-Suche.
- `.` wiederholt die letzte Aenderung (Edit), nicht die Suche.

Mini-Demo: alle `C` zu `c`

```txt
Central city calls captain cold.
```

1. Cursor an den Zeilenanfang.
2. `fC` (zum ersten `C`).
3. `~` (macht `C` zu `c`).
4. `;` (zum naechsten `C`).
5. `.` (wiederholt `~`, also wieder `C` zu `c`).
6. `;` und `.` erneut, bis alle `C` klein sind.

## 3b) Wort unter Cursor suchen

- `*` sucht das Wort unter dem Cursor vorwaerts
- `#` sucht das Wort unter dem Cursor rueckwaerts
- `n` springt zum naechsten Treffer
- `N` springt zum vorherigen Treffer

Sinnvoll, wenn du denselben Bezeichner schnell mehrfach anspringen willst.

## 4) Arduino C++ Beispiel fuer Klammer-Spruenge

```cpp
const int ledPin = 13;
const int buttonPin = 2;

void blinkFast(int times) {
  for (int i = 0; i < times; i++) {
    digitalWrite(ledPin, HIGH);
    delay(80);
    digitalWrite(ledPin, LOW);
    delay(80);
  }
}

void setup() {
  pinMode(ledPin, OUTPUT);
  pinMode(buttonPin, INPUT_PULLUP);
  Serial.begin(115200);
}

void loop() {
  if (digitalRead(buttonPin) == LOW) {
    blinkFast(3);
    Serial.println("Speed Force pulse");
  } else {
    digitalWrite(ledPin, LOW);
  }
  delay(20);
}
```

Klammer-Motions dazu:
- Zwischen passendem `{` und `}` springen: `%`
- Zum Block-Anfang springen: `[{`
- Zum Block-Ende springen: `]}`

`%` funktioniert auch mit `()`, `[]` und in vielen Filetypes mit passenden Tags.

## 5) Inhalt in Quotes markieren

Beispieltext:

```txt
Barry said: "I can hear every second."
Zoom wrote: ''
```

- In einfachen Quotes (ohne Quotes): `vi'`
- In doppelten Quotes (ohne Quotes): `vi"`
- Mit Quotes selbst: `va'` oder `va"`

## 6) `.` letzte Aenderung wiederholen

`.` wiederholt die letzte Aenderung (kein Suchbefehl, sondern Edit).

Sinnvolles Demo mit mehreren Zeilen:

```txt
Barry runs
Wally runs
Jay runs
```

1. In Zeile 1 auf `runs` gehen.
2. `cwsprints<Esc>` (aendert `runs` zu `sprints`).
3. Mit `j` zur naechsten Zeile.
4. `.` druecken, um dieselbe Aenderung zu wiederholen.
5. Nochmal `j` und `.`.

## 7) Mehrere Zeilen nummerieren

Beispieltext zum Ueben:

```txt
1 Barry Allen calibrates the cosmic treadmill.
2 Zoom tears open a breach above Central City.
3 Reverse-Flash leaves a warning in yellow paint.
4 Kid Flash tracks a signal near STAR Labs.
5 Savitar whispers from inside the Speed Force storm.
```

### Variante A: Hochzaehlen

1. Mit dem Cursor auf die erste `1`.
2. `Ctrl+v` druecken (Visual Block).
3. Bis zur letzten Zeile runter markieren.
4. `g Ctrl+a` druecken.

Ergebnis: Die Zahlen werden pro Zeile hochgezaehlt.

### Variante B: Erst auf Startwert setzen, dann hochzaehlen

1. Nur die Zahl-Spalte blockweise markieren.
2. `r1` druecken (alle markierten Zeichen werden `1`).
3. Ab der zweiten Zeile wieder blockweise markieren.
4. `g Ctrl+a` druecken.

## 8) Inhalt in Register `a` speichern und wieder nutzen

Beispieltext:

```txt
Die Speed Force wird uns alle einholen
```


Die Speed Force wird uns alle einholen

1. Auf `Speed Force` gehen.
2. `"ayiW` druecken (yankt ein Wort in Register `a`).
3. Zur Zeile `Barry Allen` gehen.
4. Hinter `Barry` springen und `ea` druecken.
5. `"ap` druecken, um den Inhalt aus Register `a` einzufuegen.

Ergebnis:

```txt
Speed Force
Barry Speed Allen
```

Wichtig zur Reichweite:
- Register wie `a-z` sind in der aktuellen Vim/Neovim-Session global nutzbar (nicht nur in einer Datei).
- Sie bleiben bis du sie ueberschreibst oder Vim/Neovim beendest.
- Nach einem Neustart sind sie weg (auBer du nutzt spezielle Persistenz-Plugins).
- Alle Register anzeigen: `:registers`


