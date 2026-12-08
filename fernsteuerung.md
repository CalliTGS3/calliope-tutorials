# MakeCode-Anleitung: Calliope mini Fernsteuerung für einen Rover

In diesem Projekt baust du eine Fernsteuerung mit dem Calliope mini auf basis des Programmes Wasserwaage. Durch Neigen des Calliopes steuerst du Geschwindigkeit und Kurvenfahrten eines Rovers per Funk und siehst die Neigungsrichtung auf der LED-Matrix.

---

## 1. Vorbereitung: Neue Variablen anlegen

Erstelle in MakeCode unter der Kategorie **Variablen** folgende neue Variablen:
* `MaximaleGeschwindigkeit` (für die Höchstgeschwindigkeit)
* `Geschwindigkeit` (für das Grundtempo)
* `Bremse` und `MaximaleBremse` (für das Lenken)
* `MotorL` und `MotorR` (für die Werte der beiden Motoren)
* `Fahren` (zum Ein- und Ausschalten der Fahrt)

---

## 2. Start-Einstellungen (`beim Start`)

Im Start-Block legst du die Grundeinstellungen für den Funk und die Startwerte fest:
1. **Funkkanal einstellen:** Ziehe aus **Funk** den Block `Funk setze Gruppe` (wähle eine Zahl, die auch dein Rover nutzt).
2. **Startwerte setzen:** 
   * `setze MaximaleGeschwindigkeit auf 100`.
   * `setze MaximaleBremse auf 50` *(in Kurven wird das kurveninnere Rad um maximal 50 % abgebremst)*.
   * `setze Fahren auf falsch` *(aus **Logik**, damit der Rover beim Einschalten nicht sofort losfährt)*.

---

## 3. Ein-/Ausschalten über Taste A (`wenn Knopf A gedrückt`)

Damit du den Rover sicher starten und stoppen kannst, schaltest du die Variable `Fahren` per Knopfdruck um:
1. Hole den Block `wenn Knopf A gedrückt` aus **Eingabe**.
2. Setze darin die Variable `Fahren` auf ihr Gegenteil:
   * `setze Fahren auf nicht Fahren` *(den Block `nicht` findest du unter **Logik**)*.

---

## 4. Die Hauptschleife (`dauerhaft`)

Alle folgenden Schritte kommen nacheinander in den Block **`dauerhaft`**:

### Schritt A: Neigung auslesen & Punkt berechnen (Richtung umkehren)
Anders als bei einer Wasserwaage (wo die Luftblase nach oben wandert) soll der LED-Punkt genau dorthin wandern, wohin du den Calliope neigst.
1. `setze LageX auf Drehung (°) um die X Achse` *(aus **Eingabe**)*
2. `setze LageY auf Drehung (°) um die Y Achse`
3. **Anzeige berechnen (0 und 4 tauschen):** Nutze den Block `verteile ... von low ... high ... nach low ... high ...` aus **Mathematik**.
   * `setze PunktX auf verteile LageX von low MaximalerWinkel * -1 high MaximalerWinkel nach low 0 high 4` *(statt 4 nach 0 wie bei der Wasserwaage)*
   * `setze PunktY auf verteile LageY von low MaximalerWinkel * -1 high MaximalerWinkel nach low 0 high 4` *(statt 4 nach 0)*

### Schritt B: Grundgeschwindigkeit berechnen
Motoren benötigen Werte von **-100 %** (voll rückwärts) bis **+100 %** (voll vorwärts).
1. `setze Geschwindigkeit auf verteile LageY von low MaximalerWinkel * -1 high MaximalerWinkel nach low MaximaleGeschwindigkeit * -1 high MaximaleGeschwindigkeit`
2. **Vorzeichen umdrehen:** Wenn du den Calliope nach vorne neigst, liefert `LageY` negative Werte. Für „Vorwärts“ brauchst du aber positive Werte.
   * `setze Geschwindigkeit auf Geschwindigkeit * -1` *(Hinweis: Das überschreibt den alten Wert mit dem umgedrehten Vorzeichen).*

### Schritt C: Bremswert für die Kurven berechnen
Kurven entstehen, indem ein Rad langsamer dreht als das andere. Der Bremswert hängt von der aktuellen Geschwindigkeit und `MaximaleBremse` ab:
* `setze Bremse auf verteile LageX von low MaximalerWinkel * -1 high MaximalerWinkel nach low (-1 * (Betrag von Geschwindigkeit * MaximaleBremse / 100)) high (Betrag von Geschwindigkeit * MaximaleBremse / 100)`
* *(Tipp: Du kannst auch zuerst eine Hilfsvariable `MaxBremsWert = Betrag von (Geschwindigkeit) * MaximaleBremse / 100` berechnen und bei `low` als `-MaxBremsWert` sowie bei `high` als `MaxBremsWert` einsetzen – das macht die Blöcke übersichtlicher.)*

### Schritt D: Motorwerte für Links und Rechts bestimmen
Entscheide mit einer **`wenn ... dann ... ansonsten wenn ... ansonsten`**-Bedingung (aus **Logik**), in welche Richtung gelenkt wird:

1. **Fall 1: Linkskurve (`wenn LageX < 0`)**
   * *Vorwärts (`wenn Geschwindigkeit > 0`):* Das linke Rad wird abgebremst.
     * `setze MotorL auf Geschwindigkeit - Betrag von Bremse`
     * `setze MotorR auf Geschwindigkeit`
   * *Rückwärts (`ansonsten`):* Da `Geschwindigkeit` negativ ist (z. B. -80), wird der Bremswert **addiert**, um näher an 0 zu kommen (-80 + 30 = -50).
     * `setze MotorL auf Geschwindigkeit + Betrag von Bremse`
     * `setze MotorR auf Geschwindigkeit`

2. **Fall 2: Rechtskurve (`ansonsten wenn LageX > 0`)**
   * *Vorwärts (`wenn Geschwindigkeit > 0`):* Das rechte Rad wird abgebremst.
     * `setze MotorL auf Geschwindigkeit`
     * `setze MotorR auf Geschwindigkeit - Betrag von Bremse`
   * *Rückwärts (`ansonsten`):*
     * `setze MotorL auf Geschwindigkeit`
     * `setze MotorR auf Geschwindigkeit + Betrag von Bremse`

3. **Fall 3: Geradeaus (`ansonsten`)**
   * Beide Motoren laufen gleich schnell:
     * `setze MotorL auf Geschwindigkeit`
     * `setze MotorR auf Geschwindigkeit`

*(Hinweis: Den Block `Betrag von` findest du unter **Mathematik** im Dropdown-Menü des Blocks `Quadratwurzel`.)*

### Schritt E: LED-Anzeige & Daten per Funk senden
Zum Schluss der `dauerhaft`-Schleife zeigst du den Punkt an und schickst alle Daten an den Rover:
1. **LED-Matrix aktualisieren:**
   * `Bildschirminhalt löschen` *(aus **Grundlagen**)*
   * `zeichne x (PunktX) y (PunktY)` *(aus **LED**)*
2. **Per Funk senden** *(alle Blöcke aus **Funk**)*:
   * `Funk sende Wert "PunktX" = PunktX`
   * `Funk sende Wert "PunktY" = PunktY`
   * `Funk sende Wert "MotorL" = MotorL`
   * `Funk sende Wert "MotorR" = MotorR`
   * Für den Wahrheitswert `Fahren`: `wenn Fahren dann Funk sende Wert "Fahren" = 1 ansonsten Funk sende Wert "Fahren" = 0`
