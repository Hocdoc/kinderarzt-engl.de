# kinderarzt-engl.de

Private Homepage der Praxis Dr. med. Georg Engl, München Schwabing.
Statische Seite ohne Build-Prozess, gehostet über GitHub Pages
(Zieladresse siehe `CNAME`).

## Styles: kein Build-Schritt

Das CSS in `assets/style.css` ist **von Hand gepflegt**. Es ersetzt den früheren
Tailwind-Play-CDN (`cdn.tailwindcss.com`), der das CSS bei jedem Seitenaufruf im
Browser kompiliert und dabei die Besucher-IP an einen Dritten übertragen hat.

Die Datei enthält nur die Utility-Klassen, die in den drei HTML-Seiten
tatsächlich vorkommen — Werte und Regelreihenfolge entsprechen Tailwind 3.4.17.

> **Wer im Markup eine neue Tailwind-Klasse verwendet, muss sie in
> `assets/style.css` von Hand ergänzen.** Es gibt nichts, was das automatisch
> tut; die Klasse bleibt sonst schlicht wirkungslos.

Die Reihenfolge der Regeln ist dabei nicht beliebig: Utilities haben alle
dieselbe Specificity, bei Konflikten gewinnt die zuletzt notierte. Deshalb steht
z. B. die `max-width`-Staffelung von `.container` bewusst vor `.max-w-*`.

Sollwerte für eine neue Klasse lassen sich jederzeit nachschlagen, ohne das
Repo mit einer Toolchain zu belasten — außerhalb des Projektverzeichnisses:

```sh
printf '@tailwind base;\n@tailwind utilities;\n' > input.css
echo "module.exports = { content: ['/pfad/zum/repo/*.html'] }" > tailwind.config.js
npx tailwindcss@3.4.17 -i input.css -o referenz.css
```

## Prüfen vor dem Push

```sh
# Es darf keine externe Ressource nachgeladen werden:
grep -n '<script\|https\?://[^"]*\.\(css\|js\)' *.html

# Lokale Vorschau:
python3 -m http.server 8000
```
