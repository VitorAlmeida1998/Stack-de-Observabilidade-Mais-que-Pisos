# Stack de Observabilidade — Mais que Pisos

Projeto isolado de monitoramento para o sistema **Mais que Pisos**.

## Arquitetura

```
Sua máquina local (WSL2)              AWS (18.215.180.60)
──────────────────────────            ──────────────────────────────────
Prometheus  ←── scrape ───────────── node-exporter     :9100
Grafana     ←── query  ───────────── cadvisor          :8080
Alertmanager                          postgres-exporter  :9187
Uptime Kuma                           mqp_backend        :8000

Grafana     ←── query  ───────────── Loki              :3100
                                        ↑ push logs
                                      Promtail (lê Docker socket)
                                        mqp_backend  logs
                                        mqp_frontend logs
                                        mqp_postgres logs
```

**Compose local** (`docker-compose.yml`): Prometheus, Grafana, Alertmanager, Uptime Kuma.
**Compose AWS** (`docker-compose.aws.yml`): Loki, Promtail, node-exporter, cAdvisor, postgres-exporter.

---

## Serviços e portas

| Serviço | URL | Credenciais |
|---|---|---|
| Grafana | http://localhost:3003 | admin / Admin@1234 |
| Uptime Kuma | http://localhost:3002 | configurar no primeiro acesso |
| Loki (AWS) | http://18.215.180.60:3100 | — |

> Prometheus e Alertmanager não expõem portas publicamente por segurança.

---

## Pré-requisitos

### Máquina local
O projeto principal deve estar rodando antes de subir esta stack:
```bash
# No projeto principal:
docker compose up -d
```

### AWS
Os exporters e o Loki devem estar rodando na instância:
```bash
# Na AWS, dentro da pasta do projeto:
docker compose -f docker-compose.aws.yml up -d
```

> **Security Group AWS:** as portas 8000, 8080, 9100, 9187 e 3100 devem estar liberadas para o IP da sua máquina local.

---

## Como subir (local)

```bash
docker compose up -d
```

---

## O que é monitorado

### Métricas (Prometheus → Grafana)

| Fonte | O que coleta |
|---|---|
| **node-exporter** | CPU, memória, disco, rede e load do host AWS |
| **cAdvisor** | CPU, memória e rede de cada container Docker na AWS |
| **postgres-exporter** | Conexões, queries, locks, tamanho de tabelas e índices |
| **mqp-backend** | Requests/s, latência P50/P95/P99, erros 5xx, connection pool |

### Logs (Promtail → Loki → Grafana)

| Container | Label no Loki |
|---|---|
| `mqp_backend` | `{container="mqp_backend"}` ou `{service_name="backend"}` |
| `mqp_frontend` | `{container="mqp_frontend"}` ou `{service_name="frontend"}` |
| `mqp_postgres` | `{container="mqp_postgres"}` ou `{service_name="postgres"}` |

> No Grafana Explore, o label `service_name` usa o nome do serviço Docker Compose **sem** o prefixo `mqp_`.

---

## Dashboards no Grafana

| Dashboard | URL | Fonte |
|---|---|---|
| **MQP — Backend FastAPI** | http://localhost:3003/d/bfmdjqb2avuv4c | customizado para as métricas do projeto |
| **Node Exporter Full** | http://localhost:3003/d/ffmd7ibibnlkwa | host AWS completo |
| **Docker and System Monitoring** | http://localhost:3003/d/bfmd7ke75ut4we | containers Docker |
| **PostgreSQL Database** | http://localhost:3003/d/dfmd7keaf81dsc | banco de dados |

### Data Sources configurados

| Nome | URL | Padrão |
|---|---|---|
| Prometheus | `http://prometheus:9090` | sim |
| Loki | `http://18.215.180.60:3100` | não |

---

## Alertas no Telegram

### Configurar bot
1. Abra @BotFather no Telegram → `/newbot` → copie o **BOT_TOKEN**
2. Envie `/start` para o bot criado
3. Acesse `https://api.telegram.org/bot<TOKEN>/getUpdates` → copie o **chat_id** (número inteiro)
4. Edite `config/alertmanager/alertmanager.yml` com os valores
5. Reinicie: `docker compose restart alertmanager`

### Formato das notificações

**Alerta disparado:**
```
🔴 ALERTA — Mais que Pisos
▬▬▬▬▬▬▬▬▬▬▬▬▬▬
🚨 🖥️ Backend Fora do Ar
📦 Serviço: backend
📊 Severidade: CRITICAL
📋 O servidor da API está sem resposta há mais de 1 minuto.
🕐 17/05/2026 14:32:05
▬▬▬▬▬▬▬▬▬▬▬▬▬▬
```

**Alerta resolvido** (enviado automaticamente com `send_resolved: true`):
```
✅ RESOLVIDO — Mais que Pisos
▬▬▬▬▬▬▬▬▬▬▬▬▬▬
...
▬▬▬▬▬▬▬▬▬▬▬▬▬▬
```

### Regras de alerta configuradas

| Alerta | Condição | Severidade |
|---|---|---|
| 🖥️ BackendDown | API sem resposta por 1 min | critical |
| 🗄️ DatabaseDown | PostgreSQL inacessível por 1 min | critical |
| ⏱️ HighResponseTime | P95 de latência > 2s por 5 min | warning |
| ❌ HighErrorRate | Taxa de erros 5xx > 5% por 5 min | warning |
| 💾 HighMemoryUsage | Container usando > 85% da memória por 5 min | warning |
| 🔥 HighCpuUsage | Container com CPU > 80% por 10 min | warning |
| 💿 DiskSpaceLow | Disco do host < 15% livre por 5 min | critical |

---

## Configurar Uptime Kuma

Acesse http://localhost:3002 e adicione os monitores:

| Monitor | URL | Intervalo |
|---|---|---|
| Backend Ready | `http://backend:8000/health/ready` | 60s |
| Backend Live | `http://backend:8000/health/live` | 30s |
| Frontend | `http://frontend:80` | 60s |
| PostgreSQL | TCP `postgres:5432` | 60s |

---

## Expandir para novas instâncias

Para monitorar outras aplicações/servidores, basta adicionar jobs no `config/prometheus/prometheus.yml`:

```yaml
scrape_configs:
  - job_name: outro-projeto-backend
    static_configs:
      - targets: ["<novo-ip>:8000"]

  - job_name: outro-projeto-node
    static_configs:
      - targets: ["<novo-ip>:9100"]
```

Depois recarregue sem reiniciar:
```bash
docker exec mqp_prometheus wget -qO- --post-data='' http://localhost:9090/-/reload
```

Para logs da nova instância, copie o `docker-compose.aws.yml` (sem o serviço `loki`) e suba o Promtail no novo servidor apontando para `http://18.215.180.60:3100`.

---

## Estrutura de arquivos

```
Stack de Observailidade - Mais que pisos/
├── docker-compose.yml          ← local: Prometheus, Grafana, Alertmanager, Uptime Kuma
├── docker-compose.aws.yml      ← AWS: Loki, Promtail, node-exporter, cAdvisor, postgres-exporter
├── README.md
└── config/
    ├── prometheus/
    │   ├── prometheus.yml      ← scrape jobs (backend, cadvisor, node, postgres)
    │   └── rules/
    │       └── mqp_alerts.yml  ← 7 regras de alerta com emojis e descrições
    ├── loki/
    │   └── loki.yml            ← retenção de logs: 7 dias
    ├── promtail/
    │   ├── promtail.yml        ← coleta logs dos containers locais (não usado em produção)
    │   └── promtail.aws.yml    ← coleta logs dos containers na AWS → envia para Loki
    └── alertmanager/
        └── alertmanager.yml    ← alertas Telegram com HTML, emojis e send_resolved
```

---

## Comandos úteis

```bash
# Status dos containers locais
docker compose ps

# Recarregar regras do Prometheus sem reiniciar
docker exec mqp_prometheus wget -qO- --post-data='' http://localhost:9090/-/reload

# Ver logs do Alertmanager
docker logs mqp_alertmanager -f

# Testar alerta manualmente (injeta no Alertmanager)
docker exec mqp_alertmanager wget -qO- \
  --post-data='[{"labels":{"alertname":"Teste","severity":"warning","service":"backend"},"annotations":{"summary":"🧪 Teste","description":"Mensagem de teste."},"startsAt":"2026-01-01T00:00:00Z","endsAt":"2026-12-31T00:00:00Z"}]' \
  --header='Content-Type: application/json' \
  http://localhost:9093/api/v2/alerts

# Parar monitoramento (sem afetar a aplicação)
docker compose down

# Parar e remover volumes (apaga histórico de métricas e logs)
docker compose down -v
```
