![AI.duino](http://www.nikolairadke.de/aiduino/aiduino_back.png)
# 🤖 AI.duino - KI-Assistent für die Arduino IDE 2.X

AI.duino integriert **Claude, ChatGPT, Gemini, Mistral, Perplexity, Cohere, Croq, Vertex, Hugging Face** und **Claude Code, Codex CLI und Ollama** 
direkt in die Arduino IDE für intelligente Code-Unterstützung. AI.duino läuft auch mit VS Code. Bitte immer die neueste Version verwenden, um lästigen Bugs zu entgehen.  

## Features

### Unterstützte Sprachen
Das Plugin verwendet die in den IDE Einstellungen ausgewählte Sprache. Unterstützt werden:  
**bg, bs, cs, da, de, el, en, es, et, fi, fr, hr, hu, is, it, ja, ko, lt, lv, mk, mt, nl, no, pl, pt, ro, sk, sl, sq, sr, sv, tr, uk, zh**.    
Mehr Sprachen werden folgen. Nein, ich spreche nicht alle diese Sprachen. Die Sprachdateien wurden von Claude Opus 4.1 erstellt. Eigene Sprachen können leicht ergänzt werden, einfach eine entprechende xx.json im Order ```locales/``` erstellen.

### Code-Optimierung
Wandelt blockierenden Code in non-blocking Varianten um. Beispiel: `delay()` wird durch `millis()`-basierte Implementierungen ersetzt.

### Code-Erklärung
Erklärt komplexe Arduino-Befehle und Hardware-Register in verständlichem Deutsch.

### Automatische Dokumentation
Fügt sinnvolle Kommentare zu bestehendem Code hinzu.

### Fehleranalyse
Erklärt Compiler-Fehlermeldungen und bietet konkrete Lösungsvorschläge. 
Bei der Nutzung kopierst du die Fehlermeldung aus dem Arduino-Ausgabefenster.

### Direkte KI Frage
Beantwortet eine Frage mit oder ohne markiertem Code. Kontext-bezogenes Weiterfragen ist möglich.

### Debug-Unterstützung
- Analyse von Serial Monitor Ausgaben
- Hardware-Diagnose bei typischen Problemen
- Timing-Analyse

### KI Chat
Mehrfache Chats wie im Browser, nur in die IDE integriert. Der Anbieter kann jederzeit im laufenden Chat gewechselt
werden. *(>= V2.0.0)*

### Auto-update
Die Providereinstellungen werden automatisch aktualisiert, sobald neue Verfügbar sind. Das geschieht wöchentlich.  

## Screenshots

![Screenshot 1](http://www.nikolairadke.de/aiduino/screenshot1_800.png)
![Screenshot 2](http://www.nikolairadke.de/aiduino/screenshot2_800.png)
![Screenshot 3](http://www.nikolairadke.de/aiduino/screenshot3_800.png)

## Installation

### Automatisch (empfohlen)

Es wird die VSIX-Datei *aiduino.vsix* im selben Ordner mit dem entsprechenden Installer benötigt. Der installer installiert das Plugin 
im Benutzerverzeichnis. Soll es im Programmverzeichnis installiert werden, siehe *Manuelle installation*. 
  
**Hinweis:** Wurde zuvor eine andere Version des Plugins im Arduino-Programmverzeichnis installiert, muss diese erst entfernt werden.  
  
#### Windows
```
install_aiduino_windows.bat als Administrator ausführen
```

#### Linux
```bash
chmod +x install_aiduino_linux.sh
./install_aiduino_linux.sh
```
#### macOS
```bash
chmod +x install_aiduino_macos.sh
./install_aiduino_macos.sh
```

### Manuelle Installation

Allen Dateien und Ordnern Leserechte geben. Kopiere den vorbereiteten Ordner `aiduino` in das Plugin-Verzeichnis der Arduino IDE:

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
├── icons/ 
├── extension/
│   ├── out/
│   │   ├── extension.js
│   │   ├── core/
│   │   ├── utils/
│   │   ├── features/
│   │   ├── localProviders/
|   |   |   ├── httpProviders/
|   |   |   └── processProviders/
│   │   ├── config/
|   |   |   └── panels/
│   ├── locales/
|   └── package.json
└── extension.vsixmanifest
```

## Verwendung

1. Code in der Arduino IDE markieren
2. Rechtsklick → `AI.duino` → Gewünschte Funktion im Menü oben auswählen
* `Strg+Shift+C` (Windows/Linux) oder `Cmd+Shift+C` (Mac) 
* Den `AI.duino`-button unten drücken
* Den AI-Button der Sidebar drücken

### Fehler erklären
1. Code kompilieren und Fehlermeldung im Ausgabefenster finden
2. Cursor in die Nähe des Fehlers setzen
3. "Fehler erklären" aufrufen
4. Fehlermeldung (rote Zeile mit "error:") ins Eingabefeld kopieren

## API Keys

AI.duino kommuniziert mit den KIs über deren APIs. Es ist unmöglich, auf das Webinterface zuzugreifen,
daher ist ein API key zwingend **notwendig**. Wer bereits einen monatlich bezahlten Account hat,
benötigt (*uff*) ebenfalls einen zustätzlichen Key für etwa **5$**, was aber wirklich sehr lange reicht.  
  
Zum Testen eignen sich **Groq** und **Gemini**: Sie bieten ein freies Kontingent zur API-Nutzung **gratis**.  
  
Benötigt wird ein API Key von:
- Claude: https://console.anthropic.com
- ChatGPT: https://platform.openai.com
- Gemini: https://makersuite.google.com
- Mistral: https://console.mistral.ai (Ungetestet)
- Perplexity: https://www.perplexity.ai/settings/api (Ungetestet)
- Cohere: https://dashboard.cohere.ai (Ungetestet)
- Croq: https://console.groq.com/keys
- Vertex: https://console.cloud.google.com/vertex-ai (Ungetestet)
- Hugging Face: https://huggingface.co/settings/tokens (Ungetestet)

Die Schlüssel werden lokal gespeichert und nicht übertragen.

**Lokale Provider** brauchen keinen API Schlüssel. HTTP basierte Provider wie **Ollama** werden automatisch erkannt, prozessbasierte Provider wie **Claude Code** brauchen nur den Pfad zum Binary. Beispiel: Mit *which claude* (Linux/macOS) oder *where claude* 
den Pfad anzeigen lassen und in das AI.duino-Dialogfeld kopieren, wenn Claude Code ausgewählt wird.   

Unterstützt werden:
- Claude Code (Claude Plan Pro): https://www.claude.com/pricing
- Codex CLI (ChatGPT Plus): https://chatgpt.com/#pricing (Ungetestet)  
- Ollama: https://ollama.com/


## Mitmachen
Das wäre schön, es gibt einiges zu tun: [hier](Mitmachen)  