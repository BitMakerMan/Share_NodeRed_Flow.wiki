# 📘 Guida Completa a Node-RED

> ⚠️ **Node-RED** è uno strumento open source basato su **Node.js** per creare flussi logici tra dispositivi, API e servizi. È ampiamente utilizzato nell’ambito dell’**IoT (Internet of Things)**, automazione domestica, integrazione di sistemi e prototipazione rapida.

---

## Indice

1. [Cos’è Node-RED?](#cosè-node-red)  
2. [Caratteristiche principali](#caratteristiche-principali)  
3. [Installazione](#installazione)  
   - [Windows](#windows)  
   - [Linux](#linux)  
   - [macOS](#macos)  
4. [Interfaccia utente](#interfaccia-utente)  
5. [I nodi](#i-nodi)  
6. [Creare un primo flusso](#creare-un-primo-flusso)  
7. [Importare/Esportare flussi](#importareesportare-flussi)  
8. [Configurazione avanzata](#configurazione-avanzata)  
9. [Dashboard UI](#dashboard-ui)  
10. [Esempi pratici](#esempi-pratici)  
11. [Estendere Node-RED con NPM](#estendere-node-red-con-npm)  
12. [Problemi comuni e soluzioni](#problemi-comuni-e-soluzioni)  
13. [Risorse utili](#risorse-utili)

---

## Cos’è Node-RED?

Node-RED è un ambiente di programmazione visuale che permette di collegare dispositivi, API e servizi usando un sistema di "flussi" composti da blocchi logici chiamati **nodi**.

### Vantaggi:
- Non richiede una conoscenza approfondita di programmazione
- Molto flessibile grazie ai pacchetti aggiuntivi
- Ideale per il mondo IoT e automazione
- Funziona ovunque giri Node.js

---

## Caratteristiche principali

| Caratteristica | Descrizione |
|----------------|-------------|
| Ambiente Web | Accessibile tramite browser |
| Programmazione visuale | Usa un editor drag-and-drop |
| Estensibile | Supporta migliaia di nodi aggiuntivi via NPM |
| Multi-piattaforma | Funziona su Windows, Linux, macOS, Raspberry Pi |
| MQTT integrato | Per comunicazioni IoT leggere e veloci |
| Dashboard UI | Per creare interfacce grafiche personalizzate |

---

## Installazione

### Windows

Installa Node.js:

- Scarica da: [https://nodejs.org/it/download ](https://nodejs.org/it/download )
- Scegli la versione LTS
- Segui l’installer

Verifica l'installazione:
```bash
node -v
npm -v
```

Installa Node-RED globalmente:
```bash
npm install -g --production node-red
```

Avvia Node-RED:
```bash
node-red
```

Accesso all’interfaccia web:  
👉 [http://localhost:1880](http://localhost:1880)

---

### Linux (Ubuntu/Debian)

Aggiorna i pacchetti:
```bash
sudo apt update
```

Installa Node.js e npm:
```bash
sudo apt install nodejs npm
```

Installa Node-RED:
```bash
sudo npm install -g --unsafe-perm node-red
```

Avvia Node-RED:
```bash
node-red
```

---

### macOS

Installa Node.js con Homebrew:
```bash
brew install node
```

Installa Node-RED:
```bash
npm install -g --production node-red
```

Avvia Node-RED:
```bash
node-red
```

Accesso:  
👉 [http://localhost:1880](http://localhost:1880)

---

## Interfaccia utente

L’interfaccia si compone di 4 aree principali:

1. **Barra laterale sinistra**: gestisce nodi, flussi, debug, ecc.
2. **Area dei nodi**: elenco dei nodi disponibili
3. **Area di lavoro (canvas)**: dove costruisci i tuoi flussi
4. **Barra superiore**: pulsanti per deploy, import/export, ecc.

---

## I nodi

I nodi sono i "blocchi" base di ogni flusso. Ogni nodo ha una funzione specifica.

### Tipi principali:
- Input/output (HTTP, MQTT, Serial, ecc.)
- Logica condizionale (switch, function)
- Manipolazione dati (JSON, CSV, ecc.)
- Database (MongoDB, MySQL, ecc.)
- Dashboard UI (grafici, bottoni, slider)

Puoi cercare i nodi nel pannello sinistro oppure installarli da NPM.

---

## Creare un primo flusso

### Obiettivo: Stampare un messaggio dopo 5 secondi

#### Passaggi:
1. Trascina un nodo `inject` sull’area di lavoro
2. Impostalo su "timestamp" e intervallo di 5 sec
3. Trascina un nodo `debug`
4. Collega i due nodi
5. Clicca su **Deploy**
6. Apri la scheda Debug per vedere il risultato

---

## Importare/Esportare flussi

### Esportare
1. Seleziona i nodi che vuoi esportare
2. Clicca con il tasto destro → "Copy"
3. Incolla il codice JSON in un file `.json`

### Importare
1. Clicca sull’area di lavoro → tasto destro → "Import"
2. Inserisci il codice JSON → clicca "Import"

---

## Configurazione avanzata

La configurazione principale si trova in:
```
~/.node-red/settings.js
```

In questo file puoi modificare:
- Porta di accesso
- Sicurezza (username/password)
- Cartella dei flussi
- Log
- Abilitare HTTPS

---

## Dashboard UI

Node-RED include un modulo chiamato **Dashboard UI** per creare interfacce grafiche facilmente.

### Installazione:
```bash
npm install node-red-dashboard
```

Dopo riavvio, troverai nuovi nodi nella categoria **Dashboard** per creare:
- Grafici
- Bottoni
- Slider
- Tabelle
- Schede

---

## Esempi pratici

### Esempio 1: Invio notifica Telegram quando arriva un dato

```json
[
    {
        "id": "telegram-in",
        "type": "telegram receive",
        "name": "Telegram In",
        "botid": "my-bot",
        "x": 100,
        "y": 100,
        "wires": [["process-msg"]]
    },
    {
        "id": "process-msg",
        "type": "function",
        "name": "Process Message",
        "func": "msg.payload = 'Hai detto: ' + msg.payload; return msg;",
        "x": 250,
        "y": 100,
        "wires": [["telegram-out"]]
    },
    {
        "id": "telegram-out",
        "type": "telegram send",
        "name": "Telegram Out",
        "botid": "my-bot",
        "x": 400,
        "y": 100,
        "wires": []
    }
]
```

---

## Estendere Node-RED con NPM

Node-RED supporta l’installazione di nuovi nodi tramite NPM.

### Comando:
```bash
cd ~/.node-red
npm install nome-del-nodo
```

Esempio:
```bash
npm install node-red-contrib-mqtt-broker
```

Poi riavvia Node-RED:
```bash
node-red
```

---

## Problemi comuni e soluzioni

| Problema | Soluzione |
|--------|-----------|
| Porta 1880 occupata | Modifica la porta in `settings.js` |
| Nodo non compare | Riavvia Node-RED o controlla i log |
| Errore durante l’installazione | Usa `--unsafe-perm` per installazioni globali |
| Flusso non funziona | Controlla i collegamenti e prova con il Debug |
| Mancanza di permessi | Esegui con `sudo` o come admin |

---

## Risorse utili

- 🔗 [Sito ufficiale Node-RED](https://nodered.org )  
- 📦 [Nodi aggiuntivi (flows.nodered.org)](https://flows.nodered.org )  
- 📘 [Documentazione ufficiale](https://nodered.org/docs/ )  
- 💬 [Forum ufficiale](https://discourse.nodered.org )  
- 🧪 [Esempi di flussi](https://cookbook.nodered.org )  

---