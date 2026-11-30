<div align="center">

# LSS Helper

[![LSS Helper](https://img.shields.io/github/v/release/Kiritosky/lsshelper?style=flat&color=d7263d&label=LSS%20Helper)](https://github.com/Kiritosky/lsshelper/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/Kiritosky/lsshelper/total?style=flat&color=1f2937)](https://github.com/Kiritosky/lsshelper/releases)
[![Tampermonkey](https://img.shields.io/badge/Tampermonkey-Violentmonkey_|_Userscripts-1f2937?style=flat&logo=tampermonkey&logoColor=white)](#installation-am-pc)

<a href="https://github.com/Kiritosky/lsshelper/releases/latest/download/lsshelper.user.js"><img height="48" src="https://art.maximjsx.com/api/button?text=LSS%20Helper%20installieren&icon=download&color=d7263d&height=48" alt="LSS Helper installieren"></a>
<a href="https://raw.githubusercontent.com/Kiritosky/lsshelper/main/lssdesign.user.js"><img height="48" src="https://art.maximjsx.com/api/button?text=LSS%20Design%20installieren&icon=download&look=dark&color=d7263d&height=48" alt="LSS Design installieren"></a>

</div>

Userscript für das [Leitstellenspiel](https://www.leitstellenspiel.de):
markiert passende AAOs im Einsatzfenster, legt fehlende AAOs an, prüft vorhandene,
passt die Fahrzeugbesatzung an das Personal an, schlägt bei Sprechwünschen das beste
Krankenhaus, die beste Zelle oder Übergabestelle vor (einzelne Ziele lassen sich sperren)
und leitet nach der Wahl automatisch zum nächsten Sprechwunsch weiter.

| Wo | Was der Helper macht |
|---|---|
| Einsatzfenster | Markiert AAOs mit passendem Namen und passenden Fahrzeugen in eigenen Farben, zählt vorhandene Fahrzeuge ab, legt fehlende AAOs per Knopf an und tauscht THW-Fahrzeuge, wenn ein anderes passendes frei ist |
| Sprechwünsche | Schlägt das beste Krankenhaus, die beste Zelle oder Übergabestelle als großen Knopf vor, eigene Gebäude vor Verbandsgebäuden, mit Höchstgrenze für die Verbandsabgabe; auch im Fenster vom LSS Manager |
| Wachen | Passt die Besatzung ans Personal an, zeigt Personalbedarf und Ausbauten (im Bau mit Restzeit, aktiv, inaktiv, nicht gebaut) |
| Einstellungen | Jede Funktion einzeln an- und abschaltbar, Farben einstellbar, über ⚙ in der Helfer-Leiste |

Läuft auf [leitstellenspiel.de](https://www.leitstellenspiel.de) und [polizei.leitstellenspiel.de](https://polizei.leitstellenspiel.de).

## Download

**[lsshelper.user.js herunterladen (neueste Version)](https://github.com/Kiritosky/lsshelper/releases/latest/download/lsshelper.user.js)**

Alle Versionen mit Änderungen: [Releases](https://github.com/Kiritosky/lsshelper/releases)

## Installation am PC

Tampermonkey (oder Violentmonkey) installieren und den Download-Link oben öffnen –
der Manager bietet die Installation automatisch an. Updates kommen von selbst.

## Installation auf dem iPad (App „Userscripts“)

1. Die kostenlose App **Userscripts** aus dem App Store laden und einmal öffnen
   (sie fragt nach einem Ordner für die Skripte – einfach den vorgeschlagenen nehmen).
2. **Einstellungen → Apps → Safari → Erweiterungen → Userscripts** einschalten und
   bei den Berechtigungen `leitstellenspiel.de` erlauben.
3. Den Download-Link oben **in Safari** öffnen. Es erscheint der Skripttext.
4. In der Adressleiste auf das Erweiterungs-Symbol tippen → **Userscripts** →
   **Installieren**.
5. Leitstellenspiel neu laden. Im Profilmenü erscheint der Eintrag **LSS Helper**.

**Updates:** Im Userscripts-Menü in Safari auf „Nach Updates suchen“ tippen –
das Skript holt sich dann die neueste Release-Version.

## LSS Design (eigenes Skript)

Neues Aussehen fürs Leitstellenspiel, unabhängig vom LSS Helper:
Nacht- und Tagansicht, große Karte links, Einsatzliste rechts, Funk, Wachen und Chat
als Reiter darunter, Schnellsuche nach Einsatz, Wache oder Fahrzeug (Taste `/`).
Die Seite selbst scrollt nicht mehr, nur die Listen. Ein Klick auf den offenen Reiter
klappt ihn ein; mit dem Griff `⇕` links neben den Reitern lässt sich die Höhe ziehen
(Doppelklick setzt sie zurück). Ebenso lässt sich die Trennlinie zwischen Karte und rechter Seite
nach links ziehen, um Einsatzliste und Reiter breiter zu machen (Doppelklick: automatische Breite).
Es ändert nur das Aussehen; über den Knopf **Design** oben rechts lässt es sich
umstellen oder ganz ausschalten.

**[lssdesign.user.js installieren](https://raw.githubusercontent.com/Kiritosky/lsshelper/main/lssdesign.user.js)**

Updates holt Tampermonkey direkt aus `main` – für eine neue Version `@version` in
`lssdesign.user.js` erhöhen und pushen.

## Neue Version veröffentlichen

`@version` im Skriptkopf erhöhen und auf `main` pushen (oder einen Tag `vX.Y.Z`
pushen). Der Workflow `.github/workflows/release.yml` legt dann automatisch ein
Release mit der Skriptdatei an.
