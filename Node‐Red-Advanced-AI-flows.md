# 🧠 Node-RED Avanzato: Intelligenza Artificiale e Integrazione Hardware

> 🚀 **Obiettivo**: Esempi pratici e avanzati per integrare AI, hardware specializzato (Google Coral), modelli LLM locali (Ollama) e flussi complessi in Node-RED. Tutti i nodi utilizzati sono attualmente supportati e non deprecati.

---

## Indice

1. [🧠 Riconoscimento immagini con TensorFlow.js](#riconoscimento-immagini-con-tensorflowjs)  
2. [🤖 Object Detection con Google Coral (Edge TPU)](#object-detection-con-google-coral-edge-tpu)  
3. [💬 Chat con Ollama (LLM locale)](#chat-con-ollama-llm-locale)  
4. [📊 Anomaly Detection con dati MQTT e AI](#anomaly-detection-con-dati-mqtt-e-ai)  
5. [🛠️ Nodi avanzati e installazione](#nodi-avanzati-e-installazione)  
6. [🔍 Pro Tips avanzati](#pro-tips-avanzati)

---

## 🧠 Riconoscimento immagini con TensorFlow.js

### Obiettivo
Usare un modello TensorFlow.js (es. MobileNet) per riconoscere oggetti in un’immagine inviata tramite HTTP.

### Nodi necessari
- `http in` (per ricevere l’immagine)
- `function` (per formattare i dati)
- `tfjs` (per eseguire il modello)
- `debug` (per visualizzare il risultato)

### Flusso JSON
```json
[
    {
        "id": "http-in",
        "type": "http in",
        "name": "Immagine HTTP",
        "url": "/image",
        "method": "post",
        "wires": [["format-image"]]
    },
    {
        "id": "format-image",
        "type": "function",
        "name": "Formatta immagine",
        "func": "msg.payload = {\n    image: msg.payload,\n    model: \"mobilenet\"\n};\nreturn msg;",
        "wires": [["run-model"]]
    },
    {
        "id": "run-model",
        "type": "tfjs",
        "name": "Esegui modello",
        "wires": [["show-result"]]
    },
    {
        "id": "show-result",
        "type": "debug",
        "name": "Mostra risultato",
        "active": true,
        "complete": "payload",
        "console": "false",
        "wires": []
    }
]
```

### Come usarlo
1. Installa il nodo TensorFlow.js:
   ```bash
   npm install node-red-contrib-tfjs
   ```
2. Carica un’immagine in base64 tramite POST su `/image`.
3. Il modello restituirà le 3 classi più probabili (es. `dog`, `cat`, `car`).

---

## 🤖 Object Detection con Google Coral (Edge TPU)

### Obiettivo
Usare un sensore Google Coral (Edge TPU) per rilevare oggetti in tempo reale da un video stream.

### Nodi necessari
- `opencv` (per catturare il video)
- `coral` (per inferenza con Edge TPU)
- `debug` (per visualizzare i risultati)

### Flusso JSON
```json
[
    {
        "id": "camera",
        "type": "opencv",
        "name": "Stream video",
        "device": 0,
        "wires": [["detect-objects"]]
    },
    {
        "id": "detect-objects",
        "type": "coral",
        "name": "Rileva oggetti",
        "model": "ssd_mobilenet_v2_coco_quant_postprocess_edgetpu.tflite",
        "labels": "coco_labels.txt",
        "wires": [["show-objects"]]
    },
    {
        "id": "show-objects",
        "type": "debug",
        "name": "Mostra oggetti",
        "active": true,
        "complete": "payload",
        "console": "false",
        "wires": []
    }
]
```

### Come usarlo
1. Collega la Coral USB a Raspberry Pi o PC.
2. Scarica il modello TFLite e i label da [Edge TPU Models](https://tfhub.dev/tensorflow/models ).
3. Configura il nodo Coral con i file corretti.
4. Il flusso restituirà oggetti rilevati (es. `person`, `bottle`, `chair`).

---

## 💬 Chat con Ollama (LLM locale)

### Obiettivo
Integrare un modello LLM locale (es. Llama3, Mistral) tramite Ollama per rispondere a domande tramite Node-RED.

### Nodi necessari
- `http request` (per chiamare l’API di Ollama)
- `function` (per formattare la richiesta)
- `debug` (per visualizzare la risposta)

### Flusso JSON
```json
[
    {
        "id": "ask-question",
        "type": "inject",
        "name": "Domanda",
        "payload": "{\"model\": \"llama3\", \"prompt\": \"Qual è il senso della vita?\"}",
        "usePayloadType": false,
        "wires": [["send-to-ollama"]]
    },
    {
        "id": "send-to-ollama",
        "type": "http request",
        "name": "Invia a Ollama",
        "method": "POST",
        "url": "http://localhost:11434/api/generate",
        "ret": "txt",
        "headers": [],
        "tls": "",
        "wires": [["parse-response"]]
    },
    {
        "id": "parse-response",
        "type": "function",
        "name": "Estrai risposta",
        "func": "msg.payload = JSON.parse(msg.payload).response;\nreturn msg;",
        "wires": [["show-answer"]]
    },
    {
        "id": "show-answer",
        "type": "debug",
        "name": "Mostra risposta",
        "active": true,
        "complete": "payload",
        "console": "false",
        "wires": []
    }
]
```

### Come usarlo
1. Avvia Ollama localmente:
   ```bash
   ollama run llama3
   ```
2. Installa il nodo `node-red-node-http` se non è presente.
3. Importa il flusso e premi **Deploy**.
4. La risposta del modello apparirà nel debug.

---

## 📊 Anomaly Detection con dati MQTT e AI

### Obiettivo
Rilevare anomalie (es. picchi di temperatura) usando dati MQTT e un modello AI semplice (es. media + deviazione standard).

### Nodi necessari
- `mqtt in` (per ricevere dati)
- `function` (per logica di rilevamento)
- `debug` (per segnalare anomalie)

### Flusso JSON
```json
[
    {
        "id": "temp-sensor",
        "type": "mqtt in",
        "name": "Sensore Temperatura",
        "topic": "home/temperature",
        "broker": "your-broker-id",
        "wires": [["check-anomaly"]]
    },
    {
        "id": "check-anomaly",
        "type": "function",
        "name": "Rileva anomalie",
        "func": "context.values = context.values || [];\ncontext.values.push(msg.payload);\nif (context.values.length > 10) context.values.shift();\n\nlet avg = context.values.reduce((a, b) => a + b, 0) / context.values.length;\nlet std = Math.sqrt(context.values.map(x => Math.pow(x - avg, 2)).reduce((a, b) => a + b, 0) / context.values.length);\n\nif (Math.abs(msg.payload - avg) > 2 * std) {\n    msg.payload = \"⚠️ Anomalia rilevata: \" + msg.payload + \"°C\";\n    return [null, msg];\n} else {\n    return [msg, null];\n}",
        "wires": [["debug", "alert"]]
    },
    {
        "id": "alert",
        "type": "debug",
        "name": "Segnala anomalia",
        "active": true,
        "complete": "payload",
        "console": "false",
        "wires": []
    }
]
```

### Come usarlo
1. Collega un sensore MQTT per la temperatura.
2. Il flusso calcola la media e la deviazione standard degli ultimi 10 valori.
3. Se un nuovo valore supera 2 deviazioni standard, viene segnalato come anomalo.

---

## 🛠️ Nodi avanzati e installazione

Apri il terminale nella cartella `.node-red` e installa i nodi mancanti:

```bash
cd ~/.node-red
npm install node-red-contrib-tfjs
npm install node-red-contrib-coral
npm install node-red-contrib-opencv2
npm install node-red-node-http
```

Poi riavvia Node-RED:
```bash
node-red
```

---

## 🔍 Pro Tips avanzati

| Trucco | Descrizione |
|-------|-------------|
| 🐳 Usa Docker | Isola i nodi pesanti (es. TensorFlow) in container separati |
| 📁 Versiona i flussi | Usa Git per tracciare modifiche ai file `flows.json` |
| 📊 Grafana + InfluxDB | Archivia e visualizza dati AI/ML per analisi avanzata |
| 🔐 Sicurezza API | Usa chiavi API o JWT per proteggere endpoint HTTP |
| 📦 Modelli quantizzati | Usa modelli TensorFlow quantizzati per Coral o Edge TPU |
