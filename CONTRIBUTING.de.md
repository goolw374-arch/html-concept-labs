# Mitmachen

> Hier wird **offen gemeinsam gebaut**: Die vorhandenen Experimente sind nicht das Ende, und das Repository gehört nicht nur der Gründerin bzw. dem Gründer. Wenn du ein Konzept klarer erklären, eine Interaktion besser gestalten oder einen Tippfehler melden kannst — **schon eine Idee oder ein Hinweis zählt**.

## Wie du mithelfen kannst

| Art der Mithilfe | Passt zu | So geht's |
|---|---|---|
| **Eine Konzeptidee vorschlagen** | Allen | Ein [Issue](https://github.com/goolw374-arch/html-concept-labs/issues/new) öffnen und in ein, zwei Sätzen schreiben: „welches Konzept + warum es jetzt schwer ist + wie es sich bewegen könnte“ |
| **Fehler melden und Verbesserungen vorschlagen** | Alle, die das Fach gelernt haben | Falsche Formel, falsche Schlussfolgerung, hakelige Interaktion, auf dem Handy unbrauchbar — Issue öffnen oder direkt PR schicken |
| **Bestehende Experimente verbessern** | Frontend / Design / Lehrende | Bediengefühl, Optik, Barrierefreiheit, Leistung, Offline-Nutzung, mehr Voreinstellungen und Gegenbeispiele, zusätzliche Herleitungen … |
| **Ein neues Experiment beitragen** | Alle | Nach den vier Schritten unten eine einzelne HTML-Datei einreichen und der erste Botschafter eines Fachs werden |
| **Weitergeben und im Unterricht nutzen** | Lehrende / Tutorinnen / Studierende | In Vorlesung, Wiederholung oder Lerngruppe einsetzen und uns sagen, „welches Konzept nicht klar wurde“ |

**Kein Code? Überhaupt kein Problem.** Ein Konzept verständlich erklären, ein Gegenbeispiel finden, einen Fehler melden, eine Anleitung übersetzen — alles ist ein echter Beitrag.

## Laufend verbessern: Bestehende Experimente sind offen für Änderungen

Die 8 bestehenden Experimente können an vielen Stellen noch besser werden — melde dich gern für eine Aufgabe:

- **Didaktik**: mehr Voreinstellungen und Gegenbeispiele; „Probier es aus / Denk darüber nach“-Impulse; anschauliche Erklärungen von Sätzen
- **Erlebnis**: Touch auf dem Handy, Tastaturbedienung und ARIA-Barrierefreiheit, Dunkelmodus, Leistung auf schwacher Hardware, Projektionsmodus für den Hörsaal
- **Technik**: Abhängigkeiten aktualisieren, Dateigröße verkleinern, optionale CDN-Abhängigkeiten mit Offline-Fallback versehen, klarere Code-Kommentare
- **Teilen**: teilbare Links zum aktuellen Zustand, Export als Bild oder GIF, mehrsprachige Oberfläche

> Kleine Änderungen: einfach PR öffnen. Große Änderungen (Refactoring, Bibliothekswechsel, Umbau der Ordnerstruktur): erst ein Issue öffnen und besprechen, damit Arbeit nicht doppelt gemacht wird.

## Neues Experiment beitragen: vier Schritte

1. Dieses Repository **forken** und lokal klonen;
2. **Ordner anlegen**: im Wurzelverzeichnis einen Themenordner mit kleingeschriebenem englischem Namen und Bindestrichen anlegen (z. B. `thermodynamics/`, `game-theory/`, `linear-algebra/`); Dateinamen gut lesbar wählen, bei Reihen mit Nummernpräfix wie `01-极限与连续.html`. Lege außerdem eine `README.md` als ausführliche Themenbeschreibung in diesen Ordner — das Format findest du in [`convex-optimization/README.md`](./convex-optimization/README.md);
3. **Experiment schreiben + eintragen**: eine einzelne HTML-Datei (CSS / JS inline) ablegen, im Wurzel-`index.html` eine Karte ergänzen und in der `README.md` des Themenordners eine Zeile hinzufügen (der Abschnitt „Was aktuell drin ist“ im Wurzel-README ist nur ein kurzer Überblick; bei einem neuen Thema dort einen Satz Übersicht und einen Link ergänzen);
4. **PR öffnen**: Titel z. B. `feat(物理): Interaktive Fourier-Demo`; in der Beschreibung Konzept, Bedienung und Screenshots (ein GIF ist noch besser) erklären.

**Kein Git-Erlebnis?** Kein Problem — du kannst die HTML-Datei oder einen Cloud-Link auch direkt in ein [Issue](https://github.com/goolw374-arch/html-concept-labs/issues/new) posten; die Pflegeperson führt es zusammen und nennt deinen Namen.

<a id="checklist"></a>

## Aufnahmekriterien (Selbstcheck vor dem Einreichen)

- [ ] **Einzelne Datei**: Doppelklick auf die `.html` öffnet sie; CSS / JS vollständig inline
- [ ] **Abhängigkeitsfrei zuerst**: keine externen Bibliotheken; wenn CDN wirklich nötig, nur jsDelivr, und im README vermerken
- [ ] **Zum Anfassen**: mindestens eine Interaktion per Ziehen / Schieberegler / Klick mit sofortiger Rückmeldung
- [ ] **Richtig erklärt**: korrekte Aussage, mit Definition, Bild und ein bis zwei Gegenbeispielen oder Sonderfällen
- [ ] **In 10 Sekunden loslegen**: sofort klar, was zu tun ist; je ein Satz „Probier es aus“ und „Denk darüber nach“
- [ ] **Auf dem Handy nutzbar**: responsives Layout, per Touch bedienbar
- [ ] **Lesbare Oberfläche**: saubere Typografie, mathematische Schreibweise nach Konvention (Oberfläche auf Chinesisch)
- [ ] **Offline nutzbar**: über `file://` fehlerfrei zu öffnen (keine lokalen Dateien per fetch lesen)
- [ ] **Sauber und rechtmäßig**: keine persönlichen Daten, Kontodaten oder unerlaubt verwendeten urheberrechtlich geschützten Materialien
- [ ] **Klare PR-Beschreibung**: Konzept, Bedienung, wenn möglich mit Screenshot

## Wer das Projekt pflegt

- Gegründet und derzeit gepflegt von **[@goolw374-arch](https://github.com/goolw374-arch)**.
- **Kontakt zum Gründer**: E-Mail [3201344892@qq.com](mailto:3201344892@qq.com) · QQ **3201344892** (bitte bei der Freundschaftsanfrage „Concept Labs“ dazuschreiben). Kooperation, Vorschläge, Ideen — oder einfach ein Gespräch über ein Konzept sind willkommen.
- **Weitere Pflegepersonen willkommen**: Wer dauerhaft zu einem Fach beiträgt, kann sich im Issue als Co-Maintainer dieses Themas melden; Beitragende eines neuen Themas sind standardmäßig dessen erste Pflegeperson.

---

<a id="credits"></a>

# Mitwirkende und Danksagung

- **Die 8 Experimente zur konvexen Optimierung**: stammen aus privaten Prüfungsvorbereitungsmaterialien und sind bytegleich mit den Originaldateien (SHA-256-geprüft), unverändert.
- **Alle, die über Issue / PR mitmachen**: eure Namen kommen hierher — hinterlasst in eurem PR gern euren GitHub-Namen und das Konzept, das ihr zeigen wollt.

> Wenn du hier ein Konzept verstanden hast — gib einen **Star ⭐** und teile das Repository mit jemandem, der gerade von einem Konzept gequält wird;
> oder mache aus dem „schwersten Konzept, das du erklären kannst“ in deinem Kopf die nächste Demo.
> **Damit mehr Konzepte gesehen, angefasst und erinnert werden.**

---

[← Zurück zur README](README.de.md)
