# 🏠 Esempi Pratici: Node-RED per la Domotica (Primi Passi)

> 🚀 **Obiettivo**: Flussi semplici ma funzionanti per chi inizia con Node-RED e vuole automatizzare la casa. Tutti i nodi utilizzati sono attualmente supportati e non deprecati.

---

## Indice

1. [💡 Luci automatiche con sensore di movimento](#luci-automatiche-con-sensore-di-movimento)  
2. [🌡️ Allarme temperatura con notifica Telegram](#allarme-temperatura-con-notifica-telegram)  
3. [🚪 Apriporta smart con notifica email](#apriporta-smart-con-notifica-email)  
4. [🔔 Presenza: Notifica quando qualcuno entra/esci](#presenza-notifica-quando-qualcuno-entraesci)  
5. [🛠️ Come installare i nodi necessari](#come-installare-i-nodi-necessari)  
6. [🔍 Pro Tips per principianti](#pro-tips-per-principianti)

---

## 💡 Luci automatiche con sensore di movimento

### Obiettivo
Accendere una luce quando rilevi movimento e spegnerla dopo 30 secondi.

### Nodi necessari
- `mqtt in` (per ricevere dati da un sensore MQTT)
- `function` (per logica di ritardo)
- `mqtt out` (per comandare la luce)

### Flusso JSON
```json
[
    {
        "id": "motion-sensor",
        "type": "mqtt in",
        "name": "Sensore Movimento",
        "topic": "home/motion",
        "broker": "your-broker-id",
        "wires": [["turn-on-light"]]
    },
    {
        "id": "turn-on-light",
        "type": "function",
        "name": "Accendi luce",
        "func": "msg.payload = \"ON\";\nreturn [null, msg];",
        "wires": [["light-control", "delay-off"]]
    },
    {
        "id": "delay-off",
        "type": "delay",
        "name": "Spegni dopo 30s",
        "pauseType": "delay",
        "timeout": "30",
        "wires": [["turn-off-light"]]
    },
    {
        "id": "turn-off-light",
        "type": "function",
        "name": "Spegni luce",
        "func": "msg.payload = \"OFF\";\nreturn [null, msg];",
        "wires": [["light-control"]]
    },
    {
        "id": "light-control",
        "type": "mqtt out",
        "name": "Comando Luce",
        "topic": "home/light",
        "broker": "your-broker-id",
        "wires": []
    }
]
```

### Come usarlo
1. Collega il sensore di movimento MQTT (es. ESP32/ESP8266).
2. Configura il broker MQTT (usa `node-red-contrib-mqtt-broker`).
3. Collega la luce tramite relè MQTT.
4. Importa il flusso e premi **Deploy**.

---

## 🌡️ Allarme temperatura con notifica Telegram

### Obiettivo
Inviare un messaggio Telegram se la temperatura supera i 30°C.

### Nodi necessari
- `mqtt in` (per ricevere dati da un sensore DHT11/DHT22)
- `function` (per filtro temperatura)
- `node-red-contrib-telegrambot` (per inviare messaggi)

### Flusso JSON
```json
[
    {
        "id": "temp-sensor",
        "type": "mqtt in",
        "name": "Sensore Temperatura",
        "topic": "home/temperature",
        "broker": "your-broker-id",
        "wires": [["check-temp"]]
    },
    {
        "id": "check-temp",
        "type": "function",
        "name": "Controlla temperatura",
        "func": "if (msg.payload > 30) {\n    msg.payload = \"⚠️ Temperatura alta! Valore: \" + msg.payload + \"°C\";\n    return [null, msg];\n} else {\n    return [msg, null];\n}",
        "wires": [["debug", "send-telegram"]]
    },
    {
        "id": "send-telegram",
        "type": "telegram send",
        "name": "Invia Telegram",
        "botid": "your-telegram-bot-id",
        "wires": []
    }
]
```

### Come usarlo
1. Collega il sensore di temperatura MQTT.
2. Configura un bot Telegram con `node-red-contrib-telegrambot`.
3. Importa il flusso e premi **Deploy**.

Link Utile: https://flows.nodered.org/node/node-red-contrib-telegrambot
---

## 🚪 Apriporta smart con notifica email

### Obiettivo
Inviare una email quando la porta si apre.

### Nodi necessari
- `mqtt in` (per sensore di porta/apertura)
- `email` (per inviare email)
- `debug` (opzionale)

### Flusso JSON
```json
[
    {
        "id": "door-sensor",
        "type": "mqtt in",
        "name": "Sensore Porta",
        "topic": "home/door",
        "broker": "your-broker-id",
        "wires": [["send-email"]]
    },
    {
        "id": "send-email",
        "type": "function",
        "name": "Invia Email",
        "func": "msg.payload = \"La porta è stata aperta!\";\nmsg.subject = \"Avviso: Porta Aperta\";\nreturn msg;",
        "wires": [["email-node"]]
    },
    {
        "id": "email-node",
        "type": "email",
        "name": "Email Server",
        "server": "smtp.gmail.com",
        "port": "465",
        "secure": true,
        "from": "tuamail@gmail.com",
        "to": "destinatario@example.com",
        "wires": []
    }
]
```

### Come usarlo
1. Collega un sensore di apertura MQTT.
2. Configura un account email (Gmail consigliato).
3. Importa il flusso e premi **Deploy**.

---

## 🔔 Presenza: Notifica quando qualcuno entra/esci

### Obiettivo
Inviare un messaggio Telegram quando qualcuno entra o esce da casa.

### Nodi necessari
- `mqtt in` (per sensore di movimento/porte)
- `function` (per logica di stato)
- `telegram bot` (per inviare messaggi)

### Flusso JSON
```json
[
    {
        "id": "presence-sensor",
        "type": "mqtt in",
        "name": "Sensore Presenza",
        "topic": "home/presence",
        "broker": "your-broker-id",
        "wires": [["check-presence"]]
    },
    {
        "id": "check-presence",
        "type": "function",
        "name": "Controlla stato",
        "func": "if (msg.payload === \"in\") {\n    msg.payload = \"👋 Qualcuno è entrato a casa!\";\n} else if (msg.payload === \"out\") {\n    msg.payload = \"👋 Qualcuno è uscito da casa!\";\n}\nreturn msg;",
        "wires": [["send-telegram-presence"]]
    },
    {
        "id": "send-telegram-presence",
        "type": "telegram send",
        "name": "Invia Telegram",
        "botid": "your-telegram-bot-id",
        "wires": []
    }
]
```

### Come usarlo
1. Usa un sensore di movimento o un sistema di geolocalizzazione (es. Home Assistant).
2. Configura il topic MQTT correttamente.
3. Importa il flusso e premi **Deploy**.

---

## 🛠️ Come installare i nodi necessari

Apri il terminale nella cartella `.node-red` e installa i nodi mancanti:

```bash
cd ~/.node-red
npm install node-red-contrib-mqtt-broker
npm install node-red-contrib-telegrambot
npm install node-red-node-email
```

Poi riavvia Node-RED:
```bash
node-red
```

---

## 🔍 Pro Tips per principianti

| Trucco | Descrizione |
|-------|-------------|
| 🧪 Usa il nodo `debug` | Per vedere i dati in tempo reale |
| 📦 Semplifica i flussi | Separa i flussi complessi in blocchi logici |
| 📂 Backup regolare | Esporta i flussi in JSON periodicamente |
| 🔄 Testa in ambiente sicuro | Usa lampadine virtuali o notifiche di prova prima di automatizzare dispositivi reali |

---