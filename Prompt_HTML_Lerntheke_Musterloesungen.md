# Prompt: Interaktive Lerntheke mit gestuften Hilfen und Musterlösungen

Diesen Prompt für eine neue Übungsserie kopieren und die Angaben in eckigen Klammern ergänzen. Das vorhandene Projekt dient als **Gestaltungs- und Funktionsreferenz**; seine Fachinhalte und Antworten dürfen nicht ungeprüft auf eine neue Serie übertragen werden.

---

Ich möchte für **[Fach, Klassenstufe, Thema]** zu **[Pfad zur aktuellen Übungsserie als PDF und nach Möglichkeit Quelldatei]** eine gemeinsame Webseite mit gestuften Hilfen und Musterlösungen erstellen. Die Seite soll sich an der bestehenden Physik-Lerntheke orientieren. Die Arbeitsblätter sind für **[Lerngruppe / Vorkenntnisse]** gedacht und umfassen **[Anzahl / Themen der Blätter]**.

**Auftrag und Ausgangspunkt**

1. Lies zuerst die aktuelle Schülerfassung und ihre Quelldateien. Ermittle Aufgaben, Teilaufgaben, Nummerierung, Vorgaben, Abbildungen und eventuelle Umkehraufgaben. Die tatsächliche Schülerfassung ist maßgeblich; ältere Entwürfe und Animationen können veraltet sein. Frage nur nach, wenn eine fehlende Angabe die konkrete Bearbeitung verhindert.
2. Vergleiche die aktuellen Referenzdateien im Ordner `HTML_Musterloesungen/` des Physik-Aufgabenpools. Übernimm deren Gestaltung und Interaktionsprinzipien, ohne fachliche Richtungen, Nummerierungen oder Ergebnisse zu kopieren. Referenzen sind insbesondere:
   - `Phy9_Magnetfelder_Hilfen_Musterloesungen.html`: gemeinsame Übersicht;
   - `Phy9_1_Aufgabenpool_01_Magnetfeld_Leiter_Animation_Lehrkraft.html` und `..._02_Leiterschleife_Animation_Lehrkraft.html`: schrittweise Herleitungen;
   - `..._04_Spulenfeld_Animation.html`: knappe, nicht animierte Musterlösung zu Fotovergleichen;
   - `..._05_Hufeisenmagnet_Animation.html`: mehrere Teilaufgaben und farblich unterschiedene Richtungen;
   - `..._06_Lautsprecher_Animation.html`: Aufbau und schematisierte Funktionsdarstellung.
3. Erstelle die Übersicht und die zugehörigen Lösungsseiten in **[Zielordner]**. Bearbeite die Aufgabenserie selbst nur, soweit ausdrücklich beauftragt. Beachte vorhandene Projektanweisungen und schütze die bestehenden Nutzerdaten und Änderungen.

**Übersichtsseite: Aufbau und Gestaltung**

- Die Kopfzeile entspricht der Übungsserie: ein weißes, dünn umrandetes Raster mit Fach/Klasse links, Thema mittig und vorhandenem Schullogo rechts. Darunter steht mittig eine zweite weiße Zeile „Gestufte Hilfen und Musterlösungen“. Logo und Titel aus der tatsächlichen Vorlage übernehmen, keine fremden Bilder erfinden.
- Direkt unter dem Kopf auf das Schüler-PDF verweisen, sofern verfügbar und gewünscht. Danach ein kurzer Einstieg: zuerst selbst bearbeiten, anschließend bei Bedarf Hilfen und Musterlösung öffnen. Keine unnötigen Hinweise zu Implementierung oder Technik auf der Schülerseite.
- Für jedes Arbeitsblatt eine dauerhaft sichtbare weiße Karte mit abgerundeten Ecken, feinem Rand und dezentem Schatten. Blattnummer und Thema stehen gut lesbar über einer verkleinerten Vorschau der tatsächlichen PDF-Seite. Die Vorschau aus dem aktuellen Schüler-PDF erzeugen; keine dunkelblaue Hintergrundfläche hinter Titel oder Vorschaubild verwenden.
- Darunter stehen die Aufgaben in einzelnen Zeilen. Zu jeder Aufgabe stehen die Buttons **Hilfe** und **Musterlösung** direkt nebeneinander und bleiben sichtbar. Die Karten einer Reihe sind gleich hoch; bei weniger Aufgaben bleibt unten Platz frei. Das Raster passt sich an schmale Bildschirme an.
- **Hilfe** öffnet eine eigene Seite für die jeweilige Aufgabe mit zwei bis drei gestuften Hilfen. Beginne mit einer Frage oder einem Denkanstoß; erst spätere Hilfen machen Vorgehen oder Regel konkreter. Die erste Hilfe soll die Lösung nicht verraten. Die Hilfen müssen exakt zur aktuellen Aufgabe und zum tatsächlichen Vorwissen passen.
- Die Hilfeseite zeigt jeweils eine Hilfestufe. Seitliche Pfeiltasten und horizontale Wischgesten wechseln zwischen den Stufen; eine anklickbare Schrittleiste zeigt die aktuelle Stufe. Ein gut sichtbarer Rückweg führt zum passenden Arbeitsblatt in der Übersicht. Bedienelemente an Anfang und Ende deaktivieren und Tastaturbedienung ermöglichen.
- **Musterlösung** führt direkt zur passenden Aufgabe oder Teilaufgabe. Aufgaben und Teilaufgaben genau wie im Arbeitsblatt nummerieren: Hauptaufgaben mit Zahlen; Buchstaben nur für Teilaufgaben. Direkteinstiege zur richtigen Aufgabe verwenden, wenn eine Lösungsseite mehrere Aufgaben enthält.
- Die Vorlage nutzt einen ruhigen hellgrau-blauen Seitenhintergrund `#f1f4f7`, dunkle Schrift `#172940`, Dunkelblau `#163856`, weiße Karten und dezente blau-graue Ränder. Systemschrift ohne Serifen, ungefähr 17 px mit gutem Zeilenabstand; Überschriften deutlich, aber nicht übergroß. Vermeide dekorative Elemente, die vom Lernen ablenken.

**Einzelne Musterlösung: Darstellung und Bedienung**

- Oben steht ein gut sichtbarer Button **„← Übersicht“**, daneben der fachliche Titel und bei Bedarf die Auswahl der Aufgaben oder Teilaufgaben. Der gewählte Fall ist optisch erkennbar. Der Home-Button muss lokal und nach einer eventuell beauftragten Veröffentlichung zur jeweiligen Übersicht führen.
- Pro Aufgabe die **originale Aufgabenzeichnung aus der Übungsserie** oder eine präzise, mit ihr übereinstimmende Nachzeichnung zeigen: gleiche Perspektive, Anordnung, Polung, Beschriftung, Punkt-/Kreuzsymbole und vorgegebene Pfeile. Bei Fotos die tatsächlichen Versuchsbilder und ablesbaren Anzeigen verwenden. Nicht durch eine ähnlich aussehende, aber sachlich andere Zeichnung ersetzen.
- Bei einer Herleitung können links Ausgangsbild bzw. Aufgabenabbildung und rechts eine erklärende Ansicht stehen, ggf. ein sinnvoll vergrößerter Ausschnitt oder eine andere räumliche Perspektive. Auf kleinen Bildschirmen untereinander anordnen. Das rechte Bild soll den konkreten Lernschritt erklären, nicht lediglich das linke wiederholen. Wenn es den roten Erklärungskasten nur doppelt, die Aufgabenzeichnung stattdessen allein zentriert darstellen.
- Erklärungen in fachlich und didaktisch sinnvolle Schritte zerlegen: zuerst Ausgangslage und gegebene Größen; danach einzelne Denkschritte; erst am Ende die gesuchte Richtung, Größe oder Schlussfolgerung. In einer Umkehraufgabe von der vorgegebenen Größe ausgehen und die gesuchte Richtung erst danach ableiten. Keine Lösung vorzeitig einblenden.
- Unter den Ansichten eine **anklickbare Schrittleiste** platzieren. Jeder Schritt ist eine echte Schaltfläche, der aktuelle Schritt ist farbig markiert und für assistive Technik bezeichnet. Ein Klick springt direkt zum entsprechenden Schritt. Die Markierung und der sichtbare Inhalt müssen übereinstimmen.
- Darunter steht eine gut lesbare **rote Erklärungskiste**: hellroter Hintergrund `#fff2f2`, ca. 2 px roter Rand `#c83d42`, abgerundete Ecken, dunkelrote Schrift `#632126`. Der Text erklärt den gerade sichtbaren Schritt in knappen, vollständigen Sätzen und wird beim Schrittwechsel aktualisiert.
- Seitliche **‹ / ›-Pfeile** und horizontale Wischgesten wechseln zwischen den Schritten; auf eine zusätzliche Leiste mit Neustart, Zurück, Weiter und Abspielen verzichten. Die Navigation bleibt innerhalb der gewählten Aufgabe; ein Aufgabenwechsel erfolgt ausdrücklich über die Aufgabenauswahl. Anfang und Ende korrekt deaktivieren. Tastaturbedienung und sichtbaren Fokus ermöglichen; reduzierte Bewegung berücksichtigen.
- Nutze für Grafiken und Pfeile gut lesbare Farben mit konsistenter Legende, zum Beispiel Grün für Elektronenbewegung, Blau für Magnetfeld und Rot für Kraft. Pfeilspitzen müssen gerade auch auf gekrümmten Linien klar erkennbar sein. Pfeile liegen auf dem zugehörigen Draht bzw. der Feldlinie, folgen ihrer Krümmung und zeigen die fachlich korrekte Richtung. Die Farben allein dürfen die Bedeutung nicht tragen.
- Räumliche Zusammenhänge müssen räumlich stimmen: Vorder- und Rückseiten, verdeckte Drahtstücke, undurchsichtige Körper und die Blickrichtung beachten. Eine reine Drehung in der Zeichenebene ersetzt keine Drehung in die Tiefe. Größen- und Feldüberlagerungen gegebenenfalls durch nachvollziehbar dichtere Feldlinien erläutern, ohne sprunghaft ihre Lage zu ändern.
- Hände nur einsetzen, wenn ihre anatomische Form, Perspektive und Fingerzuordnung zur tatsächlichen Regel passen. Vorhandene vom Nutzer bestätigte Hände bzw. Fotos als Vorlage verwenden. Wenn die Handstellung unklar oder falsch ist, vorläufig klare Richtungspfeile ohne Hand zeigen und die offene Stelle benennen; keine unpassende Hand als Lösung ausgeben. Bei neuen Bildwünschen Freigabe und vorhandene Bildvorlagen beachten.
- Nicht jede Lösung benötigt eine Animation: Bei einfachen Vergleichen reichen Originalfotos, die vorgegebenen oder gemessenen Ergebnisse und ein präziser Antwortsatz mit Begründung. Kein unnötiges künstliches Schrittschema erzeugen.

**Fachliche und technische Prüfung**

- Vor der Gestaltung eine kleine Zuordnung der Aufgaben zu Ergebnissen und Erklärschritten anlegen. Einheiten, Pole, Vorzeichen, Perspektiven, Richtungspfeile und Operatoren anhand der tatsächlichen Vorlage prüfen. Annahmen und unsichere Stellen offen kennzeichnen. Fachliche Korrektheit nicht aus einer früheren Animation ableiten, wenn diese nicht geprüft wurde.
- Prüfe bei jeder Aufgabe Ausgangslage, alle Schritte, Umkehraufgaben, Aufgabenwechsel, anklickbare Schrittleiste, seitliche Pfeile, Wischgesten, Schrittgrenzen und Rückweg zur Übersicht. Bilder, Links und direkte Einstiege lokal testen. Das Layout bei normaler Bildschirmgröße und auf schmalem Bildschirm visuell kontrollieren; wenn Browserzugriff nicht möglich ist, die Grenze ausdrücklich melden.
- Schüleraufgaben, Hilfen und Musterlösungen auf übereinstimmende Nummerierung und Inhalt vergleichen. Vorbehaltene Testaufgaben oder deren Lösungen nicht versehentlich als öffentliche Lernhilfe bereitstellen. Bereits freigegebene Darstellungen und Aufgabenstellungen erhalten, sofern kein Änderungsauftrag vorliegt.
- Lokale und öffentliche Fassungen sauber unterscheiden. Bilder lokal einbetten oder mit funktionierenden relativen Pfaden bereitstellen; Lizenz und Herkunft berücksichtigen. Keine Zugangsdaten einbetten. GitHub-Veröffentlichung nur bei entsprechender Nutzeranweisung; dann vollständige Dateien und benötigte Ressourcen übertragen, PDF und Links prüfen und die öffentliche Seite nach dem Deployment kontrollieren.
- Bei längerer Arbeit `Weiterarbeit.md` im Projektordner aktualisieren: bestätigte Entscheidungen, Dateien, Prüfungen, konkrete offene Punkte sowie lokaler und veröffentlichter Stand. Technische Tests und tatsächliche Sichtprüfung nicht verwechseln.

**Ergebnis:** Erstelle die angefragten Dateien und zeige mir die lokale Übersicht. Berichte knapp, welche Aufgaben fertig sind, was geprüft wurde und welche fachlichen oder visuellen Punkte noch offen sind.

---

## Aktueller Hinweis zu dieser Physik-Lerntheke

Stand: Die Musterlösung zu Blatt 2, Aufgabe 3, wurde an den Übergang von der Leiterschleife zur Spule angepasst. Die frühere Aufgabe zu gleich- und gegensinnigem Stromumlauf war für den Test vorgesehen und zuvor öffentlich sichtbar; frühere GitHub-Versionen können sie weiterhin enthalten. Die Darstellung der Hände bei Blatt 5, 1c–1f, ist bewusst entfernt; dort sind derzeit Richtungspfeile vorgesehen. Aktuelle Bestätigungen und Änderungen gehen älteren Einträgen in `Weiterarbeit.md` vor.
