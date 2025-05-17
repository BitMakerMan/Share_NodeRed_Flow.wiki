# 📊 Node-RED Avanzato: Analisi Dati in Tempo Reale con InfluxDB e Grafana

> 🚀 **Obiettivo**: Creare un sistema di monitoraggio in tempo reale con archiviazione su InfluxDB e visualizzazione tramite Grafana. Perfetto per IoT, automazione domestica o monitoring industriale.

---

## Indice

1. [📊 Archiviazione dati con InfluxDB](#archiviazione-dati-con-influxdb)  
2. [📈 Visualizzazione con Grafana](#visualizzazione-con-grafana)  
3. [🔄 Flusso completo: Dati MQTT → InfluxDB → Grafana](#flusso-completo-dati-mqtt-influxdb-grafana)  
4. [🔧 Nodi avanzati e installazione](#nodi-avanzati-e-installazione)  
5. [🔍 Pro Tips per dashboard avanzate](#pro-tips-per-dashboard-avanzate)

---

## 📊 Archiviazione dati con InfluxDB

### Obiettivo
Archiviare dati in tempo reale (es. temperatura, umidità) usando InfluxDB, un database time-series.

### Nodi necessari
- `mqtt in` (per ricevere dati da sensori)
- `influxdb out` (per salvare i dati)
- `function` (per formattare i dati)

### Flusso JSON
```json
[
    {
        "id": "sensor-mqtt",
        "type": "mqtt in",
        "name": "Dati Sensori",
        "topic": "home/sensors/#",
        "broker": "your-broker-id",
        "wires": [["format-data"]]
    },
    {
        "id": "format-data",
        "type": "function",
        "name": "Formatta dati per InfluxDB",
        "func": "let measurement = msg.topic.split('/').pop();\nmsg.payload = {\n    measurement: measurement,\n    fields: {\n        value: parseFloat(msg.payload)\n    },\n    tags: {\n        location: \"sala\",\n        unit: measurement === \"temperature\" ? \"°C\" : \"%\"\n    }\n};\nreturn msg;",
        "wires": [["save-to-influx"]]
    },
    {
        "id": "save-to-influx",
        "type": "influxdb out",
        "name": "Salva su InfluxDB",
        "host": "localhost",
        "port": "8086",
        "database": "sensor_data",
        "retentionPolicy": "",
        "precision": "",
        "wires": []
    }
]
```

### Come usarlo
1. **Installa InfluxDB**:
   ```bash
   docker run -d -p 8086:8086 influxdb
   ```
2. **Crea un database**:
   ```bash
   curl -X POST "http://localhost:8086/api/v2/orgs" \
     -H "Authorization: Token YOUR_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"name":"sensor_org"}'

   curl -X POST "http://localhost:8086/api/v2/buckets" \
     -H "Authorization: Token YOUR_TOKEN" \
     -H "Content-Type: application/json" \
     -d '{"name":"sensor_data","orgID":"YOUR_ORG_ID"}'
   ```
3. **Configura il nodo `influxdb out`** con l'IP e il token corretti.
4. I dati saranno archiviati con misurazioni separate per ogni sensore.

---

## 📈 Visualizzazione con Grafana

### Obiettivo
Visualizzare i dati archiviati su InfluxDB in tempo reale tramite Grafana.

### Passaggi:
1. **Installa Grafana**:
   ```bash
   docker run -d -p 3000:3000 grafana/grafana
   ```
2. **Configura la sorgente dati InfluxDB**:
   - Vai a: `http://localhost:3000`
   - Vai su **Configuration > Data Sources > Add data source**
   - Seleziona **InfluxDB**
   - Imposta:
     - URL: `http://localhost:8086`
     - Database: `sensor_data`
     - Organization: `sensor_org`
     - Token: `YOUR_TOKEN`
3. **Crea un dashboard**:
   - Aggiungi un nuovo panel
   - Seleziona la metrica (es. `temperature`)
   - Configura grafico (linea, barra, ecc.)

---

## 🔁 Flusso completo: Dati MQTT → InfluxDB → Grafana

### Obiettivo
Flusso completo per raccogliere dati MQTT, archiviarli in InfluxDB e visualizzarli su Grafana.

### Flusso JSON
```json
[
    {
        "id": "mqtt-sensor",
        "type": "mqtt in",
        "name": "Sensori MQTT",
        "topic": "home/sensors/#",
        "broker": "your-broker-id",
        "wires": [["format-influx"]]
    },
    {
        "id": "format-influx",
        "type": "function",
        "name": "Formatta per InfluxDB",
        "func": "let measurement = msg.topic.split('/').pop();\nmsg.payload = {\n    measurement: measurement,\n    fields: {\n        value: parseFloat(msg.payload)\n    },\n    tags: {\n        location: \"sala\",\n        unit: measurement === \"temperature\" ? \"°C\" : \"%\"\n    }\n};\nreturn msg;",
        "wires": [["save-influx"]]
    },
    {
        "id": "save-influx",
        "type": "influxdb out",
        "name": "InfluxDB Output",
        "host": "localhost",
        "port": "8086",
        "database": "sensor_data",
        "retentionPolicy": "",
        "precision": "",
        "wires": [["send-dashboard"]]
    },
    {
        "id": "send-dashboard",
        "type": "debug",
        "name": "Invia a Grafana",
        "active": true,
        "complete": "payload",
        "console": "false",
        "wires": []
    }
]
```

### Come usarlo
1. Collega sensori MQTT che pubblicano su `home/sensors/temperature`, `home/sensors/humidity`, ecc.
2. Importa il flusso in Node-RED.
3. Configura Grafana come descritto sopra.
4. Crea un dashboard con pannelli per temperatura, umidità, ecc.

---

## 🔧 Nodi avanzati e installazione

Apri il terminale nella cartella `.node-red` e installa i nodi mancanti:

```bash
cd ~/.node-red
npm install node-red-node-influxdb
npm install node-red-contrib-grafana
```

Poi riavvia Node-RED:
```bash
node-red
```

---

## 🔍 Pro Tips per dashboard avanzate

| Trucco | Descrizione |
|-------|-------------|
| 📐 Aggiungi grafici multipli | Mostra temperatura, umidità e pressione in un unico dashboard |
| ⏳ Usa query temporali | Filtra dati per ora, giorno o mese in Grafana |
| 🎨 Personalizza colori | Usa colori diversi per soglie critiche (es. rosso per temperatura > 30°C) |
| 🧩 Usa Template Variables | Per filtrare i dati in base ai tag (es. `location`) |
| 🕒 Configura refresh automatico | Imposta il dashboard per aggiornarsi ogni 5-10 secondi |