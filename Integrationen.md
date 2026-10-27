# Integrationen und erweiterte Einstellungen

[English](Integrations)

## Namensmuster

Das Namensmuster bestimmt die Reihenfolge der Bestandteile. {project} steht für den hier gewählten Projektnamen, sonst für den letzten Teil des GlotPress-Projektpfads. {locale} ist der Code der exportierten Sprache einschließlich ihrer Variante. {path} verwendet den vollständigen Projektpfad mit Bindestrichen statt Schrägstrichen; Namen für {project} werden dabei nicht verwendet. {set} ergänzt den Kurznamen des Übersetzungssatzes. {locale} beibehalten; keine Endung wie .po in das Muster eingeben. Namen erlauben A–Z, a–z, 0–9, Unterstriche und Bindestriche, höchstens 160 Zeichen. Optionale Direkteingaben verwenden vollständiger/Projektpfad = gewünschter-name; einfacher ist die Projektsuche.

## Vorschau

In der Ergebniszeile eines Projekts Vorschau wählen oder unter Dateinamen vor dem Speichern prüfen den vollständigen GlotPress-Projektpfad eingeben. Die Website-Adresse gehört nicht dazu. Die Beispiele berücksichtigen ungespeicherte Änderungen, zeigen alle Übersetzungssätze und verwenden .po. Die tatsächliche Endung bestimmt das gewählte Exportformat, auch bei mehrteiligen Endungen wie .l10n.php. Jede Zeile erklärt die tatsächlich verwendeten Bestandteile. Den Status beachten: Ist GlotPress oder ein anderes Namensplugin zuständig, dienen diese Regeln nur als Beispiel. Eine Nummer mit --set- unterscheidet sonst gleiche Namen innerhalb eines Projekts. Kann eine Regel keinen gültigen Namen erzeugen, bleibt der ursprüngliche GlotPress-Name erhalten.

## Projektsuche

Unter Projekte suchen und Dateinamen festlegen nach Projektname oder Pfad suchen. Je Seite erscheinen bis zu 20 Projekte. Projektname im Dateinamen bearbeiten und Diesen Namen vormerken wählen; anschließend Änderungen speichern. Das Feld liefert {project}; ein Muster nur mit {path} behält stattdessen den vollständigen Pfad. Vorschau öffnet die Übersetzungssätze des gewählten Projekts. Die optionale Direkteingabe oben erlaubt mehrere Zeilen. Hinweise zeigen fehlende gespeicherte Projektpfade, ungültige Namen und doppelte Namen innerhalb eines Projekts. Verschiedene Projekte dürfen bewusst gleichnamige Dateien erzeugen; diese werden nicht global umbenannt.

## Zuständigkeit

Automatisch beibehalten, sofern keine andere Wahl nötig ist. Ohne erkannten Mitbewerber benennt dieses Plugin die Dateien; bei erkanntem GP Download Name oder GP Use Slug for Downloads überlässt es die Benennung dem anderen Plugin. GP Project Export Name verwenden wählt ausdrücklich diese Regeln. GlotPress oder ein anderes Namensplugin verwenden schaltet die eigene Namensänderung aus. Kein Plugin wird deaktiviert. Andere, nicht erkannte Namensplugins können Exporte weiterhin beeinflussen; deren Einstellungen sind gegebenenfalls gesondert zu prüfen.

## Externe Sammel-Downloads

Exporte über GP Bulk Download Translations verwenden diese Namensregeln ebenfalls, wenn dieses Plugin zuständig ist. Das separate Plugin ist optional und übernimmt den eigentlichen Sammel-Download. GP Project Export Name ergänzt keinen eigenen ZIP-Download. Unterschiedliche Dateinamen innerhalb eines Projekts verhindern, dass dort ein Übersetzungssatz einen anderen überschreibt; andere Probleme des externen Plugins werden dadurch nicht behoben.

## Fester Sprachcode

Nur für besondere Konfigurationen: Eine vorhandene Konstante GP_PROJECT_EXPORT_LOCALE kann einen festen Sprachcode vorgeben. Normalerweise ist sie unnötig, weil die exportierte Übersetzung die Sprache liefert. Formelle und eigene Varianten bleiben unterscheidbar. Ein eigener Eintrag Sprache/Übersetzungssatz ersetzt für diesen zusätzlichen Satz den vollständigen Code, auch bei vorhandener Konstante. Doppelte Namen erhalten innerhalb ihres Projekts Nummern mit --set-. Dadurch wird keine Sprache installiert.

## Sichern und importieren

Unter Einstellungen sichern oder wiederherstellen die Einstellungssicherung herunterladen (.json). Die Datei enthält die gespeicherten Dateinamenseinstellungen dieser Website, keine Übersetzungen, Benutzerkonten oder ungespeicherten Änderungen. Vor größeren Änderungen ist diese Sicherung hilfreich.

Zum Wiederherstellen oder Übertragen Einstellungen importieren öffnen und die Datei auswählen (höchstens 64 KB). Alternativ ihren JSON-Text einfügen. Import prüfen zeigt alle Ergänzungen, Ersetzungen und Entfernungen. Diese Änderungen bestätigen ersetzt die gespeicherten Dateinamenseinstellungen der Website; sie werden nicht zusammengeführt. Ein Strich bedeutet, dass ein Eintrag entfernt wird.

Projektpfade und Angaben Sprache/Übersetzungssatz müssen zur Zielwebsite passen. Fehlende Projekte werden gemeldet; ihre Einträge bleiben erhalten. Die erste Regelprüfung umfasst die ersten 20 Projekte; weitere Seiten lassen sich in der Projektsuche prüfen. Werden währenddessen andere Einstellungen gespeichert, wird die alte Bestätigung abgelehnt, damit diese Änderungen nicht überschrieben werden. Import benötigt GlotPress und Administratorrechte. Mit eingefügtem JSON funktioniert er auch ohne JavaScript.

## Zurücksetzen

Dateinamenseinstellungen zurücksetzen öffnen und den gewünschten Bereich wählen: Namensmuster, Projektnamen, Sprachcodes, das zuständige Namensplugin oder alle Dateinamenseinstellungen. Auch ein einzelner Projektname oder eigener Sprachcode lässt sich entfernen. In diesem Fall den exakt gespeicherten Projektpfad oder die Angabe Sprache/Übersetzungssatz eintragen.

Zurücksetzen prüfen wählen, alte und neue Werte vergleichen und anschließend Diese Änderungen bestätigen. Abbrechen kehrt ohne Übernahme zurück. Übersetzungsinhalte und Library-Einstellungen bleiben unberührt.

## Updates und Datenschutz

Der Updater verbindet sich für öffentliche Release-Metadaten mit api.github.com und für Updatepakete mit GitHub. Dabei werden übliche HTTP-Daten wie die Server-IP übertragen. Keine Telemetrie und keine Zugangsdaten erforderlich. Metadaten werden zwischengespeichert. Der optionale Library-Onlinekatalog ist anfangs aus; seine Oberfläche erläutert Aktivierung und Installation. Updatepakete werden auf Identität, angebotene Version und kompatible Anforderungen geprüft. Vorabversionen werden nicht als stabile Updates angeboten.

## Gespeicherte Daten

Beim Deaktivieren oder Löschen des Plugins bleiben die Dateinamenseinstellungen erhalten. Sie gelten für die jeweilige Website, auch bei Netzwerkaktivierung. Dieses Plugin kopiert oder speichert keine Übersetzungstexte. Dateinamenseinstellungen zurücksetzen erlaubt das bewusste Entfernen ausgewählter Regeln nach vorheriger Prüfung. Library-Einstellungen bleiben davon getrennt und werden standardmäßig erhalten; temporäre Library-Daten werden erst bereinigt, wenn kein installiertes deckerweb-Hostplugin sie mehr benötigt. Temporäre Update-Metadaten dieses Repositorys werden bei Deinstallation entfernt.


