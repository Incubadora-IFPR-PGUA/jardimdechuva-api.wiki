# Jardim de Chuva

Projeto de **IoT para monitoramento ambiental** em Paranaguá/PR. Nós sensores baseados em ESP32 coletam dados em campo, publicam via MQTT e os disponibilizam através de uma API REST.

> Ambiente costeiro (alta umidade e maresia) — a proteção do hardware é uma preocupação transversal do projeto.

## Arquitetura

[ESP32 + sensores] --MQTT--> [Broker] --> [API AdonisJS] --> [MySQL]
|
+--> REST /api/v1 (consumidores)


| Camada | Tecnologia |
|--------|------------|
| Nós sensores | ESP32 + sensores diversos |
| Transporte | MQTT |
| API | AdonisJS v5 (TypeScript) + Lucid ORM |
| Banco | MySQL |
| Deploy | VPS + PM2 |

## Documentação

### 🔌 Hardware / Sensores
Fichas técnicas de cada sensor — especificações, calibração e proteção ambiental.

➡️ **[Ver todos os sensores](Sensores)**

- [TEMT6000 — Luminosidade](Sensor-temt6000)
- [FD10 — Nível de água / Chuva](Sensor-fd10)
- [DHT22 — Temperatura e Umidade](Sensor-dht22)
- [pHmetro (PH4502C) — pH](Sensor-phmetro)

### 📟 Firmware (ESP32)
_Em construção — bibliotecas MQTT, formato de payload, deep-sleep, tópicos._

### 🌐 API (AdonisJS)
_Em construção — endpoints, models, comandos Ace, ingestão MQTT._

### 🖥️ Infraestrutura
_Em construção — deploy, VPS, PM2, webhooks._

---

_Documentação técnica interna. Para material destinado a clientes, consultar o PDF gerado a partir das fichas de sensores._