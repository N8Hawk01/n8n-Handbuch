# n8n Handbuch – Praxisorientiertes Nachschlagewerk (Stand: 2025-08-12)

Dieses Kompakt-Handbuch ist für schnelles Nachschlagen in der täglichen Arbeit mit **n8n**. Fokus: **Nodes verstehen**, **Daten sauber mappen**, **Workflows stabil halten**, **Fehler abfangen**, **Webhooks**, **Creds/Secrets**, **Code/Expressions**. Beispiele und lauffähige Workflow-JSONs am Ende.

---

## Inhaltsverzeichnis
1. Grundprinzipien in n8n
2. Expressions ({{ ... }}) richtig nutzen
3. Daten-Mapping & Item Linking
4. Webhooks (Trigger & Antworten)
5. Fehlerbehandlung (Error Workflows & Node-Optionen)
6. Credentials & Secrets (inkl. External Secrets)
7. Code in n8n (Code-/Function-Nodes, $json, $items, $now)
8. Best Practices für stabile Workflows
9. Praxisbeispiele mit JSON (sofort importierbar)

---

## 1) Grundprinzipien in n8n

- **Workflows** bestehen aus **Nodes**. Trigger-Nodes starten Ausführungen (z. B. *Webhook*, *Cron*, *RSS Trigger*).  
- Jede Node gibt **Items** (Datensätze) aus. Viele Nodes können **mehrere Items** liefern, die dann *Item-weise* weiterverarbeitet werden.
- **Ausführungskontext:** Innerhalb einer Node stehen Variablen wie `$json`, `$binary`, `$now`, `$runIndex` u. a. zur Verfügung.
- **Test vs. Produktion:** Einige Trigger (z. B. *Webhook*) haben **Test-URL** und **Produktions-URL**. Zum Entwickeln Test-URL nutzen, dann auf Produktion umstellen.
- **Fehlertoleranz:** Ketten robust bauen (Error Workflow, „Continue on fail“, Validation, Timeouts, Rate Limits).

---

## 2) Expressions ({{ ... }}) richtig nutzen

**Ziel:** Dynamische Werte direkt in Node-Feldern berechnen/greifen.  
**Syntax:** `={{ $json["feld"] }}` oder `={{ $json.feld }}`. Komplexere Ausdrücke mit JS (z. B. `={{ $now.plus({{ minutes: 30 }}).toISO() }}`).

**Wichtige Helfer:**  
- `$json` – aktueller Item-Body  
- `$items(n, 'NodeName')` – Daten aus früheren Nodes referenzieren  
- `$evaluateExpression(string)` – Ausdruck zur Laufzeit auswerten (z. B. aus Variablen/Text)  
- `$now` (Luxon `DateTime`) – Datums-/Zeitberechnungen  
- **Tipp:** Felder, die Expressions unterstützen, zeigen ein **Rauten-Symbol**.

**Beispiele:**  
- Wert aus vorheriger Node „HTTP Request 1“ holen:  
  `={{ $items("HTTP Request 1")[0].json.data.id }}`  
- Uppercase eines Felds:  
  `={{ $json.name.toUpperCase() }}`  
- Datum +7 Tage ISO:  
  `={{ $now.plus({{ days: 7 }}).toISO() }}`

---

## 3) Daten-Mapping & Item Linking

- n8n hält für jedes Item einen **Thread** zu vorherigen Nodes.  
- Wenn `.item`/Item-Linking scheitert, fehlt oft die eindeutige Referenz (z. B. unterschiedliche Item-Anzahlen).  
- **Strategie:** Konsistenz erzwingen (Split/Merge bewusst einsetzen, bei Bedarf `Item Lists`, `Merge`, `Wait` oder *Code* Node).  
- **Debugging:** In der Ausführung die **Input/Output**-Daten der Nodes prüfen; bei Mapping-Fehlern gezielt Knoten testen.

**Snippet – sicheres Mapping mit Fallback:**  
```js
={{ $json?.customer?.email ?? $json?.email ?? "unknown@example.com" }}
```

---

## 4) Webhooks (Trigger & Antworten)

- **Webhook** ist ein **Trigger** und kann Workflows **starten**.  
- Zwei URLs: **Test** (mit „Listen for test event“, 120 s aktiv) und **Produktion**.  
- **Methoden:** GET/POST/PUT/PATCH/DELETE/…  
- **Max. Payload (Default):** 16 MB (selbst-gehostet konfigurierbar).  
- **Antworten:**  
  - Sofort (Bestätigung)  
  - **„When Last Node Finishes“**: Ergebnis des finalen Nodes zurückgeben  
  - **„Respond to Webhook“** Node: volle Kontrolle über Status/Body/Headers  

**CORS, IP-Whitelist, Raw Body, Binary** sind konfigurierbar. Für APIs: Response-Format (JSON/Text/Binary) festlegen.

---

## 5) Fehlerbehandlung (Error Workflows & Node-Optionen)

- **Error Workflow** mit **Error Trigger** anlegen → wird gestartet, wenn eine verknüpfte Ausführung fehlschlägt.  
- In Workflows/Nodes: **„Continue on Fail“** für tolerante Pfade; **Stop And Error** um gezielt Fehler zu werfen.  
- In eigenen Nodes/Code: gezielt **NodeApiError** (für externe API-Fehler) und **NodeOperationError** (Validierung/Bedienfehler) verwenden.

**Empfehlung:** Error Workflow benachrichtigt via Mail/Slack, speichert Log (z. B. Google Sheet/DB) und verlinkt auf Execution-ID.

---

## 6) Credentials & Secrets (inkl. External Secrets)

- **Credentials** zentral in n8n verwalten und Nodes zuweisen.  
- **Credential Sharing**: Team‑/Projekt‑weit freigeben.  
- **External Secrets**: n8n kann Secrets aus externen Stores (z. B. Vault) auflösen – gut für Production/CI.

**Praxis:**  
- API‑Keys nie hart im Workflow speichern.  
- Für Cloud/Prod: Rollen & RBAC prüfen; 2FA nutzen; Least Privilege.

---

## 7) Code in n8n (Code-/Function-Nodes, $json, $items, $now)

- **Code Node** (JavaScript/TypeScript) für Transformations-/Sonderlogik. Input via `items`, Output muss ein Array von Items sein.  
- **Function Item** verarbeitet pro Item, **Function** kann gesammelt arbeiten.  
- **Zugriff:**  
  ```js
  // im Code Node
  const input = items;                    // Array von Items
  const first = items[0].json;
  return items.map(i => ({ json: { id: i.json.id, ok: true }}));
  ```
- **Typische Muster:** Normalisieren, Filtern, Gruppieren, Signaturen, komplexe Mappings.

---

## 8) Best Practices für stabile Workflows

- **Entkoppeln:** Webhook annimmt → sofort 200/202 senden, Arbeit asynchron (Queue/Wait/Execute Workflow).  
- **Rate Limits/Retry:** In HTTP‑Nodes Limits beachten, Exponential Backoff, „Retry On Fail“ setzen.  
- **Zeitsteuerung:** Cron für Re‑Runs/Backfill.  
- **Versionierung:** Wichtige Workflows duplizieren (Backup), Export in Git.  
- **Observability:** Error Workflow + gezielte Logs (Execution ID, Input‑Hash, Response‑Status).  
- **Security:** IP‑Whitelist/CORS begrenzen; Secrets extern; nur nötige Scopes.

---

## 9) Praxisbeispiele (Importierbare JSONs)

### 9.1 Webhook → ChatGPT‑Zusammenfassung → Google Sheet → Bild via DALL·E → Datei in Google Drive

**Use‑Case:** Externer POST schickt Text. Wir erzeugen eine Kurz‑Zusammenfassung (OpenAI Chat Completions), schreiben eine Zeile ins **Google Sheet** (Tab „Tabelle1“), generieren ein Bild mit **DALL·E**, speichern es mitsamt JSON in **Google Drive** unter:  
`Meine Ablage / AKIA Akademie / Abschlussprüfung/`

**Voraussetzungen:**  
- Credentials: OpenAI API Key; Google Sheets; Google Drive.  
- In Schweiz/DE: UTF‑8 & Locale beachten.

**Workflow (gekürzt, lauffähig – Platzhalter in CAPS ersetzen):**

```json
{
  "name": "API Intake → Summary → Sheet → Image → Drive",
  "nodes": [
    {
      "parameters": {
        "httpMethod": "POST",
        "path": "intake/summary",
        "responseMode": "responseNode",
        "options": { "rawBody": true, "responseCode": 202 }
      },
      "type": "n8n-nodes-base.webhook",
      "typeVersion": 1,
      "position": [300, 300],
      "id": "webhook_1"
    },
    {
      "parameters": {
        "method": "POST",
        "url": "https://api.openai.com/v1/chat/completions",
        "sendBody": true,
        "jsonParameters": true,
        "authentication": "predefinedCredentialType",
        "nodeCredentialType": "openAiApi",
        "options": {
          "responseFormat": "json"
        },
        "bodyParametersJson": "={{ JSON.stringify({ model: 'gpt-4o-mini', messages: [{ role: 'system', content: 'Summarize the text in 3 bullet points (German).'}, { role: 'user', content: $json.text || $json.content || '' }] }) }}"
      },
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4,
      "position": [560, 300],
      "id": "openai_summary"
    },
    {
      "parameters": {
        "operation": "append",
        "documentId": "REPLACE_WITH_SHEET_ID",
        "range": "Tabelle1!A:D",
        "options": { "valueInputMode": "RAW" },
        "values": "={{ [ [ new Date().toISOString(), $json.text || $json.content || '', $json.choices?.[0]?.message?.content || 'n/a', $json.requestId || '' ] ] }}"
      },
      "type": "n8n-nodes-base.googleSheets",
      "typeVersion": 6,
      "position": [820, 300],
      "id": "gsheet_append",
      "credentials": { "googleApi": { "id": "REPLACE_GOOGLE_CRED_ID" } }
    },
    {
      "parameters": {
        "method": "POST",
        "url": "https://api.openai.com/v1/images/generations",
        "sendBody": true,
        "jsonParameters": true,
        "authentication": "predefinedCredentialType",
        "nodeCredentialType": "openAiApi",
        "bodyParametersJson": "={{ JSON.stringify({ model: 'gpt-image-1', prompt: 'Ultra simple abstract illustration of: ' + ($items('openai_summary')[0].json.choices?.[0]?.message?.content || 'Thema'), size: '1024x1024' }) }}"
      },
      "type": "n8n-nodes-base.httpRequest",
      "typeVersion": 4,
      "position": [1080, 300],
      "id": "openai_image"
    },
    {
      "parameters": {
        "options": { "setAllData": false },
        "functionCode": "const b64 = $items('openai_image')[0].json.data?.[0]?.b64_json;\nif (!b64) return [{ json: { error: 'no_image' } }];\nreturn [{ json: {}, binary: { data: { data: b64, mimeType: 'image/png' } } }];"
      },
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [1080, 460],
      "id": "code_to_binary"
    },
    {
      "parameters": {
        "operation": "upload",
        "parentId": "REPLACE_WITH_DRIVE_FOLDER_ID",
        "binaryData": true,
        "fileName": "={{ 'summary_'+ Date.now() + '.png' }}",
        "binaryPropertyName": "data"
      },
      "type": "n8n-nodes-base.googleDrive",
      "typeVersion": 3,
      "position": [1340, 300],
      "id": "gdrive_upload",
      "credentials": { "googleDriveOAuth2Api": { "id": "REPLACE_GOOGLE_CRED_ID" } }
    },
    {
      "parameters": {
        "respondWhenLastNodeFinishes": true,
        "responseCode": 200,
        "responseData": "firstEntryJson",
        "options": { "responseHeaders": { "Content-Type": "application/json" } }
      },
      "type": "n8n-nodes-base.respondToWebhook",
      "typeVersion": 1,
      "position": [1600, 300],
      "id": "respond"
    }
  ],
  "connections": {
    "webhook_1": { "main": [[{ "node": "openai_summary", "type": "main", "index": 0 }]] },
    "openai_summary": { "main": [[{ "node": "gsheet_append", "type": "main", "index": 0 }], [{ "node": "openai_image", "type": "main", "index": 0 }]] },
    "openai_image": { "main": [[{ "node": "code_to_binary", "type": "main", "index": 0 }]] },
    "code_to_binary": { "main": [[{ "node": "gdrive_upload", "type": "main", "index": 0 }]] },
    "gdrive_upload": { "main": [[{ "node": "respond", "type": "main", "index": 0 }]] }
  }
}
```

---

### 9.2 Cron → RSS holen → neue Einträge in Google Sheet (Tabelle1) schreiben

**Use‑Case:** Stündlich RSS lesen und nur **neue** Items anhängen.

**Workflow (vereinfacht):**
```json
{
  "name": "RSS → Sheet (new only)",
  "nodes": [
    {
      "parameters": { "triggerTimes": { "item": [{ "hour": 1 }] } },
      "type": "n8n-nodes-base.cron",
      "typeVersion": 1,
      "position": [300, 300],
      "id": "cron"
    },
    {
      "parameters": { "url": "REPLACE_WITH_RSS_URL" },
      "type": "n8n-nodes-base.rssFeedRead",
      "typeVersion": 1,
      "position": [560, 300],
      "id": "rss"
    },
    {
      "parameters": {
        "operation": "lookup",
        "documentId": "REPLACE_WITH_SHEET_ID",
        "range": "Tabelle1!A:C",
        "lookupColumn": 3,
        "lookupValue": "={{ $json.link }}",
        "options": { "returnAllMatches": false }
      },
      "type": "n8n-nodes-base.googleSheets",
      "typeVersion": 6,
      "position": [820, 300],
      "id": "gs_lookup"
    },
    {
      "parameters": {
        "functionCode": "return items.filter(i => (i.json._sheetLookup?.matched === false));"
      },
      "type": "n8n-nodes-base.code",
      "typeVersion": 2,
      "position": [1080, 300],
      "id": "filter_new"
    },
    {
      "parameters": {
        "operation": "append",
        "documentId": "REPLACE_WITH_SHEET_ID",
        "range": "Tabelle1!A:C",
        "values": "={{ [ [ $json.title, $json.pubDate || '', $json.link ] ] }}"
      },
      "type": "n8n-nodes-base.googleSheets",
      "typeVersion": 6,
      "position": [1340, 300],
      "id": "gs_append"
    }
  ],
  "connections": {
    "cron": { "main": [[{ "node": "rss", "type": "main", "index": 0 }]] },
    "rss": { "main": [[{ "node": "gs_lookup", "type": "main", "index": 0 }]] },
    "gs_lookup": { "main": [[{ "node": "filter_new", "type": "main", "index": 0 }]] },
    "filter_new": { "main": [[{ "node": "gs_append", "type": "main", "index": 0 }]] }
  }
}
```

---

### 9.3 Error Workflow (Error Trigger → Slack/Email)

**Ziel:** Bei Fehlern eine Nachricht mit Execution‑Link schicken.

**Skeleton:**
```json
{
  "name": "Error Workflow",
  "nodes": [
    {
      "parameters": {}, "type": "n8n-nodes-base.errorTrigger", "typeVersion": 1, "position": [300, 300], "id": "err"
    },
    {
      "parameters": {
        "fromEmail": "alerts@example.com",
        "toEmail": "YOU@example.com",
        "subject": "n8n Fehler: {{$json.workflow.name}}",
        "text": "Execution ID: {{$json.execution.id}}\nError: {{$json.error.message}}"
      },
      "type": "n8n-nodes-base.emailSend",
      "typeVersion": 2,
      "position": [560, 300],
      "id": "mail"
    }
  ],
  "connections": { "err": { "main": [[{ "node": "mail", "type": "main", "index": 0 }]] } }
}
```

Aktiviere diesen Workflow als **Error Workflow** in den Workflow‑Einstellungen deiner produktiven Flows.

---

## Schluss

Dieses Handbuch deckt die wichtigsten Muster ab: Expressions & Mapping, Webhooks, Fehlerbehandlung, Credentials/Secrets und robuste Bauweisen. Nutze die Beispiel‑JSONs als Startpunkte und passe IDs/Folder/URLs an deine Umgebung an.

**Tipp:** Exportiere funktionierende Workflows regelmäßig und versioniere sie (Git). Für produktive Endpunkte immer „Respond to Webhook“ bzw. 202‑Bestätigung einsetzen und auf asynchrone Verarbeitung umstellen, wenn die Bearbeitung länger dauert.
