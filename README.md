# Anki-Sprachkarten

Anki-Kartentyp zum Vokabellernen mit Tippen, mehreren Antworten, Verbformen und Richtungsanzeige.

## Installation
1. In Anki einen neuen Notiztyp mit den Feldern `Vorderseite` und `Rückseite` anlegen.
2. Unter „Karten“ den Inhalt von [Vorderseite.html](Vorderseite.html) in die Vorlage für die Vorderseite kopieren.
3. Den Inhalt von [Rückseite.html](Rückseite.html) in die Vorlage für die Rückseite kopieren.
4. Unterstapel nach der Sprache benennen, z. B. `Sprachen::Schwedisch`.

## Beispiel 1
Vorderseite: `essen (de)`

Rückseite:

```
{att} äta; åt; {har} ätit
{att} spisa [umgangssprachlich]; spisade; {har} spisat
```

## Verwendung
| Zeichen | Bedeutung |
|---|---|
| neue Zeile | weitere Pflichtantwort |
| `;` | Formen, die alle verlangt werden |
| `,` | Formen, die ohne Trennzeichen im Ergebnis stehen |
| `\|` | Alternativen, eine vollständige reicht |
| `{ }` | muss nicht getippt werden |
| `[ ]` | Hinweis, wird nicht getippt |
| `\| ~` | Alternative Eingabe, wird nicht angezeigt |
| `\| ^` | Alternative Form, ausgeblendet und erst nach echter Eingabe akzeptiert |

Antworten mit Enter bestätigen, Tab bedeutet Aufgeben. 

## Sprachen
| Kürzel | Zeichen | Stapelname |
|---|---|---|
| `(de)` | 🇩🇪 | Deutsch |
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

Eigene Sprachen können in den HTML-Dateien ergänzt werden.
