# Arquitetura

Estilo: cliente-servidor, com back-end em camadas e front-end em componentes React.

## C4 nível 1: contexto

```mermaid
flowchart LR
    paciente([Paciente])
    equipe([Recepção e gestão da clínica])
    almia[Almia]
    whatsapp[WhatsApp Cloud API]
    openai[OpenAI]
    paciente -->|conversa| whatsapp
    whatsapp -->|mensagens| almia
    almia -->|respostas| whatsapp
    almia -->|geração e classificação| openai
    equipe -->|painel web| almia
```

## C4 nível 2: contêineres

```mermaid
flowchart TB
    equipe([Recepção e gestão])
    paciente([Paciente])
    subgraph almia[Almia]
        spa[Front-end React e Vite - Hostinger]
        api[API Node.js e Express - Railway]
        db[(MongoDB Atlas)]
    end
    n8n[n8n cloud]
    meta[WhatsApp Cloud API]
    openai[OpenAI]
    equipe -->|HTTPS| spa
    spa -->|REST JSON| api
    api --> db
    paciente --> meta
    meta -->|webhook| n8n
    n8n -->|POST webhook| api
    api -->|Graph API| meta
    api -->|chat completions| openai
```

## C4 nível 3: componentes do back-end

```mermaid
flowchart TB
    subgraph rotas[Rotas]
        r1[conversas]
        r2[whatsapp]
        r3[agendamentos]
        r4[pacientes]
        r5[clinic-config]
        r6[dashboard]
    end
    subgraph controllers[Controllers]
        c1[conversaController]
        c2[whatsappController]
        c3[agendamentoController]
        c4[pacienteController]
        c5[clinicConfigController]
        c6[dashboardController]
    end
    subgraph services[Services]
        s1[openaiService]
        s2[agendaIAService]
        s3[handoffService]
        s4[classificadorService]
        s5[whatsappService]
        s6[finalizarAgendamentos]
    end
    subgraph models[Models]
        m1[Conversa]
        m2[Paciente]
        m3[Agendamento]
        m4[ClinicConfig]
    end
    rotas --> controllers
    controllers --> services
    controllers --> models
    services --> models
```

## Estrutura do repositório

```
client/            front-end (React e Vite)
  src/api/         chamadas HTTP à API
  src/Components/  componentes reutilizáveis
  src/pages/       telas
server/            back-end (Node.js e Express)
  src/routes/      rotas
  src/controllers/ regras de entrada e saída
  src/services/    IA, agenda, handoff e WhatsApp
  src/models/      schemas Mongoose
  src/utils/       funções auxiliares
  tests/           testes Jest
.github/workflows/ pipeline de CI/CD
```

## Endpoints

| Recurso | Métodos |
|---|---|
| `/api/conversas` | GET, POST, PATCH, DELETE, `/handoffs`, `/:id/mensagens`, `/:id/atendente` |
| `/api/whatsapp/webhook` | GET (verificação da Meta), POST (mensagens) |
| `/api/agendamentos` | GET, POST, PATCH `/:id/status`, DELETE |
| `/api/pacientes` | GET, POST, POST `/importar`, DELETE |
| `/api/clinic-config` | GET, PUT |
| `/api/dashboard/metricas` | GET |
| `/api/health` | GET |