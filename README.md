# Anki-Sprachkarten

Ein Anki-Kartentyp zum Vokabellernen, bei dem du die Antworten **eintippst**. Eine Karte kann mehrere Antworten, Verbformen, Artikel, Synonyme und Lückentexte abfragen.

## Installation

1. In Anki einen neuen Notiztyp mit den Feldern `Vorderseite` und `Rückseite` anlegen.
2. Unter „Karten“ den Inhalt von [Vorderseite.html](Vorderseite.html) in die Vorlage für die Vorderseite kopieren.
3. Den Inhalt von [Rückseite.html](Rückseite.html) in die Vorlage für die Rückseite kopieren.
4. Unterstapel nach der gelernten Sprache benennen, z. B. `Sprachen::Englisch`.

## So lernst du

- Antwort eintippen und mit **Enter** bestätigen.
- Mehrere Antworten kannst du einzeln oder zusammen eingeben.
- Mit **Tab** oder „Aufgeben“ gibst du auf.
- Bei nur einem falschen Buchstaben meldet die Karte „Knapp daneben!“.
- Kommt eine Form zweimal vor (`started; started`), musst du sie zweimal eingeben.
- Die Rückseite zeigt Richtiges in Grün, Fehlendes in Rot und deine Fehlversuche.
- In AnkiMobile tippst du zum Umdrehen selbst auf „Antwort anzeigen“.

## Beispiele

Alle Beispiele liegen im Stapel `Englisch`.

### 1. Verbformen und Alternativen

Vorderseite:

```
beginnen (de)
```

Rückseite:

```
{to} begin; began; begun | {to} start; started; started
```

Die Karte zeigt 🇩🇪 > 🇬🇧. Du brauchst entweder alle drei Formen von *begin* **oder** alle drei von *start*. Das `to` kannst du weglassen.

### 2. Artikel

Vorderseite:

```
house (en)
```

Rückseite:

```
das+ Haus; die+ Häuser
```

Die Karte zeigt 🇬🇧 > 🇩🇪. Du brauchst `das Haus` und `die Häuser`. Auch erst `Haus` und dann `das` funktioniert. `das` allein wird nicht angenommen, damit man den Artikel nicht vorab raten kann.

### 3. Redewendung mit Lücken

Vorderseite:

```
Es regnet in Strömen. (de)
```

Rückseite:

```
[[It's]] raining cats and dogs | ~It's pouring
```

Am Anfang siehst du `It's _____ _____ _____ _____`. Die vier Wörter kannst du in beliebiger Reihenfolge eingeben. `It's pouring` wird auch akzeptiert und füllt alle Lücken, wird aber nie angezeigt.

## Alle Zeichen

### Wörter und Antworten

| Schreibweise | Bedeutung | Beispiel |
|---|---|---|
| Leerzeichen | jedes Wort zählt einzeln, Reihenfolge egal | `What do you want?` |
| `_` | hält Wörter zusammen, sie zählen nur gemeinsam | `give_up` |
| `=` | zeigt Teile zusammengeschrieben, jeder zählt auch einzeln | `Teilchen=beschleuniger` |
| neue Zeile | jede Zeile musst du lösen | zwei Übersetzungen untereinander |
| `\|` | Alternativen, eine vollständige reicht | `big \| large` |
| `;` | trennt Formen, alle sind nötig | `go; went; gone` |
| `+` | gilt erst zusammen mit oder nach dem folgenden Wort | `das+ Haus` |

Satzzeichen wie `, . ! ? :` werden angezeigt, beim Tippen aber ignoriert.

### Versteckte Eingaben

Diese stehen nach einem `|` und werden nie angezeigt.

| Schreibweise | Bedeutung | Beispiel |
|---|---|---|
| `~` | Synonym, gilt sofort und wird als ganze Wortgruppe eingegeben | `television \| ~TV` |
| `^` | Kurzform, gilt erst nach einem richtigen Teil | `book; books \| ^-; s` |

Bei `~` und `^` trennt nur `;`. Jeder Abschnitt gehört zur Form an derselben Stelle. Ein `~` ohne `;` ersetzt die ganze Zeile. Bei `^` bedeutet `-` „keine Kurzform“: Im Beispiel tippst du erst `book` und dann nur noch `s`.

### Zusätze und Hinweise

| Schreibweise | Bedeutung | Beispiel |
|---|---|---|
| `{ }` | muss nicht getippt werden, wird ohne Klammern angezeigt | `{to} go` |
| `[ ]` | muss nicht getippt werden, erscheint mit dem gelösten Teil | `biscuit [British]` |
| `[[Text]]` | von Anfang an sichtbar und bleibt | `[[I am]] hungry` |
| `[[-Text]]` | verschwindet, wenn der folgende Teil gelöst ist | `[[-fruit:]] apple` |
| `[[--Text]]` | verschwindet, wenn die ganze Zeile gelöst ist | `[[--two words]] ice cream` |

Steht `[[-Text]]` am Zeilenende, bezieht es sich auf den Teil davor. Text mit `-` oder `--` erscheint nicht auf der Rückseite.

Soll ein `;`, `+`, `_`, `=` oder `|` ganz normal im Text stehen, setz einen `\` davor, z. B. `1\+1`.

### Regeln für Artikel und Kurzformen

- Gibst du Artikel und Wort zusammen ein, muss der Artikel zu diesem Wort passen.
- Ein einzelner Artikel gilt für das oberste gefundene Wort, dem er noch fehlt (markiert mit ❓).
- Kurzformen mit `^` gelten erst, wenn die erste Form vollständig ist, inklusive Artikel.
- Jede Eingabe mit falschen Teilen erscheint auf der Rückseite unter „Fehlversuche“.

## Richtung und Sprachen

Schreib das Kürzel der Sprache auf die Vorderseite. Bei `(de)` wird in die Sprache des Stapels übersetzt, bei allen anderen Kürzeln ins Deutsche.

| Kürzel | Flagge | Stapelname |
|---|---|---|
| `(de)` | 🇩🇪 | (Ausgangssprache) |
| `(en)` | 🇬🇧 | Englisch |
| `(fr)` | 🇫🇷 | Französisch |
| `(es)` | 🇪🇸 | Spanisch |
| `(it)` | 🇮🇹 | Italienisch |
| `(la)` | 🏛️ | Latein |
| `(ru)` | 🇷🇺 | Russisch |
| `(nl)` | 🇳🇱 | Niederländisch |
| `(pt)` | 🇵🇹 | Portugiesisch |
| `(tr)` | 🇹🇷 | Türkisch |
| `(pl)` | 🇵🇱 | Polnisch |
| `(sv)` | 🇸🇪 | Schwedisch |
| `(no)` | 🇳🇴 | Norwegisch |
| `(da)` | 🇩🇰 | Dänisch |
| `(ja)` | 🇯🇵 | Japanisch |
| `(zh)` | 🇨🇳 | Chinesisch |
| `(ko)` | 🇰🇷 | Koreanisch |
| `(ar)` | 🇸🇦 | Arabisch |
| `(el)` | 🇬🇷 | Griechisch |
| `(cs)` | 🇨🇿 | Tschechisch |
| `(hr)` | 🇭🇷 | Kroatisch |

Weitere Sprachen kannst du in beiden HTML-Dateien ergänzen (`flags`, `decks` und die Zeile mit `const match`).
