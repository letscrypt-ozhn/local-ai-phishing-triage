# 🛡️ Local AI Phishing Triage (n8n + Ollama)

[Deutsch](#deutsch) | [English](#english)

---

## Deutsch

Ein lokal betriebener End-to-End-Workflow zur automatisierten Vorprüfung und Klassifizierung verdächtiger E-Mails. Entwickelt als praxisnaher SOC- / First-Level-Support-Prototyp, bei dem sensible E-Mail-Daten die lokale Infrastruktur nicht verlassen.

### 🎯 Projektziel & Architektur

Im IT-Support und Security Operations Center (SOC) kostet die manuelle Triage verdächtiger E-Mails wertvolle Zeit. Gleichzeitig dürfen interne E-Mails aus Datenschutz- und Compliance-Gründen oft nicht an externe Cloud-KI-APIs gesendet werden.

Dieser Prototyp löst das Problem durch eine vollständig lokale Pipeline:

1. **Frontend (`phishing-demo.html`):** Eine schlanke HTML/JS-Testoberfläche, über die Absender und E-Mail-Inhalt per `POST`-Request an den lokalen n8n-Webhook (`/webhook/phishing-triage`) gesendet werden (inklusive Testfällen für Phishing und reguläre E-Mails).
2. **Pre-Processing (n8n JavaScript-Node):** Extrahiert vorab technische Indikatoren wie URLs, rohe IP-Adressen, bekannte URL-Shortener und typische Dringlichkeitsmuster.
3. **Lokale KI-Bewertung (Ollama / `mistral-nemo:12b`):** Ein n8n AI Agent bewertet die E-Mail anhand des Inhalts und der vorab erkannten Indikatoren strukturiert in drei Abschnitten: Risikostufe (`Niedrig` / `Mittel` / `Hoch`), erkannte Indikatoren und empfohlene Massnahme.
4. **Automatisiertes Routing (n8n `If`-Node):**
   * **Risikostufe `Hoch`:** Die E-Mail wird im Dashboard rot markiert (`BLOCKIERT`) und in den Pfad **«Phishing blockiert (Quarantäne)»** geleitet.
   * **Nicht `Hoch`:** Die E-Mail wird grün bestätigt (`FREIGEGEBEN`) und über **«E-Mail freigegeben»** durchgelassen.

### 🛠️ Verwendeter Tech-Stack

* **Workflow-Orchestrierung:** n8n (Self-Hosted)
* **Lokale KI-Inferenz:** Ollama mit `mistral-nemo:12b`
* **Frontend / Demo-UI:** HTML, CSS, JavaScript
* **Vorfilterung:** JavaScript (Regex-basierte IOC-Extraktion)

### 🚀 Lokales Setup & Nutzung

#### Voraussetzungen
* Installiertes [Ollama](https://ollama.com/) mit gezogenem Modell:
  ```bash
  ollama pull mistral-nemo:12b
