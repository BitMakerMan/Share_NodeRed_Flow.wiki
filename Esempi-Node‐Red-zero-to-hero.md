# 🌡️ Allarme Temperatura con Notifica Telegram  
> Progetto Node-RED per inviare un messaggio Telegram ogni volta che la temperatura supera i 30°C.

## 💡 Obiettivo
Inviare un avviso su Telegram ogni volta che la temperatura rilevata da un sensore (reale o simulato) supera i **30°C**.  
Il chat ID dell'utente viene registrato automaticamente dopo aver inviato `/start` al bot.

---

## 🧩 Componenti utilizzati

| Nodo | Funzione |
|------|----------|
| `inject` | Simula valori di temperatura (20°C / 31°C) |
| `function` | Logica di controllo e registrazione chat ID |
| `telegram receiver` | Riceve messaggi da Telegram |
| `telegram sender` | Invia messaggi a Telegram |
| `telegram bot` | Configurazione del bot Telegram |

---

## 📦 Flusso JSON

Importa questo flusso in Node-RED per configurare rapidamente il progetto:

```json
[
    {
        "id": "e363d702064d91c1",
        "type": "function",
        "z": "b0cfb97eb513bc00",
        "name": "Registra Chat ID",
        "func": "// Memorizza il chatId globalmente\nif (msg.payload && msg.payload.chat && msg.payload.chat.id) {\n    context.global.chatId = msg.payload.chat.id;\n    node.warn(\"Chat ID registrato: \" + context.global.chatId);\n} else {\n    node.warn(\"Errore: chat ID non trovato nel messaggio.\");\n}\nreturn msg;",
        "outputs": 1,
        "timeout": 0,
        "noerr": 0,
        "initialize": "",
        "finalize": "",
        "libs": [],
        "x": 700,
        "y": 400,
        "wires": [
            []
        ]
    }
]