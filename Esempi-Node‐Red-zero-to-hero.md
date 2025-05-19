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
        "id": "e406399d9f533795",
        "type": "telegram sender",
        "z": "b0cfb97eb513bc00",
        "name": "",
        "bot": "d031d697a567012e",
        "haserroroutput": true,
        "outputs": 2,
        "x": 890,
        "y": 500,
        "wires": [
            [],
            []
        ]
    },
    {
        "id": "d031d697a567012e",
        "type": "telegram bot",
        "botname": "TEST",
        "usernames": "",
        "chatids": "378990735",
        "baseapiurl": "",
        "testenvironment": false,
        "updatemode": "polling",
        "pollinterval": 300,
        "usesocks": false,
        "sockshost": "",
        "socksprotocol": "socks5",
        "socksport": 6667,
        "socksusername": "anonymous",
        "sockspassword": "",
        "bothost": "",
        "botpath": "",
        "localbothost": "0.0.0.0",
        "localbotport": 8443,
        "publicbotport": 8443,
        "privatekey": "",
        "certificate": "",
        "useselfsignedcertificate": false,
        "sslterminated": false,
        "verboselogging": false
    }
]