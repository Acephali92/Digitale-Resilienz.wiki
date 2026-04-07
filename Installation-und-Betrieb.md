# Installation und Betrieb

Diese Dokumentation richtet sich an Personen, die das Toolkit lokal aufsetzen oder für ihre Gruppe hosten möchten. Die Architektur baut auf einem leichtgewichtigen Python/Flask-Stack auf und ist auf maximale Autarkie ausgelegt.

## Systemvoraussetzungen
- Python 3.9+
- Pip & Git
- Docker + Docker Compose (für die empfohlene Installationsvariante)
- Eine isolierte Umgebung (Virtual Environment) wird dringend empfohlen, um Systemkonflikte zu vermeiden.

## Sicherheitsarchitektur
Um Angriffen vorzubeugen, verzichtet das Projekt vollständig auf externe CDNs. Alle Assets (CSS, JS, Fonts) werden lokal ausgeliefert. Eine strenge Content Security Policy (CSP) blockiert die Ausführung von unsicherem Inline-Code und schützt vor Cross-Site-Scripting (XSS).

**Hardware-Empfehlung für maximale Resilienz:**  
Ein älterer Laptop, Mini-PC oder Raspberry Pi 4/5, der nicht mit deinem täglichen Netzwerk verbunden ist.

## Schnellstart – Empfohlene Installationswege

### 1. Mit Docker (stärkste Empfehlung)
```bash
# Repository clonen
git clone https://github.com/Acephali92/Digitale-Resilienz.git
cd Digitale-Resilienz

# Starten
docker compose up -d

Das Toolkit ist danach unter http://localhost:5000 erreichbar.



git clone https://github.com/Acephali92/Digitale-Resilienz.git
cd Digitale-Resilienz

# Virtuelle Umgebung erstellen
python -m venv venv
source venv/bin/activate    # Linux/Mac
# venv\Scripts\activate     # Windows

pip install -r requirements.txt
python run.py

*Tipp für den produktiven Einsatz:* Achte beim Deployment darauf, das System hinter einem Reverse-Proxy (z. B. Traefik oder Nginx) zu betreiben und TLS zwingend zu erzwingen, um die Übertragungssicherheit zu garantieren.