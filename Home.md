![[AI.duino](http://www.nikolairadke.de/aiduino/aiduino_back_2.png)](http://www.nikolairadke.de/aiduino/aiduino_back_2.png)
# 🤖 AI.duino - KI-Assistent für die Arduino IDE 2.X

AI.duino integriert die API-Provider **Claude, ChatGPT, Gemini, Mistral, Perplexity, Cohere und Groq**, die Aggregator-Dienste **OpenRouter, Hugging Face, Fireworks und Together** und die lokalen Provider **LM Studio, Ollama** und jeden **OpenAI-kompatiblen Server** direkt in die Arduino IDE für intelligente Code-Unterstützung. AI.duino läuft auch mit VS Code. 
Bitte immer die neueste Version verwenden, um lästigen Bugs zu entgehen.  

Seit **V2.6.0** beherrscht AI.duino **Agentic Coding**: Anders als im normalen KI-Chat liest, ändert und schreibt die KI die Dateien deines Sketches direkt, ganz ohne Kopieren und Einfügen. Anschließend kompiliert AI.duino den Sketch und lässt Fehler von der KI selbst beheben. Unterstützt werden **Claude Code, Codex CLI, Mistral Vibe, OpenCode, Gemini CLI, Groq Code und Ollama Agentic**. Diese Provider brauchen zusätzlich installierte Software.  
  
**Hinweis:**  Groq ist nicht Grok! AI.duino ist Elon-frei!  

> [!IMPORTANT]
> **V2.8.0 ist das letzte Feature-Release.** AI.duino bekommt weiterhin Provider- und Modell-Updates, neue Funktionen gibt es aber nur noch im kleinen Bruder **[[Agentuino](https://github.com/NikolaiRadke/Agentuino)](https://github.com/NikolaiRadke/Agentuino)**: rein agentisch, mit Sketch-Projekten, serieller Ausgabe für den Agenten und Debugging mit [[ArduDebug](https://github.com/NikolaiRadke/ArduDebug)](https://github.com/NikolaiRadke/ArduDebug).

🆕 Was gibt's Neues?  
* **15.11.2026** Release **V2.8.0**, das letzte Feature-Release: eigene semantische Anker, ein Provider für OpenAI-kompatible lokale Server, ein schnellerer und sicherer agentischer Modus und aktuelle Modelle. Agentic Coding geht in [[Agentuino](https://github.com/NikolaiRadke/Agentuino)](https://github.com/NikolaiRadke/Agentuino) weiter.  
  -- Mehr Neuigkeiten gibt es im [[Newsblog](https://github.com/NikolaiRadke/AI.duino/blob/main/NEWS.md)](https://github.com/NikolaiRadke/AI.duino/blob/main/NEWS.md) (englisch).
## Features

### Unterstützte Sprachen
Das Plugin verwendet die in den IDE-Einstellungen ausgewählte Sprache. Ist es keine IDE-Sprache, kann sie im Plugin-Menü gewählt werden. Unterstützt werden:  
**bg, bs, cs, da, de, el, en, es, et, fi, fr, hr, hu, is, it, ja, ko, lt, lv, mk, mt, nl, no, pl, pt, ro, sk, sl, sq, sr, sv, tr, uk, zh**.    
Nein, ich spreche nicht alle diese Sprachen. Die Sprachdateien wurden von Claude Opus erstellt. Eigene Sprachen können leicht ergänzt werden, einfach eine entsprechende xx.json im Ordner ```locales/``` erstellen.

### Code-Optimierung
Wandelt z.B. blockierenden Code in non-blocking Varianten um. Beispiel: `delay()` wird durch `millis()`-basierte Implementierungen ersetzt.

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
Mehrfache Chats wie im Browser, nur in die IDE integriert mit history-basierter Persistenz. Es kann auch Datei-Kontext
verwendet werden. Alle Feature-Ausgaben können auch hier diskutiert werden.    

### Agentic Coding
Im Chat lässt sich der agentische Modus einschalten (zweiter Button von rechts). Dann arbeitet die KI direkt im Ordner deines Sketches:
* Verlangter Code landet sofort im Sketch, Fragen und Analysen ändern nichts.
* Nach jeder Änderung kompiliert AI.duino den Sketch und gibt Fehler an die KI zurück, bis zu drei Versuche. Danach stehen Flash- und RAM-Verbrauch im Chat, bei knappem RAM mit Warnung.
* Die KI lädt nie selbst auf das Board hoch und installiert Bibliotheken nur nach Rückfrage.
* Jeder Chat setzt seine eigene Sitzung beim Agenten fort, Rückfragen wie „Ja, bitte“ verstehen sich also.
* Ist die Anmeldung beim Agenten abgelaufen, öffnet „Im Terminal anmelden“ die Anmeldung im Terminal des Systems (≥ V2.8.0).

Serielle Ausgabe und Debugging durch den Agenten gibt es in [[Agentuino](https://github.com/NikolaiRadke/Agentuino)](https://github.com/NikolaiRadke/Agentuino).

### Semantische Anker
Kurze Vorgaben, die jeder Anfrage mitgegeben werden, zum Beispiel *Keine magischen Zahlen*, *Nicht-blockierender Code* oder *Texte im Flash (F())*. 
Sie werden unter **Prompts bearbeiten** ein- und ausgeschaltet. Dort lassen sich auch eigene Anker anlegen, bearbeiten und löschen (≥ V2.8.0).

### Eigene KI-Agenten
Die KI erledigt Aufgaben für dich, etwa eine Fehlerprüfung nach dem Kompilieren. Agenten können Build-Ausgaben sowie weitere interne und externe Dateien einbeziehen.

### Offline-Code-Analyse
Liefert einige Informationen über die aktuelle Datei, ganz ohne KI.

### Inline Completion
Die KI macht während der Eingabe Codevorschläge bei Schlüsselwörtern wie ``` Serial. ``` und in Kommentaren, die mit ':' 
enden.  
     
Beispiel: ``` // Lasse die LED dreimal blinken: ```. Anschließend *<Tab>* drücken, um den Vorschlag zu übernehmen. Es kann
ein anderer Provider für die Inline Completion festgelegt werden, empfohlen wird **Groq**, er ist kostenfrei und sehr schnell.

### Auto-Update
Die Provider-Einstellungen werden automatisch aktualisiert, sobald neue verfügbar sind. Geprüft wird wöchentlich. Ebenso wird
über neue AI.duino-Versionen informiert.    

## Screenshots (V2.6.1)

![[Screenshot 1](http://www.nikolairadke.de/aiduino/screenshot_1_2.png)](http://www.nikolairadke.de/aiduino/screenshot_1_2.png)
![[Screenshot 2](http://www.nikolairadke.de/aiduino/screenshot_2_2.png)](http://www.nikolairadke.de/aiduino/screenshot_2_2.png)
![[Screenshot 3](http://www.nikolairadke.de/aiduino/screenshot_3_2.png)](http://www.nikolairadke.de/aiduino/screenshot_3_2.png)

## Verwendung

1. Code in der Arduino IDE markieren
2. Rechtsklick → `AI.duino` → Gewünschte Funktion im Menü oben auswählen
* `Strg+Shift+C` (Windows/Linux) oder `Cmd+Shift+C` (Mac) 
* Den `AI.duino`-Button unten drücken
* Den AI-Button der Sidebar drücken

### Agentischer Modus
Im Chat den zweiten Button von rechts drücken. Jetzt hat die KI Zugriff auf den Ordner, in dem dein Sketch liegt. Dafür wird zusätzliche Software benötigt (siehe *API Keys und lokale Provider*).

## Installation

### Automatisch (empfohlen)

Es wird die VSIX-Datei *aiduino.vsix* im selben Ordner mit dem entsprechenden Installer benötigt. Der Installer installiert das Plugin 
im Benutzerverzeichnis. Soll es im Programmverzeichnis installiert werden, siehe *Manuelle Installation*. 
  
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

Allen Dateien und Ordnern Leserechte geben. Kopiere den vorbereiteten Ordner `aiduino` in das Plugin-Verzeichnis der Arduino IDE.

#### Windows
```
C:\Program Files\Arduino IDE\resources\app\plugins\
```

#### macOS (ungetestet)
```
/Applications/Arduino IDE.app/Contents/Resources/app/plugins/
```

#### Linux
```
/usr/share/arduino/resources/app/plugins/
# oder
~/.local/share/arduino-ide/resources/app/plugins/
```  
Bei einigen Linux-Distributionen ist standardmäßig keine Emoji-Schriftart installiert. Fehlen die Icons, muss sie nachinstalliert werden:
* Debian/Ubuntu/Mint: `sudo apt install fonts-noto-color-emoji`
* Fedora: `sudo dnf install google-noto-color-emoji-fonts`
* Arch: `sudo pacman -S noto-fonts-emoji`
* openSUSE: `sudo zypper install noto-coloremoji-fonts`  

Anschließend die Arduino IDE neu starten.  
  
## Deinstallation

Die Erweiterung kann ganz einfach in den AI.duino-Einstellungen mit Klick auf den Deinstallieren-Button komplett entfernt werden. Sicher? Ganz GANZ sicher?   

Wurde AI.duino von Hand in den Plugin-Ordner kopiert, muss es auch von Hand entfernt werden, dafür hat AI.duino keine Rechte. 
Bequemer geht es mit dem [[Extension Manager](https://github.com/NikolaiRadke/Extension-Manager)](https://github.com/NikolaiRadke/Extension-Manager).

## VS Code
AI.duino kann direkt im Marketplace über die Erweiterungsverwaltung von VS Code installiert werden.

## API Keys und lokale Provider

AI.duino kommuniziert mit den KIs über deren APIs. Es ist unmöglich, auf das Webinterface zuzugreifen,
daher ist ein API Key zwingend **notwendig**. Wer bereits einen monatlich bezahlten Account hat,
benötigt (*uff*) ebenfalls einen zusätzlichen Key für etwa **5$**, was aber wirklich sehr lange reicht. 
Manche Anbieter wie Mistral geben zum bezahlten Account einen API Key gratis dazu.  
  
Zum Testen eignen sich **Groq** und **Gemini**: Sie bieten ein freies Kontingent zur API-Nutzung **gratis**.  
  
Benötigt wird ein API Key von:
- Claude: https://console.anthropic.com
- ChatGPT: https://platform.openai.com
- Gemini: https://makersuite.google.com
- Mistral: https://console.mistral.ai
- Perplexity: https://www.perplexity.ai/settings/api (Ungetestet)
- Cohere: https://dashboard.cohere.ai (Ungetestet)
- Groq: https://console.groq.com/keys
- OpenRouter: https://openrouter.ai/settings/keys (>= V2.5.0)
- Hugging Face: https://huggingface.co/settings/tokens (Ungetestet, >= V2.5.0)
- Fireworks: https://app.fireworks.ai/login?redirectURI=%2Fsettings%2Fusers%2Fapi-keys (Ungetestet, >= V2.5.0)
- Together: https://api.together.xyz/sso-signin?redirectUrl=%2Fsettings%2Fapi-keys (Ungetestet, >= V2.5.0)

Die Schlüssel werden lokal gespeichert und nicht übertragen.


**Agentic Coding** benötigt die Installation eines Prozess Providers:
- Claude Code: https://code.claude.com/docs
- Codex CLI (ChatGPT): https://github.com/openai/codex
- Mistral Vibe: https://docs.mistral.ai/mistral-vibe/introduction
- OpenCode: https://opencode.ai/docs/
- Gemini CLI: https://geminicli.com/docs/get-started/authentication/
- Groq Code: https://github.com/NikolaiRadke/groq-code-cli
- Ollama: https://ollama.com/

Einige dieser **lokalen Provider** brauchen keinen API Key. Wer zum Beispiel einen *Pro*-Account bei Claude hat, kann Claude Code ohne Zusatzkosten nutzen. HTTP-basierte Provider wie **Ollama** werden automatisch erkannt, prozessbasierte Provider wie **Claude Code** brauchen nur den Pfad zum Binary, der meist ebenfalls gefunden wird. Falls nicht: Mit ```which claude``` (Linux/macOS) oder ```where claude```  (Windows) den Pfad anzeigen lassen und in das AI.duino-Dialogfeld kopieren, wenn Claude Code ausgewählt wird.   

### Weitere lokale Server
Jeder Server mit OpenAI-kompatibler API (`/v1/models` und `/v1/chat/completions`) funktioniert mit dem Provider **OpenAI-compatible**, zum Beispiel Lemonade, llama.cpp, vLLM, LocalAI oder Jan (≥ V2.8.0). Übliche Ports werden automatisch erkannt. Sonst die Adresse des Servers eingeben, etwa `http://localhost:13305`, und das Modell aus der Liste wählen.

## Inhalt
```
AI.duino/
Wurzelverzeichnis mit einigen Erklärdateien
|
├── aiduino/
|   Das Pluginverzeichnis für die manuelle Installation
└── installer/
    Verschiedene Installer und das VSIX file  
```

## Verwandte Projekte
- **[[Agentuino](https://github.com/NikolaiRadke/Agentuino)](https://github.com/NikolaiRadke/Agentuino)** - Der kleine Bruder: rein agentisches Arbeiten mit Sketch-Projekten, Serial und [ArduDebug](https://github.com/NikolaiRadke/ArduDebug).
- **[ArduDebug](https://github.com/NikolaiRadke/ArduDebug)** - Breakpoint-Debugging für AVR-Boards in der Arduino IDE.
- **[[Arduino+](https://github.com/NikolaiRadke/Arduinoplus)](https://github.com/NikolaiRadke/Arduinoplus)** - Nützliche IDE-Helfer für die Arduino-Entwicklung.
- **[[Extension Manager](https://github.com/NikolaiRadke/Extension-Manager)](https://github.com/NikolaiRadke/Extension-Manager)** - Erweiterungen der Arduino IDE 2.X verwalten.

## Mitmachen
Das wäre schön, es gibt einiges zu tun: [hier](Mitmachen)  

Kaffee geht auch immer:

[![[GitHub Sponsors](https://github.com/sponsors/NikolaiRadke)](https://img.shields.io/github/sponsors/NikolaiRadke?style=for-the-badge&logo=github&color=ea4aaa)](https://github.com/sponsors/NikolaiRadke)
[![[Ko-fi](https://ko-fi.com/nikolairadke)](https://img.shields.io/badge/Ko--fi-Buy%20me%20a%20coffee-FF5E5B?style=for-the-badge&logo=ko-fi&logoColor=white)](https://ko-fi.com/nikolairadke)

## AI.duino in der Make
In Make 1/2026 ist ein großer Artikel zu [AI.duino](Make).    
In Make 5/2026 ist wieder ein großer Artikel zu [AI.duino](Make).