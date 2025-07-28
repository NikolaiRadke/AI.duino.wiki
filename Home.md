
# 🤖 AI.duino - KI-Assistent für Arduino IDE

AI.duino integriert Claude und ChatGPT direkt in die Arduino IDE für intelligente Code-Unterstützung.

## Features

### Code-Optimierung
Wandelt blockierenden Code in non-blocking Varianten um. Beispiel: `delay()` wird durch `millis()`-basierte Implementierungen ersetzt.

### Code-Erklärung
Erklärt komplexe Arduino-Befehle und Hardware-Register in verständlichem Deutsch.

### Automatische Dokumentation
Fügt sinnvolle Kommentare zu bestehendem Code hinzu.

### Fehleranalyse
Erklärt Compiler-Fehlermeldungen und bietet konkrete Lösungsvorschläge. 
Bei der Nutzung kopierst du die Fehlermeldung aus dem Arduino-Ausgabefenster.

### Debug-Unterstützung
- Analyse von Serial Monitor Ausgaben
- Hardware-Diagnose bei typischen Problemen
- Timing-Analyse

## Installation

### Automatisch (empfohlen)

#### Windows
```
install_aiduino.bat als Administrator ausführen
```

#### Linux/macOS
```bash
chmod +x install_aiduino.sh
./install_aiduino.sh
```

### Manuell

Kopiere den vorbereiteten `aiduino` Ordner in das Plugin-Verzeichnis der Arduino IDE:

#### Windows
```
C:\Program Files\Arduino IDE\resources\app\plugins\
```

#### macOS
```
/Applications/Arduino IDE.app/Contents/Resources/app/plugins/
```

#### Linux
```
/usr/share/arduino/resources/app/plugins/
# oder
~/.local/share/arduino-ide/resources/app/plugins/
```

Der `aiduino` Ordner muss folgende Struktur haben:
```
aiduino/
├── extension/
│   ├── package.json
│   └── out/
│       └── extension.js
├── extension.vsixmanifest
└── LICENSE
```

## Verwendung

1. Code in der Arduino IDE markieren
2. Rechtsklick → `AI.duino` → Gewünschte Funktion
3. Alternativ: `Strg+Shift+C` (Windows/Linux) oder `Cmd+Shift+C` (Mac)

### Fehler erklären
1. Code kompilieren und Fehlermeldung im Ausgabefenster finden
2. Cursor in die Nähe des Fehlers setzen
3. "Fehler erklären" aufrufen
4. Fehlermeldung (rote Zeile mit "error:") ins Eingabefeld kopieren

## API Keys

Benötigt wird ein API Key von:
- Claude: https://console.anthropic.com/api-keys
- ChatGPT: https://platform.openai.com/api-keys

Der Key wird lokal gespeichert und nicht übertragen.

## Beispiel

**Original:**
```cpp
void loop() {
  digitalWrite(13, HIGH);
  delay(1000);
  digitalWrite(13, LOW);
  delay(1000);
}
```

**Optimiert:**
```cpp
unsigned long previousMillis = 0;
const long interval = 1000;
bool ledState = false;

void loop() {
  unsigned long currentMillis = millis();
  
  if (currentMillis - previousMillis >= interval) {
    previousMillis = currentMillis;
    ledState = !ledState;
    digitalWrite(13, ledState);
  }
}
```

## Lizenz

Apache License 2.0

---

Entwickelt von Monster Maker