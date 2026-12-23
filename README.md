# TimerTimer8

Eine Unterrichts-Eieruhr für das iPad: **rote Arbeitszeit, danach grüne Auszeit**.
Die Lehrkraft kann die Auszeit jederzeit spontan verlängern oder kürzen, zum Beispiel wenn ein Schüler gut oder gar nicht arbeitet.

**App öffnen:** https://walteroelf.github.io/TimerTimer8/

Weiterentwicklung von [TimerTimer7](https://github.com/Walteroelf/TimerTimer7). TimerTimer7 bleibt unverändert.

---

## Die drei Grundregeln

1. **Die Auszeit lässt sich immer verstellen, auch während der Timer läuft.** Das ist das Kernstück des Timers.
2. **Das Ende der Stunde ist fest.** Es lässt sich nur einstellen, solange der Timer pausiert ist. Plus und Minus verschieben nur das Verhältnis von Arbeitszeit zu Auszeit, das Ende bleibt immer gleich.
3. **Das Ende ist nach dem Start eine feste Uhrzeit** (wie die Pausenglocke), siehe „Pause“ unten.

---

## Bedienung

### Einstellen (Timer steht)
- **Blauer Griff:** Ende der Stunde, also die Gesamtzeit (bis 119 Minuten). Bis 60 Minuten läuft die Zeit auf dem äußeren Ring, darüber zusätzlich auf dem inneren Ring.
- **Schwarzer Griff:** Grenze zwischen Arbeitszeit und Auszeit.
- **Zielzeit:** In der Mitte stehen die Gesamtzeit und die Uhrzeit, zu der der Timer endet.
- **Tippschutz:** Ein Tipp auf die Zeitanzeige in der Mitte verstellt nichts.

### Knöpfe unter der Scheibe
| Knopf | Funktion | Sichtbar |
|---|---|---|
| ▶ / ❚❚ | Start / Pause | immer |
| ↺ | Zurücksetzen auf 45 min, davon 10 min Auszeit (mit Rückfrage, wenn gerade eine Runde läuft) | nur wenn der Timer steht |
| 🔊 | Ton an/aus (aus = orange). Stumm gilt für alle Töne und die Vibration, die Anzeigen bleiben. | nur wenn der Timer steht |
| QR | Lehrer-iPad verbinden (siehe unten) | nur wenn der Timer steht |
| i | Bedienungsanleitung für Lehrkräfte direkt in der App | nur wenn der Timer steht |

Solange der Timer läuft, sieht er so schlicht wie möglich aus: nur Scheibe, Start/Pause und die Auszeit-Tasten.

### Auszeit + / − (rechts bzw. unten)
- **+** verlängert die Auszeit um 1 Minute, die Arbeitszeit wird entsprechend kürzer.
- **−** kürzt die Auszeit um 1 Minute, die Arbeitszeit wird länger.
- **Ende bleibt fest:** Das funktioniert jederzeit, − auch während die Auszeit schon läuft. Das Ende bleibt dabei immer gleich, deshalb kann + eine schon laufende Auszeit nicht mehr verlängern.
- **Nur für diese Runde:** Änderungen an Auszeit oder Ende während einer Runde gelten nur für diese Runde. Die nächste beginnt wieder mit der Grundeinstellung.
- **Grünes Feld:** Es zeigt die Auszeit-Minuten, die noch kommen.
- **Rückmeldung für den Schüler:** Groß erscheint „+1“ oder „−1“ auf der Scheibe, schnelle Folgedrücke werden zusammengezählt (z. B. „−3“). Dazu gibt es einen eigenen kurzen Ton. Bei + fliegt außerdem ein Stern ins grüne Feld.

### Pause: das Ende verschiebt sich nicht

Mit dem Start steht das Ende als **feste Uhrzeit** fest (z. B. 12:00). Eine Pause verschiebt es nicht:
- **Die Uhr läuft im Hintergrund weiter.** Die Anzeige zählt auch in der Pause herunter.
- **Nach dem Fortsetzen ist weniger Zeit übrig.** Die Pausenzeit geht von der **Arbeitszeit** ab, die **Auszeit bleibt unverändert**. Pausieren bringt dem Schüler also keinen Vorteil.
- **Signale:** In der Pause gibt es keine Töne. Hat sich die Phase in der Pause geändert, kommt beim Fortsetzen der Gong der aktuellen Phase.
- **Ende der Stunde in der Pause:** Zeigt die Uhr „FERTIG“.
- **Ende ändern:** Bei pausiertem Timer lässt sich das Ende mit dem blauen Punkt wie bisher neu setzen („Minuten ab jetzt“). Das ist dann die neue feste Uhrzeit.
- **Auf dem Lehrer-iPad** steht, wie oft und wie lange pausiert wurde („Pausiert: 2×, zusammen 3:20 min“). Pausiert jemand am Schüler-iPad, erscheint dort ein Hinweis mit Ton und Vibration. Pausierst du selbst vom Lehrer-iPad aus, bleibt der Hinweis aus.
- **Neu laden stoppt die Uhr nicht:** Wird die App neu geladen oder neu gestartet, läuft die Runde mit derselben Endzeit weiter, auch die Pausen bleiben gezählt.
- Vor dem ersten Start zeigt der Timer die Zielzeit „wenn jetzt gestartet“.

### Signale während des Laufs
| Zeitpunkt | Signal |
|---|---|
| 1 Minute vor Ende der Arbeitszeit | sanfter Doppelton, grüner Bogen pulsiert |
| Beginn der Auszeit | Gong, große Einblendung **AUSZEIT!** |
| 1 Minute vor Ende der Auszeit | sanfter Doppelton, grüner Bogen pulsiert |
| Ende | dreifacher Gong, große Einblendung **FERTIG!** |

Das Display bleibt an, solange der Timer läuft, ein Lehrer-iPad verbunden ist oder das Gerät gesperrt ist.

---

## Fernsteuerung mit dem Lehrer-iPad (QR-Code)

So verstellst du die Auszeit vom eigenen iPad aus, ohne zum Schüler-iPad zu gehen.

1. **Schüler-iPad:** Bei stehendem Timer auf den **QR-Knopf** tippen.
2. **Lehrer-iPad:** Den QR-Code mit der normalen **Kamera** scannen und den Link öffnen. Es erscheint die Lehrer-Steuerung.
3. Oben steht dann „Verbunden“. Auf dem Schüler-iPad steht „Lehrer-iPad verbunden ✓“, und bei stehendem Timer leuchtet oben links ein kleiner grüner Punkt.
4. Auf dem Schüler-iPad mit **Fertig** das Fenster schließen.

**Was die Lehrer-Steuerung kann:**

*Immer:*
- den Timer des Schülers live sehen, auf **derselben Scheibe** wie am Schüler-iPad, dazu Auszeit-Minuten, Ende und die **Pausen** der Runde
- **− Auszeit / + Auszeit** auslösen; auf dem Schüler-iPad erscheinen dann „±1“, Ton und Stern
- **Start / Pause** auslösen
- **Ton** am Schüler-iPad an- oder ausschalten
- **Bedienung sperren / entsperren** (siehe unten)
- **Verbindung aufheben** (siehe unten)

*Nur wenn der Timer pausiert ist oder steht (Grundregel 2):*
- **Grundeinstellung mit den Griffen auf der Scheibe**, genau wie am Schüler-iPad: blauer Griff = Stundenende, schwarzer Griff = Beginn der Auszeit. Das Schüler-iPad übernimmt jede Änderung sofort.
- **↺ Zurücksetzen** auf 45 Minuten mit 10 Minuten Auszeit, mit Rückfrage

Läuft der Timer, blendet die Lehrer-Seite diese Einstellungen aus. Das Schüler-iPad würde solche Befehle dann auch ablehnen.

### Schüler-iPad sperren (Schutz vor Manipulation)

Auf der Lehrer-Seite unter **Schüler-iPad → 🔒 Bedienung sperren**:
- Das Schüler-iPad zeigt dann **nur noch den Timer**: keine Knöpfe, keine +/−-Tasten, keine Griffe. Berührungen bewirken nichts.
- **Bedient wird nur noch vom Lehrer-iPad**, auch die Auszeit-Änderungen. Auf dem Schüler-iPad erscheinen weiterhin „±1“, Ton und Stern.
- Die Sperre **bleibt bestehen**, auch wenn das Schüler-iPad neu geladen oder die App neu gestartet wird.
- **🔓 Bedienung entsperren** auf der Lehrer-Seite hebt die Sperre auf.
- **Notfall**, wenn die Verbindung weg ist: Auf dem Schüler-iPad oben rechts das kleine **Schloss** antippen und den **4-stelligen Notfall-Code** eingeben. Der Code steht nur auf der Lehrer-Seite, bleibt dort auch ohne Verbindung sichtbar und ist bei jeder Sperre neu.

### Noch sicherer: „Geführter Zugriff“ von iPadOS

Die Sperre wirkt nur innerhalb des Timers. Damit ein Schüler den Timer auch nicht verlassen oder schließen kann:

1. **Einmal einrichten:** Auf dem Schüler-iPad **Einstellungen → Bedienungshilfen → Geführter Zugriff** einschalten. Unter **„Code-Einstellungen“** einen eigenen Code festlegen.
2. **Starten:** Den Timer öffnen, die **obere Taste dreimal schnell drücken** (bei iPads mit Home-Taste: die Home-Taste) und oben rechts **„Starten“** tippen.
3. **Beenden:** Wieder dreimal drücken, Code eingeben, **„Beenden“** tippen.

Die Anleitung steht auch in der App hinter dem **i**-Knopf.

### Verbindung aufheben

Auf der Lehrer-Seite unter **Schüler-iPad → Verbindung aufheben** (mit Rückfrage):
- **Lehrer-Seite:** Sie trennt sich und verbindet sich nicht mehr automatisch neu.
- **Schüler-iPad:** Es wird **entsperrt** und beendet seine Fernsteuerung. Der Timer selbst läuft unverändert weiter.
- **Neu verbinden:** Auf dem Schüler-iPad wieder den QR-Knopf antippen und den Code erneut scannen. Der QR-Code bleibt derselbe, solange du dort nicht auf „Neuer Code“ tippst.

**Gut zu wissen:**
- **Das Schüler-iPad bleibt der eigentliche Timer.** Bricht die Verbindung ab, läuft es normal weiter. Die Lehrer-Seite verbindet sich automatisch neu.
- **Der Code bleibt gleich**, auch wenn das Schüler-iPad neu geladen wird. Die Lehrer-Seite kann also offen bleiben.
- **Nur ein Lehrer-iPad darf steuern.** Das erste Lehrer-iPad, das sich verbindet, ist fest gekoppelt. Andere Geräte werden abgewiesen, auch wenn jemand den QR-Code abfotografiert hat. Die Kopplung löst „Verbindung aufheben“ auf dem Lehrer-iPad oder „Neuer Code“ am Schüler-iPad.
- **Der Bildschirm des Schüler-iPads bleibt an**, solange ein Lehrer-iPad verbunden oder das Gerät gesperrt ist, auch bei pausiertem Timer. Sonst würde das iPad einschlafen und die Verbindung abreißen.
- **Der Bildschirm des Lehrer-iPads** bleibt an, solange die Lehrer-Seite offen und verbunden ist.
- **Neuer Code** erzeugt einen frischen QR-Code, damit ist der alte ungültig. **Fernsteuerung aus** beendet die Verbindung ganz.
- **Ohne QR-Code verbinden:** Öffne https://walteroelf.github.io/TimerTimer8/lehrer.html und gib den Code ein, der unter dem QR-Code steht.
- **Ton nach Neuladen:** Wurde das Schüler-iPad neu geladen, kommt der Ton erst wieder, wenn einmal jemand auf das Schüler-iPad getippt hat. Das verlangt iOS.

**Technik und Datenschutz:**
- **Ohne Fernsteuerung** nutzt der Timer keine fremden Dienste. Die App selbst wird über GitHub Pages geladen; GitHub sieht dabei wie jeder Webserver die IP-Adresse.
- **Mit Fernsteuerung** verbinden sich die beiden iPads möglichst direkt und verschlüsselt miteinander (WebRTC). Dafür werden diese kostenlosen öffentlichen Dienste benutzt:
  - **PeerJS-Vermittlung** (`0.peerjs.com`): bringt die beiden iPads über den Code zusammen. Sieht die IP-Adressen und den Code.
  - **Google-STUN-Server** (`stun.l.google.com`): hilft beim Aufbau der Direktverbindung. Sieht die IP-Adressen.
  - **PeerJS-Weiterleitung** (`eu-0.turn.peerjs.com`, `us-0.turn.peerjs.com`, einer davon dem Namen nach in den USA): Klappt keine Direktverbindung, können die verschlüsselten Daten darüber laufen.
- **Dauer:** Solange die Fernsteuerung eingeschaltet ist, meldet sich das Schüler-iPad bei jedem Öffnen der App bei PeerJS an. „Fernsteuerung aus“ oder „Verbindung aufheben“ beendet das.
- Übertragen werden nur Zeiten, Einstellungen, Tastendrücke, der Notfall-Code und eine zufällige Gerätekennung, keine Namen und keine Schülerdaten.
- Der Code ist zufällig erzeugt.
- Beide iPads brauchen Internet. Sperrt das Schul-WLAN Direktverbindungen zwischen Geräten, klappt die Fernsteuerung dort möglicherweise nicht. Der Timer selbst funktioniert trotzdem.

---

## Auf dem iPad installieren und offline nutzen

1. Die App in **Safari** öffnen: https://walteroelf.github.io/TimerTimer8/
2. **Teilen → „Zum Home-Bildschirm“** wählen.
3. Ab dann startet die App vom Home-Bildschirm auch **ohne Internet**. Nur die Fernsteuerung braucht Internet.

Mit Internet lädt die App automatisch die neueste Version.

**Hinweise:**
- Töne gibt es nur, wenn der Stummschalter bzw. „Stumm“ im Kontrollzentrum aus ist.
- Vibration unterstützt Safari auf iPhone und iPad nicht.

---

## Dateien

| Datei | Inhalt |
|---|---|
| `index.html` | der Timer (Schüler-iPad), alles in einer Datei |
| `lehrer.html` | die Lehrer-Steuerung für die Fernsteuerung |
| `sw.js` | Service Worker für die Offline-Nutzung |
| `manifest.json` | App-Angaben für den Home-Bildschirm |
| `timer-icon.png` | App-Symbol |
| `lib/` | Bibliotheken für Fernsteuerung und QR-Code |

Die Einstellungen (Gesamtzeit, Auszeit, Ton an/aus, Fernsteuerungs-Code), die laufende Runde und auf dem Lehrer-iPad der letzte Notfall-Code sowie die zufälligen Kennungen für die Kopplung werden nur lokal auf dem Gerät gespeichert.
